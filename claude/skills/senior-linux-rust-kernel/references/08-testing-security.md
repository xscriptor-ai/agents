# Testing, CI, security, licenses and performance

Snapshot: **2026-12-06**. Practices distilled from vibeOS (hermetic tests),
Asterinas (per-PR CI, xfstests, self-hosting), Linux (LTP, syzkaller, KUnit)
and Arch (mkinitcpio/archiso).

## Test pyramid for a new kernel

| Level | What | Where | Tool |
|---|---|---|---|
| 1 | pure logic (FS, gfx, parser, allocator) | host | `cargo test` |
| 2 | kernel self-tests | QEMU serial | `cargo xtask test` |
| 3 | boot + userland | QEMU/OVMF | script + expect/timeout |
| 4 | ABI/conformance | guest | LTP subset, `strace` diff |
| 5 | stress/fuzz | guest | syzkaller, own fuzzing |
| 6 | real hardware | machines | manual checklist + optional CI |
| 7 | performance | guest/host | fio, iperf, lmbench, boot time |

vibeOS demonstrates the pattern: ~1000 host tests, 150 self-tests, an in-guest
suite, and e2e with injected input and pixel comparison, all hermetic (no
Internet; loopback servers). Copy that discipline.

## Reproducible QEMU/OVMF

```bash
# x86_64 UEFI guest
qemu-system-x86_64 -machine q35 -m 4G -smp 4 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/edk2/x64/OVMF_CODE.fd \
  -drive if=pflash,format=raw,file=/tmp/OVMF_VARS.fd \
  -drive file=disk.img,if=none,id=d0 -device nvme,drive=d0,serial=deadbeef \
  -device qemu-xhci -device usb-kbd -device usb-tablet \
  -device virtio-gpu-pci -device virtio-net-pci,netdev=n0 \
  -netdev user,id=n0,hostfwd=tcp::2222-:22 \
  -serial mon:stdio -no-reboot

# Share an Arch rootfs (see 07)
qemu-system-x86_64 ... -virtfs local,path=/srv/archroot,mount_tag=root,security_model=none

# Snapshot for destructive tests
qemu-img create -f qcow2 base.qcow2 8G
qemu-system-x86_64 ... -drive file=base.qcow2,if=virtio
```

Automation:

- `expect`/`pexpect` or a custom serial protocol; the guest prints `OK <test>`.
- QEMU `-no-reboot -device isa-debug-exit` to exit with a code.
- `bootctl`/`efibootmgr` in the guest; `lsinitcpio --analyze` on the host.
- Matrix: TCG vs KVM, 1/4/8 vCPU, 512M/4G/16G, debug/release, BIOS/UEFI,
  virtio-mmio/pci, x86_64 (and aarch64 if applicable).
- Every PR runs the matrix; real-hardware tests are nightly.

## ABI conformance

- **LTP** (Linux Test Project): run a subset (`syscalls/`, `fs/`, `mm/`,
  `sched/`) in the guest. You do not need 100%; it catches regressions.
- **strace** on real Arch vs the new kernel: same sequence, different result →
  ABI bug.
- **glibc tests**: build/run a subset; validates TLS, futex, signals, vDSO.
- **systemd**: `systemd-analyze verify`, `systemctl --version`, `journalctl`,
  `loginctl`; start with a multi-user target without exotic services.
- **pacman**: `pacman -Sy && pacman -S tree && tree` as a smoke test.
- **xfstests**: only once there is a custom FS; Asterinas uses it.
- **syzkaller**: syscall fuzzing; requires basic stability and a harness.
- **KUnit**: if kernel test infrastructure is ported.

## Kernel security

- **TCB**: `unsafe` only in MMIO/DMA/page tables/context switch; safe APIs
  around it. OSTD model.
- **Memory**: W^X, NX, guard pages, KASLR, SMEP/SMAP, stack protector, audited
  `unsafe`, page zeroing, slab canaries.
- **Userspace**: `seccomp`, capabilities, namespaces, `no_new_privs`, Landlock
  (if implemented), limits (`rlimit`).
- **DMA/IOMMU**: without an IOMMU, a driver bug is global corruption; enable
  VT-d when possible.
- **Boot**: Secure Boot + signed UKI; measure PCRs; TPM2; verify firmware.
- **Secrets**: keyring, `memfd_secret`, do not dump memory to disk; LUKS
  encryption.
- **CPU mitigations**: evaluate cost; in a new kernel, at least KASLR,
  SMEP/SMAP, NX, retpoline/IBRS if there is eBPF/JIT.
- **Supply chain**: pinned toolchain, `cargo vet`/`cargo deny` outside the
  kernel (if crates are used), SBOM, signed releases.

## Licenses (critical if reusing code)

| Source | License | What it allows | Careful |
|---|---|---|---|
| Linux | GPL-2.0-only | use, modify, distribute under GPL | **do not** copy into MIT/MPL without GPL |
| Asterinas | MPL-2.0 | per-file reuse, proprietary linking | publish modifications of MPL files |
| Redox | MIT | almost anything | attribution |
| vibeOS | MIT | almost anything | attribution |
| NVIDIA open | MIT (exceptions in COPYING) | use/modify | userspace stays proprietary |
| vibeOS fonts | OFL-1.1 | embed | keep the notice |
| FreeBSD LinuxKPI | BSD-2-Clause | reuse | attribution |

For X: if kernel is MIT/MPL, you **cannot** paste Linux code. You can study,
reimplement and use specifications (ABI, UEFI, PCIe, virtio). vibeOS and Redox
are legal sources of code; Asterinas is MPL (file by file).

## Performance

- Boot: target < 1 s to console/shell in QEMU; measure with serial timestamps.
- Scheduler: tickless/NOHZ, idle in `hlt`/`wfi`, no busy-wait; measure with
  `cyclictest` (latency) and `perf sched`.
- Memory: per-CPU allocator, zero-copy where possible, page cache; measure
  idle desktop RSS.
- I/O: virtio-blk/NVMe with queues, interrupts/MSI-X; `fio` (4k random,
  sequential), `ioping`.
- Network: virtio-net, NAPI-like batching; `iperf3` on loopback/host.
- Graphics: compositor with damage tracking (vibeOS), CPU blit; FPS with
  `glxgears`/a custom compositor.
- Always compare against Linux on the same QEMU; not against different
  hardware.

## Suggested minimum CI

```yaml
# pseudocode
jobs:
  host-tests:      cargo test --workspace
  build-release:   cargo build --release --target x86_64-unknown-none
  boot-smoke:      qemu + OVMF + timeout 60s; expect "init: ok"
  abi-l1:          bash -c 'echo ok' inside the guest
  abi-l2:          pacman -Sy tree (package cache)
  fmt-clippy:      cargo fmt --check && cargo clippy -D warnings
  docs:            cargo doc / mdbook
```

Merge criterion: host tests + boot smoke + fmt/clippy + one ABI test at the
current level. No "works on my machine".

## Success metrics (to avoid fooling yourself)

- Executable milestones, not lines: boot, shell, bash, pacman, systemd,
  compositor, GPU.
- Boot time, idle RAM, scheduler latency, I/O throughput.
- Coverage of the syscalls used by target programs (measured with strace), not
  "number of syscalls implemented".
- LTP/syzkaller failures per release.
- Reproducibility: same result on TCG and KVM, 1 and 4 CPUs.
