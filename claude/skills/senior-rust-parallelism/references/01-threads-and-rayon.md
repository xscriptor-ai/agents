# Threads, Rayon, and Atomics

Scope: CPU-bound parallelism with `std::thread` and rayon 1.12, work-stealing, parallel iterators, chunking and load balance, atomics and memory ordering, false sharing, NUMA/affinity, and the Amdahl/Gustafson ceiling. Async bridging, SIMD, and benchmarking live in `./02-async-simd-and-tuning.md`.

## Decide Before You Parallelize

- Parallelism only helps **CPU-bound** work. I/O, syscalls, and lock-heavy code get worse (overhead, contention).
- Profile the serial version first; find the hot region and its share of total time.
- **Amdahl** (fixed problem): speedup = `1 / (s + (1 - s) / N)`, where `s` is the serial fraction. 20% serial caps you at 5x.
- **Gustafson** (fixed time): scaling is better when the problem grows with cores; state which framing you claim.
- Stop when overhead (spawn, sync, merge) rivals the work. Small inputs are often fastest serial.

## std::thread and Scoped Threads

- `std::thread::spawn` requires `'static`; use `Arc` for shared ownership.
- `std::thread::scope` (stable 1.63) borrows non-`'static` locals and joins automatically:

```rust
let data = vec![1u64, 2, 3, 4];
let sum = std::thread::scope(|s| {
    let h = s.spawn(|| data.iter().map(|x| x * x).sum::<u64>());
    h.join().unwrap()
});
```

- Scope panics propagate on join. Join handles are the sync point; join in a deterministic order.
- Good for a few coarse, unequal tasks; bad for millions of tiny units (use rayon).
- `Builder::new().name(..).stack_size(..).spawn()` when you need names or bigger stacks; stack overflow kills the process.

## Rayon: Work-Stealing Data Parallelism

- rayon 1.12: a global pool sized to logical CPUs; `par_iter` splits recursively and steals work.
- Prefer data parallelism: `par_iter`, `par_chunks`, `par_windows` over manual threads.

```rust
use rayon::prelude::*;

let total: u64 = data.par_iter().map(|&x| x * x).sum();
let ordered: Vec<u64> = data.par_iter().map(|&x| x * x).collect();
data.par_chunks(4096).for_each(|chunk| process(chunk));
```

### Ordering and combining

| Need | Method | Notes |
|---|---|---|
| Ordered output | `par_iter().map(..).collect()` | preserves input order |
| Unordered, fastest | `for_each` | document that order is irrelevant |
| Single value | `reduce` / `fold`+`reduce` | combine must be associative |
| Chunked | `par_chunks(n)` | tune `n` to cache/L1 |
| Non-indexable | `par_bridge()` | slower; only for `Send` iterators |
| Early exit | `find_any`, `any`, `try_for_each` | result may be non-deterministic |
| Fallible | `try_for_each`, `collect::<Result<_,_>>()` | first error wins |

- `collect` into `Vec` is ordered and usually fastest; `for_each` avoids the allocation but drops order.
- `reduce` identity must be a true identity and the op associative; floating point is **not** associative (sums differ run to run). Use `fold` into per-thread accumulators then a fixed-order merge when reproducibility matters.
- Panics inside rayon propagate to the caller (abort on double panic).

### Pools

```rust
let pool = rayon::ThreadPoolBuilder::new()
    .num_threads(num_cpus::get_physical())
    .thread_name(|i| format!("worker-{i}"))
    .build()?;

let result = pool.install(|| heavy_par_work(&data));
```

- `install` runs a closure **inside** the pool; use it when a library must not hijack the global pool.
- Size to **physical** cores (`num_cpus::get_physical()`), not logical, for compute-bound work unless SMT helps measurably.
- Nested `par_iter` is fine (rayon handles it); nested `install` on different pools can oversubscribe.
- Never block a rayon worker on I/O, a mutex, or a channel receive — it stalls work-stealing for that thread.

## Chunking and Load Balance

- Small, uniform items: `par_iter` is fine; rayon's splitting amortizes overhead.
- Expensive, variable items: chunk (`par_chunks(n)`) to cut per-item overhead; avoid chunks so large one thread dominates.
- Grain size rule of thumb: each task should be at least tens of microseconds; benchmark `n`.
- Imbalanced work (some items 100x others): sort descending or use a work queue (`crossbeam` deque / `flume`) instead of static chunks.

## Atomics and Memory Ordering

- Prefer partitioning over sharing. When sharing, use `Atomic*` for counters/flags and channels for handoff.
- `Ordering` cheat sheet:

| Ordering | Guarantees | Use |
|---|---|---|
| `Relaxed` | atomicity only | counters, statistics |
| `Acquire` (load) | later ops can't move before | consumer side of a flag |
| `Release` (store) | earlier ops can't move after | publisher side of a flag |
| `AcqRel` | both | read-modify-write pairing |
| `SeqCst` | total order | when in doubt, or true ordering needed |

- `fetch_add(1, Relaxed)` for metrics; `compare_exchange` loops need `Acquire`/`Release` (or `AcqRel`).
- `Ordering::SeqCst` is the safe default; downgrade only with a proof and `loom` tests.
- Use `AtomicU64`/`AtomicUsize` for counters; `OnceLock`/`LazyLock` for init.

## False Sharing and Locality

- Two threads writing different fields on the same cache line ping-pong the line. Pad hot per-thread state:

```rust
#[repr(align(64))]
struct Padded(AtomicU64);
```

- Better: accumulate in thread-local/`fold` local, then merge once at the end.
- Keep data contiguous (`Vec`, slices) and iterate linearly; avoid `Vec<Vec<T>>` and pointer chasing.
- Beware `Arc<Mutex<..>>` as a shared accumulator — it serializes and false-shares.

## NUMA and Affinity

- On multi-socket/NUMA hosts, memory locality matters: a thread on socket A reading socket B memory is slower.
- `core_affinity 0.8` pins threads to cores; `num_cpus` reports counts, not topology.
- hwloc bindings (verify upstream) expose sockets/cores/caches for NUMA-aware partitioning.
- Containers: respect cgroup CPU quotas (`nproc` may over-report); size pools to the quota.
- Only tune affinity after measuring; the scheduler is usually right on single-socket machines.

## Anti-Patterns

- Parallelizing I/O or lock-bound code and calling it "faster".
- Hand-rolling threads for uniform data that `par_iter` handles.
- `Arc<Mutex<Vec<_>>>` as a shared accumulator.
- Non-associative float `reduce` claimed to be deterministic.
- Blocking a rayon worker on I/O or a lock.
- Pool sized to logical CPUs on a quota-limited container.
- Chunks so large that load balancing collapses.
- `SeqCst` everywhere "to be safe" in hot loops, or `Relaxed` without a proof.
- Sharing a hot counter without padding, then blaming the algorithm.

## Checklist

- [ ] Serial baseline measured; workload confirmed CPU-bound.
- [ ] Speedup ceiling estimated (Amdahl); hot region identified.
- [ ] Model chosen: `par_iter` / `par_chunks` / `thread::scope` / pool.
- [ ] Pool sized to physical cores or cgroup quota; `install` where needed.
- [ ] Ordering semantics explicit; `collect` vs `for_each` justified.
- [ ] `reduce` associative (or per-thread fold + fixed merge).
- [ ] Shared state minimized; counters padded or thread-local.
- [ ] No blocking calls on rayon workers.
- [ ] Atomics use justified orderings; lock-free paths have `loom` tests.
- [ ] Benchmark across thread counts on the target CPU.
