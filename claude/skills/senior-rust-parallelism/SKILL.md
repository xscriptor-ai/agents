---
name: senior-rust-parallelism
description: 'Rust CPU parallelism pack (2026): rayon 1.12, std::thread and scoped
  threads, work-stealing, parallel iterators, atomics and memory ordering, false sharing,
  NUMA/affinity, bridging async with spawn_blocking, and SIMD via std::arch, wide
  1.7, pulp 0.22 and multiversion 0.9. Covers when to parallelize, Amdahl/Gustafson,
  chunking, oversubscription, benchmarking and correctness testing. Use when accelerating
  CPU-bound Rust with threads, rayon or SIMD, or debugging parallel slowdowns and
  races.'
---

# Rust CPU Parallelism

Reference pack for CPU-bound parallelism in Rust: threads, rayon, data vs task parallelism, atomics, SIMD, async bridging, and benchmarking. Depth lives in `references/`.

## Baseline (2026)

- **rayon 1.12** (rayon-core 1.13): work-stealing `par_iter`, `join`, `scope`, custom pools.
- **`std::thread::scope`** (stable since 1.63): borrow non-`'static` data safely.
- Atomics in `core::sync::atomic`; `parking_lot 0.13` for faster locks; `crossbeam 0.8` for epoch GC/channels.
- SIMD: `std::arch` intrinsics (stable, per-arch) with runtime detection; `std::simd` stays nightly-only in practice; portable crates `wide 1.7`, `pulp 0.22`, `multiversion 0.9`.
- Topology/affinity: `num_cpus 1.17`, `core_affinity 0.8`, or hwloc bindings for NUMA.
- Measurement: `criterion 0.8`, `loom 0.7` for concurrency models, `proptest 1.12` for properties.
- Floors or "verify upstream"; the ecosystem moves.

## Non-Negotiable Core Rules

1. **Measure first, and only CPU-bound work.** Parallelism pays for CPU, not I/O or lock-bound code. Profile serial, compute the speedup ceiling (Amdahl), then parallelize the hot region. See `./references/01-threads-and-rayon.md`.
2. **Know the ceiling.** If 20% is serial, max speedup is 5x regardless of cores. Report both Amdahl (fixed problem) and Gustafson (fixed time) framing.
3. **No oversubscription.** One pool sized to physical cores; do not run rayon inside a multi-thread Tokio runtime per item. Bridge with `spawn_blocking` or a dedicated pool. See `./references/02-async-simd-and-tuning.md`.
4. **Data parallelism over hand-rolled threads.** Prefer `par_iter`/`par_chunks`; reach for `thread::scope` only for coarse, unequal tasks.
5. **Deterministic results by default.** `par_iter().map().collect()` preserves order; use `reduce`/`for_each` only when order is irrelevant, and document it.
6. **Minimize shared mutable state.** Partition data; use atomics for counters and channels for handoff. Every shared `Mutex` is a serialization point.
7. **Avoid false sharing.** Pad hot per-thread counters to cache lines (`#[repr(align(64))]`) or use thread-local accumulation then merge.
8. **Prove correctness.** Races are not caught by normal tests; use `loom` for lock-free code, `proptest` for parallel/serial equivalence, and Miri where applicable.
9. **SIMD is an optimization, not a rewrite.** Keep a scalar fallback, gate by runtime feature detection, and benchmark on the target CPU.

## Decision Tables

### Parallelism model

| Situation | Use |
|---|---|
| Independent elements, CPU-bound | rayon `par_iter`/`par_chunks` |
| Two uneven subproblems | `rayon::join` |
| Coarse tasks borrowing locals | `std::thread::scope` |
| Long-lived worker pool | dedicated rayon pool / `threadpool` |
| I/O-bound concurrency | async/Tokio (not this pack) |
| CPU work inside async handler | `spawn_blocking` or dedicated pool |
| Lock-free shared structures | atomics, `crossbeam` |
| Producer/consumer | `crossbeam-channel` / `flume` |

### Parallel iterator choice

| Need | Method |
|---|---|
| Preserve order | `par_iter().map(f).collect()` |
| Unordered, faster | `par_iter().for_each(f)` |
| Combine to one value | `reduce` / `fold`+`reduce` |
| Chunked SIMD-like work | `par_chunks(n)` |
| Non-indexable source | `par_bridge()` (slower; measure) |
| Early exit | `find_any`, `any`, `try_for_each` |
| Control thread count | `ThreadPoolBuilder::num_threads` + `install` |

### SIMD approach

| Need | Use |
|---|---|
| Stable, portable-ish speed | `std::arch` + `is_*_feature_detected!` |
| Stable, cross-arch API | `wide` 1.7 / `pulp` 0.22 |
| Auto-vectorized loops | plain iterators + `#[inline]` + alignment |
| Experimental portable SIMD | `std::simd` (nightly only) |
| Multiple variants | `multiversion` |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-threads-and-rayon.md` | `std::thread`/`thread::scope`, rayon pools and parallel iterators, work-stealing, chunking/load balance, atomics and memory ordering, false sharing, NUMA/affinity, Amdahl/Gustafson | Writing threaded or rayon code, fixing parallel slowdowns, choosing a pool, reasoning about order/races |
| `./references/02-async-simd-and-tuning.md` | async vs parallel, `spawn_blocking`/`block_in_place`, dedicated runtimes, SIMD (`std::arch`, `wide`, `pulp`, `multiversion`), pipelining, benchmarking, oversubscription, correctness testing (`loom`/`proptest`/Miri) | Bridging Tokio and rayon, adding SIMD, tuning throughput, proving correctness of parallel code |

## Load Order

- Threads/rayon/atomics: `./references/01-threads-and-rayon.md`.
- Async bridging/SIMD/benchmarking: `./references/02-async-simd-and-tuning.md`.
- Cross-cutting (correctness, cost): both.
- Load only what the task needs.

## Review Workflow

1. Confirm the workload is CPU-bound and worth it; record a serial baseline.
2. Estimate the speedup ceiling; identify the hot region.
3. Choose the model (rayon vs scoped threads vs pool) and partition the data.
4. Remove shared mutable state; pad counters; set the pool size.
5. Keep ordering semantics explicit; handle errors and early exit.
6. Benchmark with `criterion` on the target CPU; check scaling across thread counts.
7. Test correctness (`loom`/`proptest`) and run Miri where it applies.

## Port

- **Port id** — `skill://senior/rust-parallelism` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes**
  1. Installed agent: `skill({ name: "rust-parallelism" })`; Claude Code reads `<skills-dir>/rust-parallelism/SKILL.md`.
  2. Orchestrator: read `SKILL.md`, then load only the needed references.
  3. Not installed: degrade gracefully using embedded guidance; never block on the pack.
- **Consumer contract** — `metadata.consumers` lists the agents that may load it; consumers reference it as `load skill senior-rust-parallelism (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
