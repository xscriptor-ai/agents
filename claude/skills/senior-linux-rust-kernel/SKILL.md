---
name: senior-linux-rust-kernel
description: Reference pack (December 2026) for Linux 7.x internals, Arch kernel packaging
  and boot (linux 7.3.6.arch1, linux-lts 6.18, mkinitcpio 42.2, UKI, sched_ext, Rust),
  Rust kernels (Asterinas 0.19 framekernel/OSTD, Redox 0.9, vibeOS), Rust-for-Linux
  and Nova, Linux userspace ABI compatibility, x86_64 UEFI/ACPI/PCIe/NVMe/xHCI/DRM,
  and NVIDIA GSP strategy. Use when studying kernel layers, building or packaging
  kernels, designing a Linux-ABI Rust kernel that boots Arch userland, planning an
  X Linux kernel, or deciding the NVIDIA/GPU path.
---

# Linux + Rust Kernel Reference (December 2026)

Reference pack for studying how Linux is built today, how Arch packages and
boots its kernel, how Rust kernels are built (Asterinas, Redox, vibeOS,
Rust-for-Linux), and what it would take to build a Rust kernel for X Linux that
runs Arch userland (and how far NVIDIA support can realistically go). Version
numbers are a snapshot of **2026-12-06**: if you read this months later, refresh
the snapshot first.

## Version snapshot (verified)

| Component | Current version | Note |
|---|---|---|
| Linux stable | **7.3.8** | mainline **7.4-rc5**; linux-next 2026-12-04 |
| Linux LTS | **6.18.67**, 6.12.121, 6.6.164, 6.1.194, 5.15.227, 5.10.276 | 6.18 is the "new" LTS |
| Arch `linux` | **7.3.6.arch1-2** (PKGBUILD already at 7.3.7.arch1) | core, x86_64 |
| Arch others | lts **6.18.66**, zen **7.3.6.zen1**, hardened **7.3.7.hardened1**, rt **7.2.15.rt3**, rt-lts **6.18.66.rt10** | |
| mkinitcpio | **42.2** | `provides=initramfs`; systemd initramfs by default |
| linux-firmware | **20261124** | includes `linux-firmware-nvidia` (GSP) |
| Rust in Arch kernel | **rustc 1.100.1**, LLVM **23.1.5**, `CONFIG_RUST=y` | GCC host, `CONFIG_CC_IS_GCC=y` |
| Asterinas | **0.19.0** (2026-10-13) | 240+ syscalls x86-64, DRM, aarch64; MPL-2.0 |
| Redox OS | **0.9.0** | microkernel, userspace drivers, MIT |
| vibeOS | main (2026-12) | arm64 QEMU demo, 739 KiB, MIT |
| NVIDIA open modules | **620.85.02** | Turing+ GSP, Linux >= 4.15, MIT |
| Kernel docs | **7.4.0-rc5** | docs.kernel.org |

## The four layers you must not confuse

| Layer | Contract | Consumed by | Replaceable without touching the rest |
|---|---|---|---|
| **Firmware/boot** | UEFI, ACPI, GOP, GPT | board firmware | yes |
| **Userspace ABI** | syscalls, ioctl, /proc, /sys, netlink, ELF | glibc, bash, pacman, systemd, Wayland | yes, if implemented correctly (WSL1, gVisor, Asterinas) |
| **Module KABI** | Linux internal structs/symbols, DRM/KMS, dma-buf | `nvidia.ko`, amdgpu, i915, DKMS | **no**: it means being Linux inside |
| **Packaging/distro** | PKGBUILD, mkinitcpio, UKI, pacman, signed repos | Arch and X Linux | yes, orthogonal to the kernel |

Rule of thumb: **a Rust kernel can be Linux userspace ABI compatible without
being Linux inside. What it cannot do is load Linux modules without
reimplementing the KABI.** Asterinas states it explicitly: it will never
support Linux kernel modules. That decision is what makes the project viable.

## Layer map and which reference to read

| Layer / question | Reference |
|---|---|
| Primary sources (URLs) and how to refresh the snapshot | `references/00-sources.md` |
| Linux 7.x: subsystems, source tree, build, Rust-for-Linux, Nova | `references/01-linux-7x.md` |
| Arch: PKGBUILD, config, mkinitcpio 42, UKI, Secure Boot, firmware, archiso/X | `references/02-arch-kernel.md` |
| Rust kernels: Asterinas/OSTD/OSDK, Redox, vibeOS, comparison and reuse | `references/03-rust-kernels.md` |
| Linux ABI: syscalls, glibc, /proc, netlink, cgroups, precedents, levels | `references/04-linux-abi.md` |
| Real x86_64: UEFI, ACPI, SMP, PCIe, NVMe, xHCI, boot and debugging | `references/05-boot-x86_64.md` |
| GPU: DRM/KMS, Mesa, virtio-gpu, NVIDIA GSP/open modules, Nova, VFIO | `references/06-gpu-nvidia.md` |
| Mounting Arch: ext4/btrfs, X subvolumes, overlay, virtio-fs, pacman rootfs | `references/07-filesystems-arch-root.md` |
| Testing, CI, LTP/syzkaller, security, licenses, performance | `references/08-testing-security.md` |
| Concrete X Linux plan (kernel): phases, milestones, effort, risks | `references/09-kernel-roadmap.md` |

## Ten facts that frame every decision

1. **Linux has no stable internal ABI**; it only promises not to break
   userspace. Modules are rebuilt per version (except NVIDIA, which maintains
   its own shim for 4.15+). A new kernel that wants `nvidia.ko` must imitate
   Linux.
2. **The userspace surface is finite and observable.** The x86_64 tree has 422
   numbered syscall entries (up to 465 in 7.3), but glibc+bash use ~40-60 and
   pacman maybe 80-100. Measure with `strace`, do not guess.
3. **Asterinas is the best existing blueprint**: 4 years, 240+ syscalls, DRM in
   0.19, VMX hypervisor in OSTD, NixOS distro, self-hosting. Starting from
   scratch is only justified by learning or by a goal Asterinas does not cover.
4. **Asterinas does not load Linux modules**: by design. That keeps the TCB
   small and rules out native NVIDIA, just as it rules out any `.ko`.
5. **Nova is the NVIDIA path in Rust, but inside Linux**: `drivers/gpu/
   nova-core/` + `drivers/gpu/drm/nova/`, GSP-only, Turing+, WIP ("may not be
   functional"), disabled in Arch (`# CONFIG_DRM_NOVA is not set`).
6. **`nvidia-open` 620.85.02 is a Linux module**: MIT, Turing+, signed GSP
   firmware, kernel 4.15+, NVIDIA userspace of the same version. Without the
   Linux KABI there is no proprietary driver and no CUDA/Vulkan.
7. **On a real NVIDIA card you can still get pixels without a driver**: keep
   the UEFI GOP framebuffer after `ExitBootServices`. It is firmware mode: no
   acceleration, no modesetting, no CUDA.
8. **Arch is systemd-centric**: the day the kernel runs bash and pacman is a
   great day, but systemd requires cgroups v2, namespaces, netlink (uevents and
   rtnetlink), the mount API, signalfd/timerfd/inotify, seccomp, keyrings and
   /sys.
9. **Modern hardware is wall-clock bound, not token bound**: NVMe, xHCI (PS/2
   is nearly extinct), PCIe/MSI-X, ACPI AML, IOMMU, Wi-Fi with firmware. Every
   odd board requires a physical machine and reboot cycles; agents do not
   compress that.
10. **Licenses**: Linux is GPL-2.0-only (you cannot copy code into a new kernel
    without GPL); Asterinas is MPL-2.0 (allows proprietary modules and reuse per
    file with attribution); Redox and vibeOS are MIT; nvidia-open is MIT; fonts
    are OFL. Reusing vibeOS (gfx/wm/term) is legal and cheap.

## How to use this pack

- **To study Linux**: start with `01`, follow the official docs map, then use
  `02` to see how it materializes in a real package.
- **To design kernel (X's Rust kernel)**: read `04` (which ABI), `05` (which
  hardware), `07` (how to mount Arch) and `09` (the plan). `03` decides whether
  to start from Asterinas.
- **To decide GPU/NVIDIA**: read `06`, and promise nothing beyond GOP, llvmpipe,
  virtio-gpu or passthrough until there is a KABI.
- **To package/boot**: `02` + `08`. The kernel is only one piece of the
  contract: mkinitcpio preset, UKI, boot entry, X generations.

## Engineering rules (consensus of serious projects)

1. **ABI first, implementation later.** Write the syscall table and ABI structs
   as a versioned contract; everything else is internal and free.
2. **Confine `unsafe`.** Asterinas' framekernel model or OSTD: 95% safe Rust,
   MMIO/DMA/page tables in a small, auditable TCB.
3. **No busy-waiting.** Timers, IRQs, `wfi`/`hlt`; tickless scheduler when
   possible. vibeOS proves it in 739 KiB.
4. **QEMU first, hardware later.** Virtio + 9p/virtio-fs let you mount a real
   Arch rootfs without writing btrfs yet.
5. **Do not write btrfs in v1.** Reading subvolumes is fine; COW writes with
   checksums and transactions are where data is lost. Use overlay/tmpfs or a
   scratch ext4.
6. **No Linux modules.** If you ever want them, that is another project
   (LinuxKPI).
7. **Every milestone has an executable test**: serial boot, shell, pacman,
   compositor. If it is not tested in CI, it is not done.

## Quick-start commands

```bash
# Real kernel/package state on Arch
pacman -Q linux linux-lts mkinitcpio linux-firmware 2>/dev/null
pacman -Si linux | sed -n '/^Version\|^Depends\|^Opt Depends/p'
ls /usr/lib/modules/$(uname -r)/{vmlinuz,pkgbase}
lsinitcpio --analyze /boot/initramfs-linux.img | head -40

# Regenerate images (UKI or initramfs depending on the preset)
sudo mkinitcpio -P
sudo bootctl list

# Official Arch kernel from source
pkgctl repo clone --protocol=https linux   # or: asp checkout linux
cd linux && makepkg -s --skippgpcheck

# Asterinas: kernel in QEMU
git clone https://github.com/asterinas/asterinas
cd asterinas && make kernel && make run_kernel   # or: nix develop

# vibeOS: arm64 demo
git clone https://github.com/DimitriFourny/vibeOS
cd vibeOS && cargo xtask run --release

# Nova: is it in the kernel and enabled?
zgrep -E 'CONFIG_(DRM_NOVA|NOVA_CORE)' /proc/config.gz 2>/dev/null || \
  grep -E 'CONFIG_(DRM_NOVA|NOVA_CORE)' /boot/config-$(uname -r)
```

## Antipatterns

- Confusing "Arch compatible" with "Linux module compatible".
- Promising native NVIDIA before having a KABI or passthrough.
- Starting with btrfs, Wayland or systemd instead of `execve` + shell.
- Copying GPL Linux code into an MIT/MPL kernel without complying with the
  license.
- Measuring progress in lines of code instead of executable milestones.
- Designing for real hardware without a reproducible QEMU/OVMF test bench.

## Relationship to other skills

- `xlnux`, `xlnux-arm`: X Linux contracts, ISO, generations, ARM.
- `archiso`, `arch-packaging`, `distro-boot`, `distro-installers`,
  `distro-release`: build, packages, boot, installer, release.
- `rust`, `systems`, `security`, `testing`, `performance`: language, Linux,
  hardening, tests and performance.
- `architecture`: ADRs and style decision (framekernel vs monolith).

## Maintenance

Update the snapshot and references when any of these change: stable/LTS kernel,
Arch `linux` package, mkinitcpio, Asterinas, Nova (if it leaves WIP), the NVIDIA
driver, or the supported Rust version. Record the date in the frontmatter
(`metadata.updated`) and in the header of every reference you touch.

## Port

- **Port id** — `skill://senior/linux-rust-kernel` (version in `metadata.port-version`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes**
  1. Installed agent: `skill({ name: "linux-rust-kernel" })` in OpenCode; Claude Code reads `<skills-dir>/linux-rust-kernel/SKILL.md`.
  2. Orchestrator: read `SKILL.md`, then load only the references the task needs.
  3. Not installed: consumers MUST degrade gracefully using their own guidance and report the degraded mode. Never block on the pack.
- **Consumer contract** — `metadata.consumers` lists the agents that may load it; consumers reference it as `load skill senior-linux-rust-kernel (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.
