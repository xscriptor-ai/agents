# GPU: DRM/KMS, Mesa, virtio-gpu and NVIDIA (GSP, Nova, passthrough)

Snapshot: **2026-12-06**. Sources: docs.kernel.org/gpu,
rust-for-linux.com/nova-gpu-driver, NVIDIA open-gpu-kernel-modules README
(620.85.02), Nova TODO, Mesa docs.

## The graphics stack in layers

```
app (game, compositor, browser)
  └─ Vulkan / OpenGL / EGL / VA-API
       └─ Mesa (radv/anv/nvk/llvmpipe/virgl/venus)
            └─ libdrm (typed ioctls)
                 └─ kernel DRM/KMS driver
                      └─ GPU (PCIe, firmware, VRAM, engines)
```

A new kernel that wants "graphics" must choose which layer it enters:

| Level | What is needed | Result |
|---|---|---|
| GOP framebuffer | keep the UEFI FB | pixels, no acceleration, no modeset |
| Minimal DRM/KMS | `/dev/dri/card0`, dumb buffers, KMS, page flip | software compositor (Xorg modesetting, wlroots with pixman) |
| DRM render + GEM | GPU memory, fences, syncobj, dma-buf | GL/Vulkan via Mesa (real driver) |
| Real GPU | vendor driver + firmware | acceleration, CUDA/VA-API |

## DRM/KMS: the contract Wayland/X consume

- Nodes: `/dev/dri/card0` (modeset) and `renderD128` (render).
- Objects: CRTC, encoder, connector, plane, framebuffer; atomic properties
  (`ATOMIC`), `drmModeAtomicCommit`.
- Memory: GEM (handle → `mmap`), dumb buffers
  (`DRM_IOCTL_MODE_CREATE_DUMB`), dma-buf (share with other devices),
  syncobj/fences (synchronization), tiling/modifiers.
- KMS: `GETRESOURCES`, `GETCONNECTOR`, `GETENCODER`, `GETCRTC`, `SETCRTC`,
  `PAGE_FLIP`, `ADDFB2`, `ATOMIC`.
- **libinput/evdev**: input is separate (not DRM).
- **logind**: systemd-logind manages sessions and DRM `master`; without logind,
  the compositor needs its own permissions.
- Wayland: the compositor (Hyprland/wlroots, GNOME, KDE) uses DRM + GBM + EGL;
  with llvmpipe it can render in software and present via KMS/dumb buffers or
  shared memory if the backend allows it.

## virtio-gpu (QEMU): the shortcut

- Virtio device with 2D commands (`TRANSFER_TO_HOST_2D`, `RESOURCE_FLUSH`) and
  optional 3D (virgl/venus).
- Linux: `virtio_gpu` DRM; Mesa: `virgl` (GL) and `venus` (Vulkan) speak the
  protocol with the host.
- In a new kernel: implement virtio-gpu 2D + DRM dumb buffers to get a working
  desktop in QEMU without touching hardware. It is the graphics equivalent of
  virtio-blk.
- Real GPU: no. Never NVIDIA.

## NVIDIA: what exists and why it is not portable

### Components

| Piece | What it is | Dependency |
|---|---|---|
| **Userspace driver** | `libGLX_nvidia`, `libnvidia-*`, CUDA, Vulkan ICD | `nvidia.ko` ioctls |
| **`nvidia.ko`** | proprietary kernel module | Linux KABI, DRM, dma-buf, PCI, ACPI |
| **`nvidia-open`** | open modules **620.85.02** (MIT, "except where noted") | Linux KABI >= 4.15, x86_64/aarch64 |
| **GSP firmware** | GPU System Processor: signed firmware running on a RISC-V inside the GPU | mandatory on Turing+; `linux-firmware-nvidia` |
| **Nova** | Rust driver in Linux: `nova-core` + `drm/nova` | Linux, GSP, WIP |

- `nvidia-open` is **not** a generic driver: it is NVIDIA's Linux module,
  compiled against a kernel version; it requires userspace of the **same
  version** (620.85.02) and GSP firmware.
- Turing (RTX 20) and newer depend on GSP for almost everything;
  Maxwell/Pascal use the legacy path (and are not in open).
- GSP firmware lives in `linux-firmware-nvidia` (20261124) and is loaded as
  `nvidia/ga10x/gsp_*.bin`, `nvidia/tu10x/...`, etc.
- Without the Linux KABI there is no `nvidia.ko`; NVIDIA userspace cannot talk
  to another kernel.

### Nova (the Rust path, but inside Linux)

- Goal: successor to Nouveau for GSP GPUs (Turing+), written in Rust.
- Split: `drivers/gpu/nova-core/` (PCI, VBIOS, FSP, GSP boot, queues, MCTP) and
  `drivers/gpu/drm/nova/` (DRM uAPI). This allows building a VFIO/vGPU driver
  on top.
- Real state (7.3): present in mainline, Kconfig says *"work in progress and
  may not be functional"*; **Arch leaves it disabled**
  (`# CONFIG_DRM_NOVA is not set`). The official TODO lists pending work:
  MMU/PT, VRAM allocator (drm_buddy), instmem, GSP message queue/bootstrap,
  client/device APIs, FIFO, GR, CE, VFN IRQ, devinit, vGPU manager, CI.
- Implication: Nova is the hope for NVIDIA in Rust **in Linux**, not for a new
  kernel. Its `nova-core` is a reference for talking to GSP, but the firmware
  and protocol are undocumented for third parties.

### The four routes for NVIDIA on a new OS

| Route | What it involves | Realism |
|---|---|---|
| **GOP framebuffer** | use the UEFI FB; no driver | works today, no acceleration |
| **VFIO passthrough** | X Linux in a VM with the GPU assigned; the host is only a hypervisor | high (IOMMU/VT-d; hybrid laptops are hard) |
| **LinuxKPI** | reimplement the KABI `nvidia.ko` uses so it can load | years; FreeBSD does it for drm-kmod, not for proprietary NVIDIA |
| **Own GSP driver** | implement the GSP protocol + engines | unfeasible without NVIDIA; all of Nova is the minimum |

Recommended route for X: **passthrough** if real NVIDIA is required, **GOP** for
demos, and **Nova/LinuxKPI** only as long-term research.

## Mesa and software rendering

- `llvmpipe` (GL) and `lavapipe` (Vulkan): CPU rendering; enough for a desktop,
  terminal, light browser; slow for games.
- `virgl`/`venus`: virtio-gpu 3D; good performance in a VM; not a real GPU.
- `zink`: GL over Vulkan; useful when Vulkan exists but GL does not.
- `nvk`: open Vulkan for NVIDIA, **inside Mesa + Nouveau/Nova** (Linux).
- `radv`/`anv`: AMD/Intel Vulkan, also Linux.
- For a new kernel with a Linux ABI + enough DRM, Mesa llvmpipe works;
  acceleration requires a driver + firmware + DRM render.

## Capability matrix by phase

| Phase | Display | Acceleration | CUDA/VRAM | NVIDIA |
|---|---|---|---|---|
| QEMU virtio-gpu 2D | yes | no (blit only) | no | n/a |
| QEMU + virtio-gpu virgl/venus | yes | virtual GL/Vulkan | no | n/a |
| Real HW + GOP | yes (firmware mode) | no | no | yes, basic |
| Real HW + KMS/dumb | yes, modeset | no (software) | no | yes, basic |
| Real HW + Mesa driver (AMD/Intel) | yes | yes | no CUDA | AMD/Intel |
| Real HW + NVIDIA open/nova | yes | goal | goal | yes |
| X Linux in a VM + VFIO | yes | yes | yes (Linux driver) | yes, real |

## Technical recommendations

1. **Do not design the kernel around NVIDIA.** Design DRM/KMS + dumb buffers +
   dma-buf; NVIDIA is a driver that arrives (or not) later.
2. **virtio-gpu first**: it gives a desktop in QEMU and validates the DRM
   model.
3. **GOP as the universal fallback** on real hardware; it needs no driver.
4. **If NVIDIA is a product requirement**: hypervisor + passthrough, not a new
   kernel. Document IOMMU/VT-d, vBIOS, Optimus hybrids and laptops.
5. **If you want to contribute to the ecosystem**: Nova (Rust, Linux) is where
   GPU work in Rust has real impact today.
6. **Measure**: `glxinfo -B`, `vulkaninfo`, `drm_info`, GPU benchmarks; do not
   confuse "there is a framebuffer" with "there is a GPU".
