# kernel plan: X Linux's Rust kernel (Linux-ABI compatible)

Date: **2026-12-06**. Goal: a Rust kernel for x86_64 that runs Arch/X userland
(bash, pacman, later systemd) in QEMU and then on real hardware, without loading
Linux modules. NVIDIA is explicitly out of v1.

## Scope definition

**Yes:**
- Linux userspace ABI (syscalls, /proc, /sys, /dev, ELF, signals, futex).
- Real Arch rootfs (ext4/btrfs RO + overlay, or virtio-fs in QEMU).
- x86_64 UEFI, minimal ACPI, SMP, PCIe, NVMe, xHCI, one NIC.
- Software compositor (GOP/KMS dumb buffers) reusing MIT ideas/code.

**No (v1):**
- Loading Linux modules (KABI) or `nvidia.ko`; NVIDIA = passthrough or GOP.
- Writing btrfs; full systemd; accelerated Wayland; Wi-Fi; audio.
- Replacing Linux in production X Linux; this is an experimental line.

## Architecture decision

| Decision | Recommended option | Alternative |
|---|---|---|
| Base | **Asterinas/OSTD as blueprint or fork** | write your own monolith |
| Model | framekernel: `unsafe` in a small TCB | classic monolith |
| Boot | own UEFI PE (`uefi-rs`) + Limine/PVH in QEMU | Limine only |
| ABI | versioned syscall table, `repr(C)` | "figure it out as we go" |
| FS MVP | virtio-fs/9p (host rootfs) → ext4 RO + overlay | btrfs RO |
| GPU MVP | virtio-gpu 2D + dumb buffers | GOP only |
| Init | own init + shell | systemd directly |
| Language | stable Rust, `no_std`, `alloc` | nightly |
| License | MIT or MPL-2.0 (depending on reuse) | GPL-2.0 |

Rule: **do not rewrite what can be legally reused**. vibeOS (MIT) provides
gfx/ui/wm/term/fs; Asterinas (MPL) provides architecture, OSTD, syscalls, DRM;
Redox (MIT) provides userspace-driver ideas; Rust-for-Linux provides driver
abstractions and Nova.

## Proposed repo

```
kernel/
  Cargo.toml            # workspace
  kernel/               # no_std bin (target x86_64-unknown-none)
    src/arch/x86_64/    # boot, gdt, idt, apic, smp, mmu, syscall
    src/mm/             # frame allocator, slab, vm, page cache
    src/sched/          # task, scheduler, futex
    src/syscall/        # table + implementation by area
    src/fs/             # vfs, tmpfs, ext4-ro, overlay, devfs
    src/net/            # loopback, virtio-net, sockets, minimal tcp/ip
    src/drivers/        # pci, virtio, nvme, xhci, gop, drm
    src/acpi/           # rsdp, madt, mcfg, fadt, minimal aml
  libs/                 # gfx, ui, wm, term, elf, abi (host-testable)
  user/                 # init, sh, compositor, tools
  xtask/                # build, image, qemu, test, screenshot
  docs/                 # ADRs, ABI, milestones
  tests/                # host tests + QEMU scripts
```

Targets: kernel `x86_64-unknown-none`; userland `x86_64-unknown-none` (or
static `x86_64-unknown-linux-musl` for the first tests); host tools with `std`.

## Phases and milestones (agent-assisted effort, wall-clock)

### F0 — Verifiable boot (1-2 weeks)

- UEFI PE, COM1 serial, GOP framebuffer, GDT/IDT, page tables, allocator, ACPI
  RSDP/MADT/MCFG, LAPIC timer, 1 CPU.
- **Acceptance**: `qemu-system-x86_64 -M q35 -bios OVMF` prints
  `kernel: boot ok cpus=1 ram=...` and draws a square.
- Risk: PE/relocs, UEFI map, framebuffer. Low.

### F1 — Kernel core + initramfs + static busybox (3-6 weeks)

- Task/thread, context switch, base syscalls (~40), ELF64 loader, cpio
  initramfs, tmpfs, basic devfs, `execve` + `exit` + `wait4`.
- **Acceptance**: interactive busybox ash; `ls`, `cat`, `echo`, `mount -t proc`.
- Risk: `clone`/TLS, signals, page faults. Medium.

### F2 — glibc + bash + coreutils (3-6 weeks)

- vDSO (or correct fallback), `arch_prctl`, robust futex, `statx`,
  `getdents64`, termios/job control, `/proc/self`, `/dev/pts`, `poll/epoll`.
- **Acceptance**: dynamic Arch bash + coreutils run a script; `htop`/`less` if
  possible; basic `strace` optional.
- Risk: fine signal/futex semantics, struct ABI. Medium-high.

### F3 — Arch rootfs + pacman (4-8 weeks)

- virtio-fs/9p (host) or ext4 RO + overlay; `/etc`, `/var`, keyring; virtio-net
  + DHCP/DNS; sockets; xattrs; flock; zstd/xz/gzip (userspace).
- **Acceptance**: `pacman -Sy`, `pacman -S tree`, `tree` runs; `pacman -Qkk`.
- **This is the "mount Arch by brute force" milestone.** Risk: network/TLS,
  gpg, FS semantics. High.

### F4 — Software desktop (6-12 weeks)

- virtio-gpu 2D + DRM dumb buffers/KMS; virtio/evdev input; compositor (reuse
  vibeOS wm/gfx or wlroots with pixman); terminal; a minimal Wayland client or
  a custom protocol.
- **Acceptance**: terminal + editor + monitor in a window, keyboard/mouse,
  screenshot.
- Risk: DRM uAPI, synchronization, input. High.

### F5 — Real hardware (3-6 months)

- NVMe, xHCI, PCIe/MSI-X, minimal ACPI AML, one NIC, GOP, reset/poweroff.
- **Acceptance**: boots on 2 machines (Intel/AMD), NVMe disk, USB keyboard,
  network; persistent ext4 Arch rootfs.
- Risk: firmware/AML/quirks; wall-clock bound, not token bound. High.

### F6 — systemd + desktop (6-18 months)

- cgroups v2, namespaces, netlink/uevents, mount API, signalfd/timerfd,
  seccomp, keyrings, mature `/sys`; logind; Wayland/Xorg with llvmpipe.
- **Acceptance**: `systemctl isolate multi-user.target`, login, software
  graphical session.
- Risk: enormous surface; this is the real "years" if parity is wanted.

### F7 — NVIDIA (research, not v1)

- **Short term**: X Linux in a VM with VFIO passthrough (hypervisor host; Linux
  driver).
- **Medium term**: GOP framebuffer on NVIDIA hardware (no acceleration).
- **Long term**: port `nvidia-open` via LinuxKPI (years) or contribute to Nova
  (Linux) and wait for stable DRM.
- **Acceptance**: `nvidia-smi` inside the VM with the GPU assigned; no
  `nvidia.ko` in kernel.

## Aggregate effort (honest estimate)

| Milestone | Agent-assisted, focused | Comment |
|---|---|---|
| F0 | 1-2 weeks | tokens, not hardware |
| F1 | 3-6 weeks | solid base |
| F2 | 3-6 weeks | fine ABI |
| F3 | 4-8 weeks | **Arch+pacman demo** |
| F4 | 6-12 weeks | software desktop |
| F5 | 3-6 months | real hardware |
| F6 | 6-18 months | systemd/desktop |
| F7 | months to years | NVIDIA/passthrough |

What **does not** compress with tokens: firmware, boards, power-cut tests,
security, conformance. What does: code, tests, refactors, docs, porting libs.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Incomplete AML/ACPI | hardware "does not appear" | ACPICA or minimal interpreter + quirk table |
| btrfs write | corruption | RO + overlay; ext4 for scratch |
| systemd | months-long stall | own init; systemd as an L3 goal |
| NVIDIA | fatal distraction | passthrough/GOP; do not promise native |
| GPL contamination | legal | reimplement; reuse MIT/MPL with attribution |
| Hardware zoo | time | 2-3 machine matrix; QEMU first |
| Security | CVE/root | confined unsafe, W^X, KASLR, IOMMU, fuzzing |
| Scope creep | never finishing | executable milestones and explicit "no"s |

## Integration with X Linux

1. **Package**: `kernel` (or `kernel`) in `[x]`, signed, with headers and preset.
2. **ISO**: archiso profile derivative (`x/`) shipping the package and a boot
   entry "X (kernel)" next to Linux; `x-rescue` untouched.
3. **Boot**: UKI or kernel+initramfs; GRUB and systemd-boot; per-generation
   entries.
4. **Generations**: `x gen new` archives kernels; kernel must declare its `pkgbase`
   and coexist with `linux`. `x gen rollback` must be able to return to Linux.
5. **Rootfs**: same `@`/`@home`; ideally the same Arch rootfs for both kernels
   (a real compatibility test).
6. **Tests**: extend `x/tests/e2e-autoinstall.py` with an `kernel` mode: install,
   boot kernel, run `pacman -Sy tree`, return to Linux.
7. **Repo**: separate `equislinux/kernel`; CI with QEMU/OVMF; signed releases;
   bilingual es/en docs.

## First sprint (what I would do)

1. ADR-0001: scope (Linux ABI, no modules, NVIDIA out).
2. `kernel/` skeleton with `cargo xtask run` and UEFI/OVMF.
3. Complete F0 with a CI test that fails unless it prints `boot ok`.
4. F1 prototype: static busybox in the initramfs.
5. Measure bash/pacman syscalls with `strace` and prioritize the table.
6. Evaluate an Asterinas fork in parallel: if F1-F3 look too much like
   "reimplementing Asterinas", change strategy.

## Signals that the plan must change

- F1/F2 get stuck on memory/futex semantics for more than 2 months.
- F3 requires rewriting network/TLS/gpg instead of reusing userland.
- F5 reveals that 80% of the time is AML/firmware quirks.
- The real goal was "NVIDIA on X": then the right project is
  hypervisor/passthrough, not kernel.
- You start needing to load `.ko` files: that is no longer kernel, it is Linux.
