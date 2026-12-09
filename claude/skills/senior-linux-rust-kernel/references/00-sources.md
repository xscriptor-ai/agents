# Primary sources and refresh method

Snapshot: **2026-12-06**. This pack was built by reading these sources; if it
goes stale, start here before editing the references.

## Linux

| What | URL |
|---|---|
| Stable/mainline/LTS versions | https://www.kernel.org/releases.json |
| Official documentation | https://docs.kernel.org/ |
| Rust in the kernel | https://docs.kernel.org/rust/ · https://rust-for-linux.com/ |
| Rust quick start (toolchain, LLVM=1) | https://docs.kernel.org/rust/quick-start.html |
| x86_64 syscall table | https://github.com/torvalds/linux/blob/v7.3/arch/x86/entry/syscalls/syscall_64.tbl |
| syscall man-pages | https://man7.org/linux/man-pages/man2/syscalls.2.html |
| Nova (Rust, NVIDIA) | https://rust-for-linux.com/nova-gpu-driver · https://docs.kernel.org/gpu/nova/core/todo.html |
| Driver API / DRM | https://docs.kernel.org/driver-api/ · https://docs.kernel.org/gpu/ |
| Testing | https://docs.kernel.org/dev-tools/testing-overview.html |
| LTP | https://github.com/linux-test-project/ltp |
| syzkaller | https://github.com/google/syzkaller |

## Arch Linux

| What | URL |
|---|---|
| `linux` package (JSON API) | https://archlinux.org/packages/core/x86_64/linux/json/ |
| Search packages/versions | https://archlinux.org/packages/ |
| Official PKGBUILD | https://gitlab.archlinux.org/archlinux/packaging/packages/linux |
| Kernel config | `config.x86_64` in the same repo |
| Kernel (wiki) | https://wiki.archlinux.org/title/Kernel |
| mkinitcpio | https://wiki.archlinux.org/title/Mkinitcpio · https://man.archlinux.org/man/mkinitcpio.8 |
| UKI | https://wiki.archlinux.org/title/Unified_kernel_image |
| Secure Boot / sbctl | https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot |
| Firmware | https://archlinux.org/packages/?name=linux-firmware · `linux-firmware-nvidia` |
| archiso | https://wiki.archlinux.org/title/Archiso · skill `archiso` |
| X Linux | skill `xlnux`; `/home/x/Documents/repos/equislinux/` |

## Rust kernels

| Project | URL |
|---|---|
| Asterinas (book) | https://asterinas.github.io/book/ |
| Asterinas (repo) | https://github.com/asterinas/asterinas |
| Asterinas 0.19.0 | https://asterinas.github.io/2026/10/13/announcing-asterinas-0.19.0.html |
| Asterinas Linux compatibility | https://asterinas.github.io/book/kernel/linux-compatibility/index.html |
| Framekernel | https://asterinas.github.io/book/kernel/the-framekernel-architecture.html |
| OSTD / OSDK | https://asterinas.github.io/book/ostd/ · https://asterinas.github.io/book/osdk/guide/ |
| Redox OS | https://redox-os.org/ · https://doc.redox-os.org/book/ |
| vibeOS | https://github.com/DimitriFourny/vibeOS |
| Rust-for-Linux | https://rust-for-linux.com/ |
| Out-of-tree Rust module template | https://github.com/Rust-for-Linux/rust-out-of-tree-module |

## GPU / NVIDIA

| What | URL |
|---|---|
| NVIDIA open kernel modules | https://github.com/NVIDIA/open-gpu-kernel-modules (620.85.02; MIT `COPYING` with exceptions) |
| NVIDIA Linux driver | https://www.nvidia.com/en-us/drivers/ |
| Nova (status) | https://rust-for-linux.com/nova-gpu-driver |
| Mesa | https://docs.mesa3d.org/ |
| DRM uAPI | https://docs.kernel.org/gpu/drm-uapi.html |
| libdrm | https://gitlab.freedesktop.org/mesa/drm |
| virtio-gpu | https://docs.oasis-open.org/virtio/virtio/v1.2/ (GPU device) |

## ABI and precedents

| Project | URL |
|---|---|
| gVisor (architecture) | https://gvisor.dev/docs/architecture_guide/ |
| FreeBSD Linuxulator | https://wiki.freebsd.org/Linuxulator |
| FreeBSD LinuxKPI | https://wiki.freebsd.org/LinuxKPI |
| WSL (overview) | https://learn.microsoft.com/en-us/windows/wsl/about |
| Asterinas syscalls (live table) | https://asterinas.github.io/book/kernel/linux-compatibility/index.html |

## Firmware/hardware

| What | URL |
|---|---|
| UEFI specs | https://uefi.org/specifications |
| ACPI specs | https://uefi.org/specifications (ACPI) |
| PCI-SIG specs | https://pcisig.com/specifications |
| QEMU | https://www.qemu.org/docs/master/ |
| OVMF/edk2 | https://github.com/tianocore/edk2 |
| OSDev wiki | https://wiki.osdev.org/ |

## How to refresh the snapshot

1. `curl -s https://www.kernel.org/releases.json` → update stable/LTS in
   `SKILL.md` and `01`.
2. `curl -s https://archlinux.org/packages/core/x86_64/linux/json/` → version,
   deps, optdeps; check `mkinitcpio`, `linux-firmware`, `linux-firmware-nvidia`.
3. Pull `PKGBUILD` and `config.x86_64` from the Arch repo; review `CONFIG_RUST`,
   `CONFIG_DRM_NOVA`, `CONFIG_HZ`, module compression, BTF.
4. Review the Asterinas book/announcements (version, syscalls, DRM, Linux
   modules: still "no").
5. Review the NVIDIA open modules README (version, GSP requirements, supported
   kernels) and Nova's state in `drivers/gpu/{nova-core,drm/nova}`.
6. Update `metadata.updated` and the date of every reference you touch.
7. If something changes substantially (e.g. Nova leaves WIP or Asterinas
   supports modules), revisit the conclusions in `06` and `09`, not just the
   numbers.
