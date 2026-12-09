---
name: senior-rust-system-info
description: 'Rust system-information pack (2026): sinf 0.1.x as the modern replacement
  for sysinfo, plus sysinfo 0.40, procfs, and cross-platform host metrics. Covers
  CPU/memory/process/disks/network/GPU/hardware inventory, refresh semantics, snapshot
  vs delta values, cgroups/containers, and portability. Use when collecting host or
  container telemetry in Rust, replacing sysinfo, building resource monitors, or porting
  a ps/top/htop-style tool.'
---

# Rust System Information

Reference pack for reading host and container state from Rust: `sinf` (the modern, typed replacement for `sysinfo`), `sysinfo` itself, `procfs`, and the portability traps around them. Depth lives in `references/`; this file is the map.

## Baseline (2026)

- **`sinf` 0.1.x** is the recommended crate for new code: typed snapshots, `#![forbid(unsafe_code)]`, MSRV 1.95, **GPL-3.0-or-later** (check compatibility before adopting), feature-gated domains. Verify the exact current patch on docs.rs before pinning; the 0.1 minor is still stabilizing as of late 2026.
- **`sysinfo` 0.40.x** remains the widest-deployed option and is still fine for existing code; the 0.30+ refresh API was a breaking redesign, so never copy pre-0.30 snippets.
- `procfs` (Linux only) is for things `sinf`/`sysinfo` deliberately do not expose (raw `/proc` files, per-cgroup stats, specific kernel interfaces).
- Version ranges here are floors or "verify upstream"; do not treat any patch number as permanent.

## Non-Negotiable Core Rules

1. **Refresh before read.** A fresh `System`/collection is empty or partial; call `refresh*` first. For rate values (CPU usage, process CPU, network bytes/s, disk IO/s) you need **two refreshes separated by time** — the first call only establishes the baseline.
2. **Keep one instance.** Construct the `System` (or `Disks`, `Networks`, …) once and reuse it; recreating it every tick throws away the previous sample and yields zeros or nonsense deltas. See `./references/01-sinf.md`.
3. **Handle errors, do not unwrap.** `sinf` returns `Result` for constructors and platform queries; `Unsupported` is an expected outcome, not a panic.
4. **Feature-gate what you use.** `sinf` splits `system`, `disk`, `component`, `gpu`, `network`, `user`, `hardware` into features; disabling domains shrinks build time and binary size. See `./references/01-sinf.md`.
5. **Never assume Linux.** CPU topology, GPU, battery, and hardware inventory differ sharply by OS; read `./references/02-sysinfo-and-alternatives.md` before shipping cross-platform code.
6. **Containers lie.** Inside Docker/Kubernetes, `/proc/meminfo` and `/proc/cpuinfo` describe the host unless you read cgroup v2 limits (`/sys/fs/cgroup/...`) or use a crate that does. Document which you report.
7. **Metrics need units and clocks.** Store bytes, nanoseconds, and `Instant` timestamps explicitly; a "percent" without a sampling interval is meaningless.

## Decision Table

### Crate Choice

| Need | Use | Why |
|---|---|---|
| New project, typed snapshots | `sinf` | Typed, safe, feature-gated, modern refresh model |
| Existing code or widest platform matrix | `sysinfo` 0.40 | Mature, large platform support, huge ecosystem |
| Raw Linux `/proc`/`/sys` data | `procfs` | Direct access, cgroup and kernel-specific fields |
| One-shot hardware inventory | `sinf::hardware::Hardware` | Purpose-built, typed | 
| GPU telemetry | `sinf::gpu` / vendor crates | `sinf` covers common cases; NVML for deep NVIDIA data |
| Cross-language parity | `procfs` + cgroup parsing | Match what Prometheus node-exporter reads |

### Refresh Strategy

| Value | Refreshes needed | Notes |
|---|---|---|
| Static host identity (name, OS version, kernel) | 0 | Associated functions, no instance |
| Memory total/used | 1 | Instantaneous snapshot |
| CPU usage % | 2 + interval | Delta over the window |
| Per-process CPU/memory | 2 + interval | Process must exist in both samples |
| Network throughput | 2 + interval | Per-interface byte counters |
| Disk IO throughput | 2 + interval | Cumulative sectors/bytes |
| Hardware inventory | 1 | `Hardware` is one-shot |
| Disk/GPU/component lists | 1 (+refresh) | Topology changes are rare; refresh on demand |

### Scope: Host vs Container

| You want | Read |
|---|---|
| Physical host totals | `sinf::System` / `sysinfo` defaults |
| Container CPU/memory limit | cgroup v2 `memory.max`, `cpu.max` |
| Container current usage | cgroup `memory.current`, `cpu.stat` |
| Kubernetes pod limits | Downward API env + cgroup |
| Node-exporter parity | `/proc` + `/sys/fs/cgroup` via `procfs` |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-sinf.md` | Full `sinf` API: `System`, `RefreshKind`, processes, CPU/memory, disks, network, GPU, components, users, hardware inventory, features, platform matrix, error handling | Writing new system-info code with `sinf`; choosing features; debugging empty/zero readings |
| `./references/02-sysinfo-and-alternatives.md` | `sysinfo` 0.40 refresh API, `procfs`, cgroup v2, container detection, platform differences, `ps`/`top` algorithms, comparison table, migration from `sysinfo` to `sinf` | Maintaining `sysinfo`; needing raw Linux data; shipping cross-platform; porting code |

## Load Order

- New `sinf` code: `./references/01-sinf.md` first; consult `./references/02-sysinfo-and-alternatives.md` for portability and containers.
- Existing `sysinfo` code: `./references/02-sysinfo-and-alternatives.md`, then `./references/01-sinf.md` if migrating.
- Linux-only deep metrics: `./references/02-sysinfo-and-alternatives.md` (procfs/cgroup section).
- Load only what the task needs; do not inject the whole pack into context.

## Review Workflow

1. Decide scope (host vs container) and the crate before writing code.
2. Model the sampling loop: one long-lived instance, fixed interval, explicit units.
3. Verify refresh counts for every delta value.
4. Enable only the required features.
5. Check platform behavior for each field you expose.
6. Add error paths for `Unsupported`, permission errors, and disappearing processes.
7. Benchmark the refresh cost before polling faster than once per second.

## Port

- **Port id** — `skill://senior/rust-system-info` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes**
  1. Installed agent: `skill({ name: "rust-system-info" })` in OpenCode; Claude Code reads `<skills-dir>/rust-system-info/SKILL.md`.
  2. Orchestrator: read `SKILL.md`, then load only the references the task needs.
  3. Not installed: consumers MUST degrade gracefully using their own guidance and report the degraded mode. Never block on the pack.
- **Consumer contract** — `metadata.consumers` lists the agents that may load it; consumers reference it as `load skill senior-rust-system-info (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References are numbered `01`-`02`; keep them mutually consistent and cross-linked with relative paths.
- Version claims are floors or qualified with "verify upstream"; never present invented exact versions as fact.
- Anti-patterns and checklists close every reference; treat unchecked boxes as review findings.
