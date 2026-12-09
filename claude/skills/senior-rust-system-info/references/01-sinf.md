# sinf: Typed System Information

Scope: the `sinf` crate (0.1.x, 2026) — module layout, features, the `System` refresh model, processes, CPU/memory, disks, network, GPU/components/users, hardware inventory, platform matrix, and error handling. `sinf` is the recommended replacement for `sysinfo` in new Rust code.

## What sinf is

- Safe, typed system-information reader: `#![forbid(unsafe_code)]`, no `libc` in your code.
- **Snapshot oriented**: refresh returns typed values; derived rates are computed by the crate from two samples.
- **Feature gated**: you pay only for the domains you enable.
- License: **GPL-3.0-or-later** (check this against your project's license before adopting), MSRV **1.95** at 0.1.x. Pin an exact patch and verify on docs.rs.
- Model: a long-lived `System` for CPU/memory/processes; separate collections for `Disks`, `Components`, `Gpus`, `Networks`, `Users`, `Groups`; `Hardware` for one-shot inventory.

## Feature flags

| Feature | Enables | Turn on when |
|---|---|---|
| `system` | `System`, CPU, memory, processes | Almost always |
| `disk` | `Disks`, partitions, IO, health | Monitoring storage |
| `component` | `Components` (temperature, fan) | Hardware sensors |
| `gpu` | `Gpus` | GPU telemetry |
| `network` | `Networks`, routes, wireless | Network monitoring |
| `user` | `Users`, `Groups` | Session/account info |
| `hardware` | `Hardware` inventory | Asset/inventory tools |
| `serde` | `Serialize`/`Deserialize` for snapshots | JSON export, caching samples |
| `multithread` | Rayon-backed refresh | Many CPUs/processes; measure first |
| `apple-sandbox` | Sandbox-friendly paths | macOS App Store targets |
| `linux-tmpfs` | tmpfs handling | Linux disk reporting |
| `debug` / `fuzzing` | Diagnostics / fuzz harness | Development only |

```toml
[dependencies]
sinf = { version = "0.1", default-features = false, features = ["system", "disk", "network"] }
```

Disabling default features keeps the build lean; re-enable `serde` only if you persist snapshots.

## Module map

| Module | Key types |
|---|---|
| `system` | `System`, `Process`, `Cpu*`, `Memory*`, `RefreshKind`, `CpuRefreshKind`, `MemoryRefreshKind`, `ProcessRefreshKind`, `ProcessesToUpdate`, `UpdateKind`, `LoadAvg`, `CGroupLimits`, `Signal`, `Pid` |
| `disk` | `Disk`, `Disks`, `DiskKind`, `DiskRefreshKind`, `Partition`, `DiskHealth`, `DiskIo`, `InodeUsage` |
| `component` | `Component`, `Components` |
| `gpu` | `Gpu`, `Gpus`, `PCI` |
| `network` | `Networks`, `NetworkData`, `MacAddr`, `IpNetwork`, `InterfaceOperationalState`, `Route`, `Connection`, `WirelessInfo` |
| `user` | `User`, `Users`, `Group`, `Groups` |
| `hardware` | `Hardware`, `Bios`, `Board`, `Chassis`, `MemoryDevice`, `NetworkDevice`, `PciDevice`, `UsbDevice`, `Battery`, `Sensor`, `SensorKind`, `Display`, `StorageDevice` |
| `common` | `DiskUsage`, `Uid`, `Gid` |
| `prelude` | Common re-exports |
| `Error` | Crate error type (`Unsupported`, IO, parse, …) |

## Basic use

```rust
use sinf::system::{RefreshKind, System};

fn main() -> Result<(), sinf::Error> {
    let mut sys = System::new_with_specifics(RefreshKind::everything())?;
    sys.refresh_all();

    println!("host: {} {}", System::name()?, System::os_version()?);
    println!("kernel: {}", System::kernel_long_version()?);
    println!("memory: {} / {} bytes", sys.used_memory(), sys.total_memory());

    for (pid, process) in sys.processes() {
        println!("[{pid}] {:?} cpu={:.1}%", process.name(), process.cpu_usage());
    }
    Ok(())
}
```

- `System::new_with_specifics` returns `Result` because host probing can fail.
- Static queries (`System::name`, `os_version`, `kernel_version`, `long_os_version`, `distribution_id`, `distribution_id_like`, `kernel_long_version`) are associated functions: they do not need a live instance and may return `Result<&str>`/`Result<String>`.
- `refresh_all()` refreshes every enabled domain; prefer targeted refreshes in hot loops.

## Refresh semantics

The single most common bug is reading before refreshing, or expecting CPU percentages from one call.

```rust
let mut sys = System::new_with_specifics(RefreshKind::everything())?;

sys.refresh_all();                 // sample 1: establishes baseline
std::thread::sleep(std::time::Duration::from_millis(500));
sys.refresh_all();                 // sample 2: deltas are now valid
let cpu = sys.global_cpu_usage(); // percent over the 500 ms window
```

| Value class | Behavior |
|---|---|
| Totals/identity (memory, hostname, topology) | Valid after one refresh |
| Percentages and rates (CPU, process CPU, net, disk IO) | Need two refreshes with elapsed time |
| Cumulative counters (bytes since boot) | Valid after one refresh; diff yourself if you want rates |
| Process list | New processes appear after refresh; exited PIDs vanish |

Rules:

1. Reuse one `System` and one set of collections for the lifetime of the poller.
2. Pick a sampling interval and keep it stable; percent values are relative to the time between refreshes.
3. Do not refresh more often than you consume; refreshing is O(processes) and reads many files on Linux.

## Processes

- `sys.processes()` yields `(Pid, &Process)`; iterate to build your own view.
- `Process` exposes name, executable path, cmd line, status, PID/PPID, user/group, start time, run time, memory (RSS/virtual), CPU usage, disk IO, threads, environment (permission-dependent).
- `ProcessStatus`: running/sleeping/zombie/etc.; map to your own enum at the boundary.
- `Signal` + kill helpers: sending signals is privileged and destructive — guard it behind explicit user intent, never in a monitoring loop.
- `ProcessesToUpdate` and `ProcessRefreshKind` let you refresh only CPU or only memory for all/new processes; use this to keep large-host polling cheap.
- Disappearing processes: a PID can vanish between refresh and read; treat absent lookups as `None`, not as an error to propagate.

```rust
use sinf::system::{ProcessRefreshKind, ProcessesToUpdate};

sys.refresh_processes_specifics(
    ProcessesToUpdate::All,
    true, // remove dead processes
    ProcessRefreshKind::nothing().with_cpu().with_memory(),
);
```

Method names above are representative of the 0.1 refresh API; confirm the exact builder names on docs.rs for the pinned patch.

## CPU

- `sys.cpus()` returns per-logical-CPU `Cpu` views (brand, frequency, usage).
- `sys.global_cpu_usage()` is the aggregate percent.
- `CpuDetails`/`CpuCore`/`CpuSocket`/`CpuCache` describe topology (physical cores, sockets, caches, NUMA on Linux).
- `CpuState` reports per-state time (user/system/idle/iowait) on supporting platforms.
- Frequency is often reported in MHz; convert to Hz explicitly and note that laptop CPUs vary per core.
- Topology (sockets/cores) is stable; refresh it once, not every tick.

## Memory

- `total_memory()`, `used_memory()`, `available_memory()` are in bytes.
- `MemoryDetails` carries richer breakdown (buffers, cache, swap) where the platform exposes it.
- `MemoryModule`/`MemoryPressure`/`ZramDevice`/`HugePages`/`NumaNode` are Linux-oriented extras; treat missing fields as `None`.
- **Container caveat**: totals usually reflect the host, not the cgroup limit. See cgroup section in `./02-sysinfo-and-alternatives.md`.
- Do not compute `used = total - free`; use the crate's `used_memory()` so buffers/cache are handled consistently.

## Disks

```rust
use sinf::disk::{Disks, DiskRefreshKind};

let mut disks = Disks::new_with_refreshed_list();
for disk in disks.list() {
    println!("{} {:?} {} / {}", disk.mount_point().display(), disk.kind(),
             disk.available_space(), disk.total_space());
}
disks.refresh(true); // true = refresh IO/health where supported
```

- `Disk` = filesystem/mount view (mount point, total/available, removable, kind).
- `Partition` = block-device partition; `DiskIo` = cumulative read/written bytes and IOPS; `DiskHealth` = SMART-style data where available.
- `DiskKind` (SSD/HDD/Unknown) is heuristic on some platforms; do not hard-depend on it.
- `InodeUsage` matters on many-small-file filesystems; check it alongside byte usage.
- tmpfs/overlay mounts inflate counts in containers; filter by mount point or `linux-tmpfs` behavior deliberately.

## Network

- `Networks::new_with_refreshed_list()` builds per-interface data.
- `NetworkData`: received/transmitted bytes, packets, errors, per-interface. Byte counters are cumulative; diff over time for throughput.
- `MacAddr`, `IpNetwork`, `InterfaceOperationalState` (up/down/unknown) describe addressing and link state.
- `Route`/`Connection` expose routing and socket tables where supported; they are expensive — refresh on demand.
- `WirelessInfo` is platform-specific (signal, SSID); expect `None` on servers.
- Interface names are not stable across reboots on all platforms; key on MAC or index when persisting.

## GPU, components, users

- `Gpus` enumerates GPUs with vendor/name/memory where available; `PCI` gives bus identifiers. Deep NVIDIA metrics need NVML; `sinf` gives inventory-level data.
- `Components` reports temperature/fan/voltage sensors; sensor availability is highly device-specific, so always handle empty lists.
- `Users`/`Groups` map UID/GID to names for process and session display; cache them, they change rarely.

## Hardware inventory

- `Hardware` is a **one-shot, expensive** inventory: BIOS, board, chassis, memory modules, network/USB/PCI devices, batteries, sensors, displays, storage devices.
- Supported on Linux/Android/Windows; on macOS/iOS/BSD expect `Error::Unsupported` for the inventory call. Do not call it in a polling loop.
- Ideal for asset management, fleet snapshots, and support bundles; serialize once with the `serde` feature.

```rust
use sinf::hardware::Hardware;

match Hardware::new() {
    Ok(hw) => println!("board: {:?}", hw.board()),
    Err(sinf::Error::Unsupported) => eprintln!("hardware inventory not supported here"),
    Err(e) => return Err(e),
}
```

## Platform matrix

| Domain | Linux/Android | Windows | macOS/iOS | FreeBSD/NetBSD |
|---|---|---|---|---|
| CPU/memory/processes | yes | yes | yes | yes |
| Disks/partitions | yes | yes | yes | yes (varies) |
| Network | yes | yes | yes | yes (varies) |
| Components (sensors) | device-dependent | partial | partial | limited |
| GPU inventory | yes | yes | partial | limited |
| Hardware inventory | yes | yes | `Unsupported` | `Unsupported` |
| cgroup limits | yes (v2) | n/a | n/a | n/a |

Static strings such as `System::name()`/`os_version()` return platform-formatted text; do not parse them for logic. Use `distribution_id`/`distribution_id_like` for distro identity on Linux.

## Errors

- Match `sinf::Error::Unsupported` explicitly and downgrade gracefully.
- Treat IO/permission failures as expected on locked-down hosts (containers, sandboxes).
- Never `unwrap()` a host probe in a long-running service; a missing sensor must not crash the poller.
- Log once per failing domain, not once per tick, to avoid log floods.

## Anti-Patterns

- Creating `System::new_with_specifics` inside the render/request loop.
- Reading CPU percent after a single refresh (always 0 or meaningless).
- `unwrap()` on `name()`/`os_version()`/`Hardware::new()`.
- Enabling all features "just in case", then shipping a bloated binary.
- Parsing `System::name()`/`long_os_version()` strings to detect the distro.
- Assuming `used_memory()` equals the container's memory limit.
- Calling `Hardware::new()` every tick.
- Treating a vanished PID as a fatal error.
- Refreshing routes/connections at high frequency.

## Checklist

- [ ] Crate and scope (host vs container) chosen deliberately.
- [ ] One long-lived `System`/collection reused across ticks.
- [ ] Delta values refreshed twice with a documented interval.
- [ ] Only required features enabled; `serde` only if persisting.
- [ ] `Error::Unsupported` and permission errors handled without panics.
- [ ] Container totals reconciled with cgroup limits (or explicitly labeled host totals).
- [ ] Units (bytes, Hz, ns) and clock source documented.
- [ ] `Hardware` inventory called once, guarded, and not in a loop.
- [ ] Log volume bounded (per-domain, not per-tick).
