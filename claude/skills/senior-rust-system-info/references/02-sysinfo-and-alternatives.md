# sysinfo, procfs, and Cross-Platform Host Metrics

Scope: maintaining `sysinfo` 0.40, reading Linux internals with `procfs`, cgroup v2 limits in containers, `ps`/`top`-style CPU accounting, platform differences, and migrating from `sysinfo` to `sinf`. Use alongside `./01-sinf.md`.

## sysinfo 0.40 (still valid, wide platform matrix)

`sysinfo` 0.30 replaced the old API wholesale; 0.40 continues that model. If you see `System::new_all()` + `refresh_system()` in a snippet, it predates 0.30 and is obsolete.

```rust
use sysinfo::{System, ProcessesToUpdate, ProcessRefreshKind};

let mut sys = System::new_all();
// CPU usage needs two samples separated by time
std::thread::sleep(sysinfo::MINIMUM_CPU_UPDATE_INTERVAL);

for (pid, process) in sys.processes() {
    println!("[{pid}] {} {:?}", process.name().to_string_lossy(), process.cpu_usage());
}

// refresh only what you use
sys.refresh_processes_specifics(
    ProcessesToUpdate::All,
    true,
    ProcessRefreshKind::nothing().with_cpu().with_memory(),
);
```

Key 0.30+ facts:

- `Process::name()` returns `&OsStr` (convert with `to_string_lossy`); `Process::exe()` returns `Option<&Path>`.
- `System::refresh_all()` exists but refreshes everything; prefer `refresh_processes_specifics`, `refresh_cpu_usage`, `refresh_memory`.
- `sysinfo::MINIMUM_CPU_UPDATE_INTERVAL` is the minimum window for meaningful CPU deltas; sleeping less yields noisy percentages.
- Disks/Networks/Users are separate collections with `new_with_refreshed_list()` and `refresh*`.
- `Disks::list()`, `Networks::list()`, `Users::list()` — iterating the collection directly is no longer the pattern.
- `System::uptime()`, `System::load_average()`, `System::boot_time()` are associated/instance calls depending on version; check signatures for the pinned patch.
- The crate moved toward the `sysinfo` GitHub org; 0.40.x is the current stable line (verify upstream).

Migration notes from pre-0.30:

| Old | New |
|---|---|
| `System::new_all()` then `refresh_all()` | `System::new_all()` then targeted refreshes |
| `RefreshKind::new().with_cpu(CpuRefreshKind::everything())` | same shape, but process/disks/network have their own kinds |
| `process.name()` → `&str` | `process.name()` → `&OsStr` |
| `system.disks()` | `Disks::new_with_refreshed_list()` |
| `MINIMUM_CPU_UPDATE_INTERVAL` ignored | sleep at least this long between CPU samples |

## Migrating sysinfo → sinf

`sinf` keeps a familiar shape but is typed and feature-gated.

| sysinfo | sinf |
|---|---|
| `System::new_all()` | `System::new_with_specifics(RefreshKind::everything())?` |
| `system.refresh_all()` | `sys.refresh_all()` |
| `system.total_memory()` | `sys.total_memory()` |
| `system.used_memory()` | `sys.used_memory()` |
| `system.cpus()` | `sys.cpus()` |
| `system.processes()` | `sys.processes()` |
| `System::name()` | `System::name()?` |
| `System::os_version()` | `System::os_version()?` |
| `Disks::new_with_refreshed_list()` | same idea via `sinf::disk::Disks` |
| `Networks::new_with_refreshed_list()` | `sinf::network::Networks` |

Differences to plan for:

- `sinf` returns `Result` on constructors and some statics; thread `?` or map errors.
- Hardware inventory is a distinct one-shot API (`sinf::hardware::Hardware`), not part of `System`.
- GPU is a first-class module in `sinf`; `sysinfo` historically did not cover it.
- License differs (sinf is GPL-3.0-or-later); review before adoption.
- MSRV is higher (1.95 at 0.1.x); confirm your toolchain policy.

Do not migrate a stable service only for novelty; migrate when you need typed hardware/GPU inventory, a cleaner refresh model, or the safety guarantee.

## procfs (Linux deep dive)

`procfs` parses `/proc` and `/sys` directly. Use it when you need fields the higher-level crates do not expose, or when you must match node-exporter semantics.

```rust
use procfs::process::Process;

let me = Process::myself()?;
println!("pid={} state={:?}", me.pid, me.stat()?.state);
for task in me.tasks()? {
    let t = task?;
    println!("tid={} utime={}", t.tid, t.stat()?.utime);
}
```

Common interfaces:

| Path | Data |
|---|---|
| `/proc/stat` | Aggregate and per-CPU jiffies (user/system/idle/iowait/…) |
| `/proc/meminfo` | MemTotal/MemAvailable/Buffers/Cached/Swap* |
| `/proc/<pid>/stat` | Process state, utime/stime, RSS, threads |
| `/proc/<pid>/status` | VmRSS, VmSize, Uid/Gid, Threads |
| `/proc/<pid>/io` | rchar/wchar/read_bytes/write_bytes |
| `/proc/<pid>/smaps_rollup` | Accurate PSS/RSS for a process |
| `/proc/net/dev` | Per-interface byte/packet counters |
| `/proc/diskstats` | Per-device IO counters |
| `/proc/loadavg` | 1/5/15-minute load + runnable/total |
| `/sys/class/hwmon/*` | Temperature/fan/voltage sensors |
| `/sys/class/power_supply/*` | Battery state and capacity |

Notes:

- `/proc/<pid>` is a snapshot; files can change or disappear mid-read. Handle `NotFound` per file.
- `smaps_rollup` is much cheaper than parsing full `smaps` and gives PSS (shared pages counted proportionally).
- Some fields require root or CAP_SYS_PTRACE (`/proc/<pid>/io`, environ). Report "unavailable" rather than failing.
- Jiffies are `sysconf(_SC_CLK_TCK)` (usually 100) per second; convert to seconds explicitly.
- `procfs` is Linux-only; gate it with `#[cfg(target_os = "linux")]`.

## CPU accounting from /proc/stat

The reliable algorithm:

1. Sample `cpu` totals: `user nice system idle iowait irq softirq steal guest guest_nice`.
2. Sum the deltas between two samples.
3. `busy = total_delta - idle_delta - iowait_delta` (iowait is idle for usage purposes).
4. `usage% = busy / total_delta * 100`.

```text
cpu  100 0 50 1000 20 0 5 0 0 0
```

- `guest` is already included in `user`; do not double count.
- On virtualized hosts, `steal` indicates time the hypervisor took; surface it separately.
- Per-CPU lines (`cpu0`, `cpu1`, …) allow per-core usage and imbalance detection.
- `top` shows a smoothed value; your raw percentages will differ slightly because of sampling windows.

## Memory accounting from /proc/meminfo

- `MemAvailable` is the kernel's estimate of memory available to new workloads; prefer it over `MemFree`.
- `used = MemTotal - MemAvailable` is a good headline number.
- `Buffers + Cached` is reclaimable; do not count it as "used".
- `SwapTotal/SwapFree` for swap; `Dirty` and `Writeback` for IO pressure.
- `SReclaimable` (kernel slab) is reclaimable and often omitted by naive tools.
- PSS from `smaps_rollup` is the honest per-process number for containers with shared libraries.

## cgroup v2 in containers

Inside Docker/Kubernetes, host-level `/proc/meminfo` and `/proc/cpuinfo` overstate the container's resources. Read cgroup v2 files instead.

| Need | File |
|---|---|
| Memory limit | `/sys/fs/cgroup/memory.max` (`max` = unlimited) |
| Current memory | `/sys/fs/cgroup/memory.current` |
| Memory events | `/sys/fs/cgroup/memory.events` (`oom`, `oom_kill`) |
| CPU limit | `/sys/fs/cgroup/cpu.max` (`quota period`, `max` = unlimited) |
| CPU usage | `/sys/fs/cgroup/cpu.stat` (`usage_usec`, `throttled_usec`) |
| Process count | `/sys/fs/cgroup/pids.current`, `pids.max` |
| IO | `/sys/fs/cgroup/io.stat` |

Deriving CPU limit:

```text
cpu.max = "50000 100000"  -> 50000/100000 = 0.5 CPU = 50% of one core
```

- cgroup v1 paths (`/sys/fs/cgroup/memory/memory.limit_in_bytes`) still exist on older hosts; detect v2 first (`/sys/fs/cgroup/cgroup.controllers` exists on v2).
- Kubernetes requests/limits also appear in pod annotations and the downward API; cgroup is the ground truth at runtime.
- `cpu.stat` is cumulative microseconds; diff over time for usage, and report `throttled_usec` as a health signal.
- Prometheus `container_*` / `node_*` metrics and `cAdvisor` read the same files; matching them makes your agent consistent with dashboards.

## Platform differences that bite

| Concern | Linux | Windows | macOS | BSD |
|---|---|---|---|---|
| Process name | `/proc/<pid>/comm` | executable name | `proc_pidinfo` | `kinfo_proc` |
| CPU usage | jiffies deltas | `GetProcessTimes` | mach task info | `kinfo_proc` |
| Memory semantics | RSS/PSS | working set/private | resident/physical footprint | RSS |
| Disk kind | rotational flag (often absent on NVMe) | seek penalty | SSD/HDD heuristic | device type |
| Sensors | hwmon | WMI/PDH | SMC | limited |
| Interface names | `eth0`, `enp*` | `Ethernet`, GUIDs | `en0`, `utun*` | device names |
| Permissions | `/proc/<pid>/io` needs cap | mostly available | per-process info limited | varies |

Practical rules:

- Never key persisted state on interface or disk names; use MAC/device IDs.
- Treat "unknown" as a valid value for kind/health/sensors.
- On macOS, memory pressure (not raw free memory) is the user-facing signal; map `memory_pressure` if you can.
- On Windows, working set differs from private bytes; label accordingly.

## `ps`/`top`-style process CPU

- Per-process CPU% is `(utime_delta + stime_delta) / wall_delta / ncpus * 100` depending on whether you want per-core or normalized values; document which.
- `top` may show >100% per process on multicore (per-core scale). If you mimic `top`, use per-core and state it.
- Threads add complexity: aggregate thread CPU or report per-thread with `ThreadKind`.
- Zombies have no CPU; filter `ProcessStatus` zombies from "running" counts.
- Process memory: RSS double counts shared pages, PSS does not; choose per use case.

```rust
// per-core scale, from two snapshots
let d_cpu = proc_cpu_after - proc_cpu_before;
let d_wall = wall_after - wall_before;
let percent = d_cpu.as_secs_f64() / d_wall.as_secs_f64() * 100.0;
```

## Building a poller

Recommended loop:

```rust
let mut sys = System::new_with_specifics(RefreshKind::everything())?;
let interval = std::time::Duration::from_secs(1);
sys.refresh_all();
loop {
    std::thread::sleep(interval);
    sys.refresh_all();
    // now CPU/process/net/disk rates are valid for `interval`
    emit_metrics(&sys);
    if shutdown.load(Ordering::Relaxed) { break; }
}
```

- One thread for sampling, a channel to the renderer/collector; do not block the sampler on slow output.
- Back off on error; a sensor that fails once usually keeps failing.
- Expose a `--interval` flag with a sane floor (>= 500 ms for CPU percent).
- For async services, run sampling in `spawn_blocking` (sysinfo/sinf reads files synchronously).
- Cap cardinality: aggregate per-process metrics for the top-N, not every PID, when emitting to metrics backends.

## Anti-Patterns

- Copying pre-0.30 `sysinfo` snippets (`refresh_system`, `System::new_all` + one refresh).
- Calling `Process::name()` as `&str` on 0.30+ (it is `&OsStr`).
- Reporting `MemFree` as free memory and declaring the host at 99% used.
- Ignoring cgroup limits in containers and paging on host totals.
- Treating `cpu.max` as a percentage without dividing quota by period.
- Parsing `uname`/`System::name()` for distro logic.
- Reading `/proc/<pid>/io` without handling permission errors.
- Sampling faster than the consumer can emit; queue growth.
- Assuming NVMe reports rotational/SSD kind.

## Checklist

- [ ] `sysinfo` API matches 0.30+ (targeted refreshes, `OsStr` names, minimum CPU interval).
- [ ] Migration to `sinf` justified; license and MSRV reviewed.
- [ ] Linux-only code gated with `#[cfg(target_os = "linux")]`.
- [ ] cgroup v2 detected and limits used in containers; v1 fallback documented.
- [ ] CPU accounting excludes guest double-count and separates steal.
- [ ] Memory uses `MemAvailable`/`used` semantics, not `MemFree`.
- [ ] Process memory choice (RSS vs PSS) documented.
- [ ] Poller uses one instance, one thread, bounded output, and backoff.
- [ ] Names/IDs not assumed stable across reboots.
