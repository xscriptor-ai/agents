# Linux ABI: what it takes to run Arch

Snapshot: **2026-12-06**. Base: Linux 7.3 (`arch/x86/entry/syscalls/
syscall_64.tbl`: **422 numbered entries**, up to 465), man-pages, Asterinas
(240+ syscalls), gVisor, FreeBSD Linuxulator, WSL1.

## ABI vs KABI

| | Userspace ABI | Module KABI |
|---|---|---|
| Consumer | ELF binaries (glibc, bash, pacman, systemd) | `.ko` modules (nvidia, amdgpu, i915, dkms) |
| Stability | Linus guarantees it ("we don't break userspace") | **not stable**; changes per version |
| What it covers | syscalls, struct layouts, ioctl, /proc, /sys, netlink, ELF, vDSO | internal structs, symbols, DRM/KMS APIs, workqueues, mm |
| Reimplementable | yes (WSL1, gVisor, Asterinas) | only by "being Linux" (LinuxKPI) |

Conclusion: a Rust kernel can run Arch binaries **without** loading Linux
modules. In fact, if you do not load modules, the KABI disappears from the
problem. NVIDIA is exactly the case that breaks that convenience.

## Syscall table by area (x86_64)

You do not need all 422; you need the ones the programs use. These are the
areas and calls that matter:

| Area | Key syscalls |
|---|---|
| Processes | `clone`, `clone3`, `fork`, `vfork`, `execve`, `execveat`, `exit`, `exit_group`, `wait4`, `waitid`, `getpid`, `gettid`, `set_tid_address`, `setpgid`, `setsid`, `prctl` |
| Memory | `mmap`, `munmap`, `mprotect`, `mremap`, `brk`, `madvise`, `mlock*`, `msync`, `memfd_create`, `mseal`, `map_shadow_stack` |
| Files | `openat`, `openat2`, `close`, `read`, `write`, `pread64`, `pwrite64`, `readv`, `writev`, `lseek`, `statx`, `newfstatat`, `getdents64`, `readlinkat`, `renameat2`, `unlinkat`, `mkdirat`, `symlinkat`, `linkat`, `chmod/fchmodat2`, `chown*`, `utimensat`, `fallocate`, `truncate`, `ftruncate`, `fsync`, `fdatasync`, `flock`, `fcntl`, `ioctl` |
| Signals/time | `rt_sigaction`, `rt_sigprocmask`, `rt_sigreturn`, `rt_sigtimedwait`, `sigaltstack`, `futex`, `futex_waitv`, `futex_wake`, `clock_gettime`, `clock_nanosleep`, `nanosleep`, `timer_create/settime/delete`, `timerfd_create/settime`, `eventfd2`, `signalfd4` |
| IPC | `pipe2`, `socketpair`, `shmget/shmat/shmctl`, `semget/semop/semctl`, `msgget/msgsnd/msgrcv`, `pidfd_open`, `pidfd_send_signal` |
| Networking | `socket`, `bind`, `listen`, `accept4`, `connect`, `sendto`, `recvfrom`, `sendmsg`, `recvmsg`, `shutdown`, `getsockname`, `getpeername`, `setsockopt`, `getsockopt`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `poll`, `ppoll`, `select`, `pselect6` |
| Mount/FS | `mount`, `umount2`, `pivot_root`, `chroot`, `fsopen`, `fsconfig`, `fsmount`, `move_mount`, `open_tree`, `mount_setattr`, `statfs`, `statmount`, `listmount` |
| Security | `capget`, `capset`, `seccomp`, `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`, `prctl`, `arch_prctl`, `keyctl`, `add_key`, `request_key` |
| Info/other | `uname`, `sysinfo`, `getrlimit/setrlimit`, `getrusage`, `getuid/gid/euid/...`, `sched_getaffinity/setaffinity`, `getrandom`, `syslog`, `reboot`, `kexec_*` |

Real numbers: table at
<https://github.com/torvalds/linux/blob/v7.3/arch/x86/entry/syscalls/syscall_64.tbl>
and <https://man7.org/linux/man-pages/man2/syscalls.2.html>.

## Compatibility levels (a useful definition for X)

| Level | Goal | Syscalls/services | Difficulty |
|---|---|---|---|
| **L0** | static busybox | ~40: read/write/open/close/mmap/brk/clone/execve/exit/wait4 | low |
| **L1** | dynamic bash + coreutils (glibc) | + TLS, vDSO, signals, job control, /proc/self, statx | medium |
| **L2** | pacman + networking | + sockets, epoll, rename/unlink/chmod/flock/gpg, /etc, /var | medium |
| **L3** | systemd PID1 | + cgroups v2, namespaces, netlink, mount API, signalfd/timerfd, seccomp, keyrings, /sys | high |
| **L4** | Wayland/Hyprland | + DRM/KMS ioctls, GBM, dma-buf, shm, evdev, logind | high |
| **L5** | accelerated GPU | + DRM render, GEM, syncobj, Mesa drivers | very high |
| **L6** | Linux modules/NVIDIA | full KABI | out of scope |

For X, the meaningful milestone is **L2** (Arch rootfs + pacman), then L4 with
software rendering. L3 is the big jump; L6 is another project.

## The minimum glibc requires

- `arch_prctl(ARCH_SET_FS)` for TLS; `set_tid_address`.
- `set_robust_list` (robust futex); `rseq` is optional (glibc 2.35+ falls back
  to a syscall on `ENOSYS`).
- vDSO: `clock_gettime`, `gettimeofday`, `time`, `getcpu`. It works without a
  vDSO (syscall fallback), but you must expose a valid vDSO or at least not
  break the aux vector.
- `execve` with ELF64, `PT_INTERP` (`ld-linux-x86-64.so.2`), `AT_PHDR`,
  `AT_ENTRY`, `AT_RANDOM`, `AT_EXECFN`, `AT_SYSINFO_EHDR`.
- `/proc/self/{maps,stat,status,fd,exe}`, `/sys/devices/system/cpu`, `/dev/null`,
  `/dev/urandom`, `/dev/tty`, `/dev/shm` (tmpfs).
- `locale`, `/etc/ld.so.cache`, `/usr/lib/locale`, `nsswitch` (NSS can use
  files; systemd uses nss-systemd).
- Termios: `ioctl(TCGETS/TCSETS)` for `isatty`, job control (`TIOCSPGRP`).

## pacman: the concrete surface

`pacman` (libalpm + libcurl + gpgme + libarchive) additionally needs:

- Decompression: gzip/xz/zstd (libarchive); signatures: gpg (fork/exec of
  `gpg`, Unix sockets, `wait4`, signals); `curl` for mirrors (TLS, DNS,
  sockets, poll/epoll, `SO_*`).
- Installation: `renameat2`, `unlinkat`, `symlinkat`, `linkat`, `chmod`,
  `chown`, `utimensat`, `flock`, `fallocate`, `fsync`; xattrs for
  `security.capability` (`setxattr`).
- State: `/var/lib/pacman` (tar.gz DB), `/var/cache/pacman/pkg`, lockfile.
- Arch rootfs: `/etc/pacman.conf`, `mirrorlist`, keyring in
  `/etc/pacman.d/gnupg`, `SigLevel = Required` in X.
- Practical test: run `pacman -Sy`, `pacman -S tree`, `pacman -Qkk` inside the
  new kernel and compare with Linux.

## systemd: the big jump (L3)

systemd PID1 uses, beyond everything above:

- cgroups v2: mount `cgroup2`, `clone` into cgroups, `cgroup.procs`,
  delegation, systemd as the manager.
- namespaces: `unshare`, `setns`, mount/pid/net/user/uts/ipc;
  `mount_setattr`.
- netlink: kobject uevents (udev), rtnetlink (network), genetlink.
- `signalfd4`, `timerfd_*`, `eventfd2`, `epoll`, `inotify_init1/add_watch`,
  `fanotify` (optional), `pidfd`.
- New mount API (`fsopen`/`fsmount`/`move_mount`) or the classic one;
  `pivot_root`, `switch_root` (userspace), mounting
  tmpfs/proc/sysfs/devtmpfs/cgroup2.
- seccomp (PID1 filters services; it may degrade on `ENOSYS`, but systemd
  expects support), keyrings (`add_key`, `keyctl`), `prctl` (subreaper,
  `PR_SET_NO_NEW_PRIVS`), `memfd_create`, `getrandom`.
- `/sys` and `/proc` with the semantics systemd/udev expect (uevent, devices,
  cgroups, optional binfmt_misc, `modules`).
- TPM/verity/EFI optional; they do not block a basic boot.

Advice: do not chase systemd at the beginning. A custom init + a
software-rendered compositor gives a usable system sooner and lets you iterate
on the ABI with `strace`.

## Precedents that save design time

| Project | Strategy | Lesson |
|---|---|---|
| **WSL1 (lxcore)** | translates Linux syscalls to NT; no modules; no GPU | the ABI is translatable; performance and fine semantics cost |
| **gVisor** | userspace kernel (Sentry) + ptrace/KVM/systrap platforms; Go | glibc/containers can run without a Linux kernel; no modules or GPU; partial coverage |
| **FreeBSD Linuxulator** | syscall translation + LinuxKPI for drivers | LinuxKPI compiles Linux drivers (drm-kmod) but **not** proprietary NVIDIA |
| **Asterinas** | native Rust kernel, Linux ABI, 240+ syscalls; **no modules** | the most serious path for a new kernel; software DRM already works |
| **Redox** | source compatibility, not binary | porting programs is different from running Arch binaries |
| **Proton/Wine** | not a kernel; translates Win32 APIs | useful as a layering idea, not as an ABI |

## How to discover the real surface (do not guess)

```bash
# Profile an Arch binary and see its syscalls
strace -f -qq -e trace=all -o /tmp/trace pacman -Sy
strace -f -c tree /usr 2>&1 | sort -k2 -n | tail -40

# See which files/structures it expects
strace -f -e trace=openat,statx,readlinkat bash -c 'echo hi'
ldd /usr/bin/pacman; readelf -l /usr/bin/bash | grep interpreter

# Test compatibility on the new kernel
# (inside the guest) busybox sh -> bash -> coreutils -> pacman -> systemd
```

ABI implementation rules:

1. Return `-ENOSYS` for unimplemented calls, never a fake `0`.
2. Copy structs with exact x86_64 sizes/alignments; use `repr(C)` and `sizeof`
   tests against Linux.
3. Respect `errno` and flags; many programs only check `errno`.
4. Implement `statx` (not just `stat`) and `getdents64`.
5. Take care with `clone`/`clone3` (flags, TLS, stack) and `execve`
   (argv/env/auxv).
6. vDSO and `rseq` can wait; glibc works slower without them.
7. `/proc` and `/sys` are not optional for modern userland.
8. Conformance tests: LTP (subset), syzkaller (fuzz), comparative `strace`.

## What this ABI does **not** include

- Loading `.ko` files (KABI): out.
- Full network namespaces, netfilter, eBPF, io_uring: can be postponed; many
  programs work without them.
- Full `ptrace` (debuggers), `userfaultfd`, `kexec`: postponed.
- Nested virtualization/KVM: only if you build a hypervisor.
- GPU: it is a separate ABI (DRM ioctls), see `06`.
