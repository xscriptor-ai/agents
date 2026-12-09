# Linux 7.x — internal map by layer

Snapshot: **2026-12-06**. Stable **7.3.8**, mainline **7.4-rc5**, LTS 6.18.67 /
6.12.121 / 6.6.164 / 6.1.194. Official docs: <https://docs.kernel.org/>.

## Release model

- Linus opens a 2-week merge window and ships ~7-9 rcs; the result is mainline.
  Stable maintains the current series with weekly patches; LTS branches (6.18,
  6.12, 6.6, 6.1...) are maintained for years.
- There is no stable internal ABI: symbols, structs and module APIs change
  between versions. The only untouchable contract is the userspace ABI ("we
  don't break user space").
- `linux-next` integrates subsystem trees before the merge window.

## Source tree (minimum map)

| Path | Contents | Reference |
|---|---|---|
| `arch/x86/` | boot, `entry/syscalls/syscall_64.tbl`, ACPI/APIC/PCI hooks, MMU | `05` |
| `kernel/` | scheduler, fork/exec, signals, timers, cgroups, RCU, locking | this doc |
| `mm/` | buddy, slab/slub, vmalloc, page cache, swap, THP, KASAN | this doc |
| `fs/` | VFS, ext4, btrfs, xfs, overlayfs, procfs, sysfs, 9p, fuse, virtiofs | `07` |
| `net/` | sockets, TCP/IP, netfilter, netlink, wifi (mac80211), virtio-net | this doc |
| `drivers/` | PCI, USB, NVMe, DRM/GPU, input, HID, sound, firmware | `05`, `06` |
| `security/` | LSM, SELinux/AppArmor, keys, lockdown | `08` |
| `rust/` | Rust kernel abstractions (`kernel` crate, `bindings`) | this doc |
| `samples/rust/` | example modules (misc, rust_minimal, ...) | this doc |
| `tools/` | perf, bpf, testing (kselftests), objtool | `08` |
| `Documentation/` | source of docs.kernel.org | this doc |

## Functional layers

### 1. Boot and firmware

- `arch/x86/boot/`: bzImage header, decompressor, `head_64.S`, hand-off to
  `start_kernel()`. The EFI stub (`arch/x86/boot/compressed/efi*`) lets the
  kernel be a PE image bootable by firmware/UEFI/UKI.
- Early: e820/UEFI memory map, early page tables, KASLR, `setup_arch()`,
  ACPI (`acpi_boot_init`), APIC, SMP bringup (INIT/SIPI), timers.
- `init/main.c`: `start_kernel()` → `rest_init()` → PID 1 (`init`/systemd) or the
  initramfs `rdinit`. Parameters in
  `Documentation/admin-guide/kernel-parameters.txt`.
- Typical Arch chain: firmware → systemd-boot/GRUB → UKI or kernel+initramfs →
  initramfs mounts root → `switch_root` → systemd. Details in `02`.

### 2. CPU, IRQ and time

- `kernel/sched/`: CFS/EEVDF scheduler, RT/DEADLINE classes, `sched_ext`
  (`CONFIG_SCHED_CLASS_EXT`, loadable BPF schedulers; Arch enables it),
  per-CPU runqueues, load balancing.
- `kernel/irq/`, `arch/x86/kernel/apic/`: IDT, LAPIC, IOAPIC, MSI/MSI-X, IPIs,
  affinity, `irqbalance`.
- Time: clocksource (TSC/HPET), clockevents (LAPIC), `hrtimers`, NOHZ/tickless,
  timekeeping, PTP/NTP.
- `kernel/rcu/`, `kernel/locking/`: RCU, mutex, rwsem, spinlocks, lockdep.

### 3. Memory

- Physical: buddy allocator, zones (DMA/DMA32/NORMAL), NUMA, hotplug, CMA,
  `memblock` in early boot.
- Virtual: 4/5-level page tables, `vmalloc`, `vmap`, direct map, KASLR, W^X,
  SMEP/SMAP, KPTI.
- Objects: slab/slub, per-CPU caches, `kmem_cache`, `kvmalloc`, `__GFP_*`.
- Userspace: `mmap`/`munmap`/`mprotect`/`mremap`, page cache, reclaim (LRU),
  swap/zswap/zram, THP, `madvise`, `memfd`, dma-buf heaps.
- Debug: KASAN, KFENCE, slub_debug, page_owner, `/proc/meminfo`,
  `/sys/kernel/debug/`.

### 4. Processes, IPC and syscalls

- `task_struct`, `clone`/`clone3`, `execve`, `wait4`, signals, `futex`,
  `pidfd`, `ptrace`, `seccomp`, capabilities, namespaces (pid/mnt/net/user/...),
  cgroups v2, keyrings.
- Syscalls: `arch/x86/entry/syscalls/syscall_64.tbl` (422 numbered entries up to
  465 in 7.3), `SYSCALL_DEFINE*`, `syscall_64.c`, vDSO.
- `io_uring` (async I/O), eBPF (verifier, maps, trampolines), `userfaultfd`,
  `memfd_secret`, `mseal`, `statmount/listmount` (new mount API).
- ABI and compatibility: see `04`.

### 5. VFS and filesystems

- `struct file/inode/dentry/super_block`, `file_operations`, page cache,
  `address_space`, writeback, `iomap`, `folio`.
- Filesystems: ext4, btrfs, xfs, f2fs, overlayfs, squashfs, erofs, fuse,
  virtiofs, 9p, nfs. Mounting: `mount/umount2`, new `fsopen/fsmount/move_mount`
  API, `mount_setattr`, mount namespaces.
- Integrity: fs-verity, dm-verity, IMA/EVM; encryption: fscrypt, LUKS
  (dm-crypt).
- Details for mounting Arch and X subvolumes: `07`.

### 6. Networking

- `sk_buff`, netdev, NAPI, XDP, tc, netfilter/nftables, conntrack.
- BSD sockets, TCP/UDP/RAW, UNIX, netlink (rtnetlink, genetlink, uevents),
  `SO_*`, `epoll`, `io_uring`.
- Wi-Fi: `mac80211` + `cfg80211` + per-chipset firmware (the driver alone is not
  enough).
- Virtualization: virtio-net, vhost-net, vDPA.

### 7. Drivers and device model

- Driver core: bus/device/driver, `probe()`, devres, `sysfs`, devtmpfs, udev.
- Buses: PCI/PCIe (ECAM, BARs, MSI-X, SR-IOV, AER), USB (xHCI), I2C, SPI,
  platform, ACPI, device tree (ARM).
- Block: NVMe (admin/IO queues, PRP/SGL), AHCI, virtio-blk, dm/md.
- Input: evdev/libinput, HID, xHCI; PS/2 is nearly extinct.
- Graphics: DRM/KMS/GEM/dma-buf/syncobj; see `06`.
- Firmware: `request_firmware()`, `/lib/firmware`, `linux-firmware` (20261124).

### 8. Security

- LSM (SELinux, AppArmor, Landlock, Yama, lockdown), seccomp, capabilities,
  namespaces, `no_new_privs`, IMA/EVM, dm-verity, module signatures.
- CPU mitigations: KASLR, KPTI, retpoline/IBRS, SRBDS, MDS, stack protector,
  CFI (Clang), shadow stack (CET) on new hardware.
- For a new kernel: W^X, SMEP/SMAP, NX, KASLR, guard pages, confined `unsafe`,
  DMA/IOMMU. See `08`.

### 9. Tracing and observability

- ftrace (function graph, kprobes, uprobes), perf, bpftrace/eBPF, tracepoints,
  `dynamic_debug`, `pstore`, netconsole, `crashkernel`/kdump, `sysrq`.
- In QEMU: `-serial mon:stdio`, `-s -S` + gdb, `-d int,guest_errors`, `-trace`,
  `-monitor`.

## Official documentation by layer

| Topic | URL |
|---|---|
| General index | https://docs.kernel.org/ |
| Admin/parameters/boot | https://docs.kernel.org/admin-guide/ |
| Core API (locking, memory, IRQ) | https://docs.kernel.org/core-api/ |
| Driver API | https://docs.kernel.org/driver-api/ |
| Filesystems | https://docs.kernel.org/filesystems/ |
| Networking | https://docs.kernel.org/networking/ |
| MM | https://docs.kernel.org/mm/ |
| Scheduler | https://docs.kernel.org/scheduler/ |
| x86 | https://docs.kernel.org/arch/x86/ |
| GPU/DRM | https://docs.kernel.org/gpu/ |
| Rust | https://docs.kernel.org/rust/ |
| Userspace API | https://docs.kernel.org/userspace-api/ |
| Security | https://docs.kernel.org/security/ |
| Testing | https://docs.kernel.org/dev-tools/testing-overview.html |
| Tracing | https://docs.kernel.org/trace/ |

## Build and configuration

```bash
# Interactive or base config
make menuconfig              # or make nconfig
make defconfig               # x86_64_defconfig
scripts/config --enable RUST --enable RUST_FW_LOADER_ABSTRACTIONS
make olddefconfig

# Toolchain: LLVM=1 is the best-supported path for Rust
make LLVM=1 rustavailable    # explains why Rust would fail
make LLVM=1 -j$(nproc)

# Install
sudo make modules_install
sudo make install            # or copy arch/x86/boot/bzImage + System.map

# zstd-compressed modules and BTF (like Arch)
scripts/config --enable MODULE_COMPRESS --enable MODULE_COMPRESS_ZSTD
scripts/config --enable DEBUG_INFO_BTF
```

Fine points:

- Rust needs `rustc`, `rust-src`, `bindgen`, `libclang`; the minimum depends on
  the series (docs 7.4 examples use Rust 1.85; Arch builds with 1.100.1).
  `make LLVM=1 rust-analyzer` generates `rust-project.json`.
- GCC for the kernel's C works, but Rust+LLVM is the supported setup; Arch
  builds C with GCC and Rust with rustc/LLVM (they coexist).
- `CONFIG_RUST=y` makes the abstractions visible; Rust drivers live in
  `rust/kernel/` and examples in `samples/rust/`.
- Modules: `CONFIG_MODULE_COMPRESS_ZSTD`, `INSTALL_MOD_STRIP=1`; headers in
  `/usr/lib/modules/$(uname -r)/build`; DKMS separately.

## Rust-for-Linux (state 2026-12)

- In mainline since 6.1; policy and guides at <https://rust-for-linux.com/>.
- Toolchain: `make LLVM=1` recommended; GCC/`rustc_codegen_gcc` experimental.
  `bindgen` + libclang required; `rust-src` to cross-compile `core`.
- Stable abstractions: `Arc`, `Mutex`, `SpinLock`, `pin-init` (`pin!`,
  `pin_init!`), `Device`, `Driver`, `File`, `Module`, `workqueue`, `task`,
  `time`, `sync`, `io`, `net`, `pci`, `platform`, `firmware`, `drm` (growing).
- Reference drivers in mainline: **Nova** (NVIDIA GSP), **Tyr** (ARM Mali),
  `null_blk`, Android Binder, ASIX PHY, AMCC QT2025 PHY, DRM panic QR.
- Out of tree: Rust NVMe, Apple AGX, PuzzleFS, the out-of-tree module template
  (<https://github.com/Rust-for-Linux/rust-out-of-tree-module>).
- Nova: `drivers/gpu/nova-core/` (PCI, GSP boot, command queue) +
  `drivers/gpu/drm/nova/` (DRM uAPI). Kconfig warns: *"work in progress and may
  not be functional"*. State in `06`; official TODO:
  <https://docs.kernel.org/gpu/nova/core/todo.html>.

## Useful numbers

- 422 numbered entries in `syscall_64.tbl` (up to 465; historical gaps exist).
- Arch `linux` 7.3.6: ~159 MB installed, zstd level 19 modules,
  `CONFIG_HZ=1000`, `PREEMPT_DYNAMIC`, `SCHED_CLASS_EXT`, `DEBUG_INFO_BTF`,
  `LTO_NONE`.
- Documentation 7.4.0-rc5; `linux-firmware` 20261124.

## What to copy and what not to copy for a new kernel

Copy (concepts, not GPL code): layering, firmware/arch/subsystem separation,
locking discipline, userspace ABI as a contract, syscall tables, the bus/device
driver model, Kconfig/Kbuild as an idea. Do not copy: GPL implementations,
internal structs, the KABI, or giant frameworks (netfilter, eBPF, io_uring)
before the basics work.
