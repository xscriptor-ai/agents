# Rust kernels: Asterinas, Redox, vibeOS, Rust-for-Linux

Snapshot: **2026-12-06**. Sources: Asterinas Book
(<https://asterinas.github.io/book/>), 0.19.0 announcement
(<https://asterinas.github.io/2026/10/13/announcing-asterinas-0.19.0.html>),
redox-os.org, the vibeOS GitHub repo, rust-for-linux.com.

## Why Rust (and what it does not solve)

Rust brings: memory safety without GC, ownership for concurrency, types that
prevent data races in safe code, and APIs that make misuse illegal (typed
capabilities). It does not solve: DMA/MMIO (still needs `unsafe`), functional
correctness, closed firmware, or ABI compatibility. A kernel is mostly **an
interface and hardware problem**, not a language problem.

## Asterinas (the most relevant for Linux ABI)

- **What it is**: a general-purpose Rust kernel, Linux userspace ABI
  compatible, with a **framekernel** architecture. Stated goal: a memory-safe,
  high-performance Linux alternative.
- **Maturity (0.19.0, 2026-10-13)**: 4-year project, >100 contributors, 250k
  lines (~200k Rust), **240+ syscalls** on x86-64, self-hosting (builds and
  boots Asterinas inside Asterinas NixOS), **Asterinas NixOS** distribution
  based on NixOS.
- **Framekernel**: the whole kernel in one address space (like a monolith), but
  split into:
  - **OSTD** (OS framework): the only place with `unsafe`; encapsulates MMIO,
    page tables, interrupts, DMA, synchronization. Small TCB.
  - **OS Services**: syscalls, FS, drivers, networking; **safe Rust only**.
  Result: microkernel-grade safety at monolithic speed.
- **OSTD + OSDK**: OSTD is an "std for OS development"; OSDK is the toolkit
  (build, QEMU, tests, templates) extending Cargo. OSTD can be used to build
  your own kernel. Publications: USENIX ATC 2025, SOSP 2025 (CortenMM, best
  paper), ASE/ICSE 2026.
- **Platforms**: x86-64 **Tier 1**, x86-64 TDX Tier 2, **AArch64 Tier 2**
  (GICv3, generic timer, PL031 RTC, PL011 UART, virtio-mmio; BusyBox and vDSO),
  RISC-V Tier 2, LoongArch Tier 3. Development hosts: x86-64 and ARM64.
- **Hardware/virtualization**: QEMU, Firecracker/PVH, TDX; mature virtio-fs,
  rewritten overlayfs, `fsopen`/new mount API, mount propagation.
- **Graphics (0.19)**: new **DRM** subsystem (`aster-drm`): `/dev/dri`, GEM
  dumb buffers, KMS, `devtmpfs`; Xorg with the `modesetting` driver and Mesa
  software OpenGL. 3D games in the demo. **No** real GPU acceleration and no
  NVIDIA; it is KMS + software.
- **Device model (0.19)**: `aster-device`, a Rust counterpart of Linux's driver
  core (buses, classes, typed attributes, devtmpfs).
- **Hypervisor (0.19)**: Intel VMX support in OSTD (VMCS, EPT, guest state);
  ~2,000 unsafe lines and a ~100-line safe hypervisor.
- **Linux modules**: **no**, and never: "does not, nor will it in the future,
  support the loading of Linux kernel modules". This is key for NVIDIA.
- **License**: **MPL-2.0** (file-level weak copyleft; allows linking
  proprietary code). No CLA.
- **Repo**: `kernel/`, `ostd/`, `osdk/`, `distro/`, `book/`, `test/`, `tools/`.
  Build: `make kernel && make run_kernel`; Docker
  `asterinas/dev:0.19.0-20261012` or `nix develop`. Docs:
  <https://asterinas.github.io/book/>.

**Why it matters for X**: it is the best blueprint and a possible base. It
provides Linux ABI, syscalls, VFS, networking, virtio, software DRM, OSDK and a
distro that proves real userland. If X wants a Rust kernel running Arch,
starting from Asterinas saves years; if the goal is learning, it is a reference
even if you write your own kernel.

## Redox OS (the most popular "OS in Rust")

- **What it is**: Unix-like OS, **microkernel**, written in Rust, since 2015.
  Current version **0.9.0**. Mostly MIT.
- **Design**: minimal kernel; **userspace drivers**; services via **schemes**
  (Plan 9-style resources); `relibc` (a Rust libc); COSMIC desktop; `redoxfs`
  (ZFS-inspired).
- **Compatibility**: **source** compatibility with POSIX/Linux/BSD (not binary
  compatibility with Linux); GCC/LLVM; uutils; many ported programs. Supports
  POSIX signals, threads, Unix sockets.
- **Graphics**: Orbital (its own compositor), partial X11/Wayland, Mesa
  **llvmpipe/lavapipe** (software), software GL/Vulkan. **No real GPU
  acceleration** (userspace drivers, no NVIDIA).
- **Hardware**: x86 (32/64), ARM64, RISC-V; NVMe, SATA, USB, PS/2, full-disk
  encryption; good virtualization support.
- **Why it matters for X**: ideas for userspace drivers, schemes/capabilities,
  relibc, porting programs; **not** the path to Arch binaries or NVIDIA. It
  proves a complete Rust OS is possible, but binary Linux compatibility is a
  different problem.

## vibeOS (LLM demo, arm64)

- arm64 OS from scratch in Rust, **QEMU `virt` only**, device tree, virtio
  (gpu/input/blk/net/rng), PL011, GICv2/v3, PSCI, PL031. No ACPI, no real
  hardware, no sound, IPv4 only, single user.
- **739 KiB** kernel, 10.8 MiB image, 259k lines, 0 crates, 4 days of LLM
  agents. Breakdown: kernel 34k, libraries 141k, programs 68k.
- Pure, host-testable libraries: `gfx` (2D + TrueType), `ui` (widgets), `wm`
  (compositor), `term`, `fs` (CoW), `net`, `http`, `json`, `html`, `crypto`,
  `tls`, `ssh`, `flate`, `archive`, `text`.
- **MIT**: `gfx`/`ui`/`wm`/`term` can be reused with attribution. This is
  exactly the kind of code a new kernel does not want to write by hand.
- **Why it matters for X**: boot, MMU, scheduler, compositor, toolkit,
  terminal, CoW FS and test discipline; **not** real hardware or Linux ABI (its
  ABI is its own).

## Rust-for-Linux (Rust inside Linux)

- Project adding Rust to the Linux kernel; in mainline since 6.1. It is not a
  new kernel: it is a second language implementation inside the C kernel.
- Toolchain: `make LLVM=1` is the supported setup; GCC/`rustc_codegen_gcc` is
  experimental. `rustc`, `rust-src`, `bindgen`, `libclang`; the minimum Rust
  version depends on the series (docs 7.4 use 1.85; Arch uses 1.100.1).
- Infrastructure: `rust/kernel/` (abstractions), `pin-init`, `samples/rust/`,
  KUnit for Rust, a `rust-analyzer` target, an out-of-tree template.
- In-tree drivers: **Nova** (NVIDIA GSP), **Tyr** (ARM Mali), `null_blk`,
  Binder, ASIX PHY, AMCC QT2025 PHY, DRM panic QR. Out of tree: NVMe, Apple
  AGX, PuzzleFS.
- **Why it matters for X**: it is the lowest-risk way to improve X **without
  changing the kernel**: Rust modules, drivers, tools; NVIDIA keeps working
  with the official driver. It is also the source of the abstractions Nova
  needs.

## Comparison

| Project | Type | Linux ABI | Linux modules | Real hardware | GPU | License | Maturity |
|---|---|---|---|---|---|---|---|
| **Linux** | C+Rust monolith | native | yes | broad | NVIDIA/AMD/Intel | GPL-2.0 | production |
| **Asterinas** | Rust framekernel | 240+ syscalls | **no** | VM (x86/ARM) | DRM+software | MPL-2.0 | 0.19, 4 years |
| **Redox** | Rust microkernel | source, not binary | no | x86/ARM/RISC-V | Orbital/llvmpipe | MIT | 0.9, 10+ years |
| **vibeOS** | Rust monolith | its own | no | **no** (QEMU) | virtio-gpu | MIT | 4-day demo |
| **Nova** | Rust driver in Linux | Linux KABI | yes (it is Linux) | yes (Turing+) | NVIDIA GSP | MIT | WIP |
| **Rust-for-Linux** | Rust in Linux | native | yes | broad | official | GPL-2.0 | mainline |
| **NVIDIA open** | Linux module | Linux KABI | yes | yes | NVIDIA | MIT | production |

## Recommended decision for X

1. **Now**: Rust in userspace (xpm/xpkg already are) and, if kernel work is
   wanted, Rust-for-Linux for modules/tools. NVIDIA stays intact.
2. **Learning/demo kernel**: vibeOS as a boot/UI reference and Asterinas as an
   ABI reference; do not promise real hardware.
3. **A real Arch-capable kernel**: fork/upstream **Asterinas** (or build on
   OSTD) with an Arch userland. It is the only credible route to Linux ABI
   without rewriting 30 years of kernel.
4. **NVIDIA**: out of scope for any new kernel. Passthrough (X Linux in a VM)
   or the Linux KABI (then it is Linux). Nova is the long-term hope, but inside
   Linux and still WIP.
