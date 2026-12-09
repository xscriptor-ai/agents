# Async Bridging, SIMD, and Tuning

Scope: the boundary between async concurrency and CPU parallelism, `spawn_blocking`/`block_in_place`, dedicated runtimes, async+rayon pipelines, SIMD with `std::arch`/`wide`/`pulp`/`multiversion`, benchmarking, oversubscription, and correctness testing. Threads, rayon, and atomics live in `./01-threads-and-rayon.md`.

## Concurrency Is Not Parallelism

- **Concurrency**: many tasks in flight on one or few threads (async I/O, waiting).
- **Parallelism**: many tasks executing simultaneously on many cores (CPU work).
- Tokio gives concurrency; it does **not** make CPU loops parallel. One blocking loop on a worker starves that worker.
- Rule: async for I/O, rayon/threads for CPU. Mix deliberately at one seam.

## Tokio and CPU Work

```rust
// CPU/blocking work must leave the async worker.
let out = tokio::task::spawn_blocking(move || rayon_heavy(input)).await??;
```

- `spawn_blocking` runs on the blocking pool (default up to 512 threads, `max_blocking_threads`); use it for syscalls, `sysinfo`/`sinf` probes, and short CPU bursts.
- **Do not** put a long rayon batch per request on the blocking pool without bounding concurrency: it can spawn hundreds of pools-worth of work. Use one shared rayon pool and a semaphore around submissions.
- `block_in_place` converts the current worker (multi-thread runtime only) and is a last resort; it shrinks the async worker pool while running.
- Never hold a `std::sync::Mutex` guard across `.await`; use `tokio::sync::Mutex` only when you must await inside, otherwise a std mutex in short non-await sections is cheaper.
- Nested runtimes panic; call `Handle::block_on` only from non-async threads, or restructure.

### Recommended CPU bridge

```rust
use std::sync::Arc;
use tokio::sync::Semaphore;

let permits = Arc::new(Semaphore::new(num_cpus::get_physical()));
let pool = rayon::ThreadPoolBuilder::new()
    .num_threads(num_cpus::get_physical())
    .build()?;

async fn run_cpu(
    pool: Arc<rayon::ThreadPool>,
    permits: Arc<Semaphore>,
    job: Job,
) -> Result<Out> {
    let _permit = permits.acquire().await?;           // bound concurrent batches
    tokio::task::spawn_blocking(move || pool.install(|| process(job))).await?
}
```

- One pool, one semaphore, sized to physical cores.
- Batch small items; do not `spawn_blocking` per element.

### Async producer + parallel consumer

- Bounded channel for backpressure: `tokio::sync::mpsc` (async) or `crossbeam-channel`/`flume` (sync) for the rayon side.
- Producer awaits on send; consumer batches and processes in rayon; on shutdown, stop accepting, drain in-flight, then join.
- `futures::stream::buffer_unordered(n)` bounds async concurrency, not CPU parallelism; keep the two limits separate.

## SIMD

SIMD processes several values per instruction. In Rust, stable access is `std::arch` intrinsics per architecture; portable SIMD (`std::simd`) remains nightly-only in practice.

### std::arch with runtime detection

```rust
#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2")]
unsafe fn sum_avx2(xs: &[u8]) -> u32 {
    // 2024 edition: every call into unsafe needs its own unsafe block.
    let mut acc = 0u32;
    // ... _mm256_* intrinsics ...
    let _ = &mut acc;
    acc
}

pub fn sum(xs: &[u8]) -> u32 {
    #[cfg(target_arch = "x86_64")]
    {
        if std::arch::is_x86_feature_detected!("avx2") {
            return unsafe { sum_avx2(xs) }; // SAFETY: feature checked at runtime.
        }
    }
    xs.iter().map(|&b| b as u32).sum() // scalar fallback
}
```

- Detect at runtime (`is_*_feature_detected!`); never assume build-host features.
- Keep a scalar fallback; test both paths.
- `-C target-cpu=native` helps a binary for one machine but breaks portability/CI; prefer runtime dispatch.
- Alignment matters for aligned loads; handle the head/tail scalar.

### Portable SIMD crates

| Crate | Use |
|---|---|
| `wide 1.7` | stable, cross-arch vectors (`f32x8`, `u32x8`) |
| `pulp 0.22` | dispatch to SIMD or scalar with one API |
| `multiversion 0.9` | generate per-feature variants of a function |
| `std::simd` | nightly only; not for stable crates without a gate |

- Auto-vectorization: plain loops over slices help; avoid early exit, use `#[inline]`, keep aliasing low, build `--release`.
- SIMD is not automatically faster: gather/scatter and unaligned data can lose. Benchmark against scalar.

## Benchmarking

- `criterion 0.8`: warmup + statistical sampling; compare against a named baseline (`--save-baseline before`).
- Measure **thread scaling**: 1, 2, 4, ... cores; plot speedup, find the knee. A flat curve means contention or serial fraction.
- Control noise: pin CPU (`taskset -c`), fix the governor to `performance`, disable turbo if comparing across machines, keep the machine otherwise idle.
- Keep inputs out of cache for realistic throughput; use `std::hint::black_box` to stop the optimizer deleting work.
- Single-thread baseline is mandatory; report absolute time, speedup, and efficiency (speedup / cores).
- Memory bandwidth can cap scaling (memcpy-like kernels); more threads then add nothing.

## Oversubscription and Topology

- One compute pool per process, sized to physical cores (or cgroup quota), never `nproc * tasks`.
- Containers: read the cgroup CPU quota; `nproc` may over-report. Quota of 2 CPUs → pool of 2.
- Hyperthreading: logical cores share execution units; size to physical for compute unless measured otherwise.
- Nested parallel runtimes (rayon inside rayon pools, multiple Tokios) multiply threads; audit with `top -H`/`/proc/<pid>/status`.
- Async blocking pool and rayon pool both grow; cap both.

## Correctness Testing

- **`loom 0.7`**: exhaustively interleaves atomic/`UnsafeCell` operations of lock-free code to find real races. Model only the small critical algorithm.
- **`proptest 1.12`**: property "parallel result == serial result" over random inputs and thread counts.
- **Miri**: catches UB in unsafe/aliasing; supports threads but is slow; run on focused tests.
- **ThreadSanitizer** (nightly `-Zsanitizer=thread`): catches data races in integration runs.
- Deterministic tests: fixed seeds, fixed thread counts, sorted outputs before compare; avoid timing assertions.
- Float reductions: compare with tolerance or use integer/deterministic merge if exactness matters.

## Anti-Patterns

- "Make it async" to parallelize CPU work.
- `spawn_blocking` per element; unbounded blocking-pool submissions.
- Holding a `std::sync::Mutex` across `.await`.
- Calling rayon inside async on every item.
- Running multiple compute pools / nested runtimes.
- Assuming `is_x86_feature_detected!` means every CPU has AVX-512.
- `target-cpu=native` shipped to heterogeneous fleets.
- Benchmarking with toy data that fits in L1.
- Claiming determinism from float `reduce`.
- No race testing on lock-free code.

## Checklist

- [ ] CPU work routed off async workers; one shared pool.
- [ ] Concurrency bound (semaphore/bounded channel) and backpressure.
- [ ] Shutdown drains in-flight work before join.
- [ ] `spawn_blocking` used in batches, not per element.
- [ ] SIMD paths runtime-detected with a tested scalar fallback.
- [ ] SIMD benchmarked against scalar on target data.
- [ ] `criterion` baseline saved; thread-scaling curve measured.
- [ ] Benchmarks pinned and noise-controlled.
- [ ] Pool sized to physical cores or cgroup quota; no oversubscription.
- [ ] `loom`/`proptest`/Miri/TSan applied where races are possible.
- [ ] Determinism documented for reductions and early-exit paths.
