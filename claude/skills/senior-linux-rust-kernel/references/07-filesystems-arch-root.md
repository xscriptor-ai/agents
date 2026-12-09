# Mounting Arch: filesystems, X btrfs layout and rootfs

Snapshot: **2026-12-06**. Aimed at running a real Arch rootfs from a new kernel
(QEMU first, hardware later) and at X Linux's layout.

## What "mounting Arch" means

For an Arch rootfs to be usable, in order:

1. **Block layer**: disk driver (virtio-blk/NVMe/AHCI) + GPT.
2. **FS driver**: ext4/btrfs/xfs (mount and read; write later).
3. **VFS**: inodes, dentries, permissions, symlinks, `statx`, xattrs, `mmap`.
4. **Page cache + writeback**: performance and consistency.
5. **Minimal rootfs**: `/usr`, `/etc`, `/var`, `/proc`, `/sys`, `/dev`, `/run`,
   `/tmp`; `ld.so`; `/etc/passwd`; locales.
6. **pacman**: DB, keys, network, xattrs, locks.

## X Linux layout (contract)

```
subvol @          -> /              root; first generation = /@
subvol @home      -> /home          never rolled back
subvol @snapshots -> /.snapshots    generation snapshots (0700)
subvol @xstate    -> /var/lib/x     manifests, packages.tsv, services, boot/, current, pending
/boot             ESP 1 GiB FAT32 (GRUB/systemd-boot, kernels, UKI)
/tmp              tmpfs
```

- Generations: `x gen new` creates a writable btrfs snapshot, a `manifest.json`
  schema 2, and the new generation becomes the default boot target.
- Rollback: `x gen rollback <id>` creates a safety generation, pins the target
  and rewrites entries; `x gen verify/boot/diff/...`.
- A hypothetical kernel must mount `@` (or `subvolid=256`) and `@home`;
  `@snapshots` and `@xstate` only if it integrates with X.
- archiso v91 ISO: `bios.syslinux` + `uefi.grub`; target GRUB (BIOS+UEFI) or
  systemd-boot (UEFI); `[x]` keyring embedded; `SigLevel = Required`.

## Filesystems: real difficulty

| FS | Read | Write | Notes |
|---|---|---|---|
| **ext4** | medium | medium-high | extents, journal, htree, checksums; the most tractable |
| **btrfs** | high | **very high** | COW, checksums, B-trees, subvolumes, snapshots, RAID, send/receive |
| **XFS** | high | high | journaling, B+tree, allocation groups |
| **FAT32 (ESP)** | low | low | simple drivers; firmware/UEFI |
| **tmpfs/ramfs** | low | low | mandatory for `/tmp`, `/run`, `/dev/shm` |
| **overlayfs** | medium | medium | layers for RO rootfs + RW upper |
| **9p / virtio-fs** | low-medium | medium | share the host rootfs in QEMU |

Rule: **do not implement btrfs write in v1**. A wrongly written btrfs does not
fail cleanly: it corrupts data and snapshots. Reading subvolumes and booting is
enough.

## MVP strategies (least to most)

### A. virtio-fs / 9p (recommended to start)

The host exports an Arch rootfs (extracted with `pacstrap` or
`bootstrap.tar.zst`) and the new kernel mounts it over virtio-fs or 9p. No disk
or real FS driver needed. Asterinas uses mature virtio-fs; QEMU supports 9p and
virtiofsd.

```bash
# Host: Arch rootfs in /srv/archroot
sudo pacstrap -c /srv/archroot base base-devel pacman
# QEMU: share it with virtio-9p
qemu-system-x86_64 ... -virtfs local,path=/srv/archroot,mount_tag=root,security_model=none
# Guest: mount -t 9p -o trans=virtio,version=9p2000.L root /mnt
```

Advantage: validates ABI, VFS and userland without writing ext4/btrfs.
Disadvantage: not a real disk; performance and fine POSIX semantics depend on
the transport; cannot test persistence/power cuts.

### B. ext4 read-only + overlay tmpfs

Rootfs ext4 (or the ISO) mounted RO; an upper tmpfs + overlayfs provides
ephemeral writes. This is the live-ISO pattern. Implementing ext4 RO (extents,
htree dirs, symlinks, xattrs) is a bounded project; writing is another.

### C. btrfs read-only with subvolumes

For the X layout: find the superblock, read the chunk tree/root tree/FS tree,
resolve `subvolid`, mount `@`. Read-only. More work than ext4 but possible; do
not touch write.

### D. ext4 RW "scratch"

To install packages and test persistence, ext4 is more viable than btrfs. Still:
journal recovery, allocation, fsync and power-cut tests are mandatory.

## Arch rootfs: pieces the kernel must support

- `/usr/bin`, `/usr/lib`, `/usr/share`; `/bin -> usr/bin`, `/lib -> usr/lib`
  (usrmerge).
- `ld-linux-x86-64.so.2`, `ld.so.cache`, `glibc`, `gcc-libs`.
- `/etc/passwd`, `/etc/group`, `/etc/nsswitch.conf`, `/etc/resolv.conf`,
  `/etc/localtime`, `/etc/locale.gen`/`locale.conf`.
- `/proc` (procfs), `/sys` (sysfs), `/dev` (devtmpfs + udev or static),
  `/run` (tmpfs), `/tmp`, `/dev/shm`, `/dev/pts` (devpts).
- `/var/lib/pacman` (DB), `/var/cache/pacman/pkg`, `/var/log`.
- `/etc/pacman.d/gnupg` (keyring), `mirrorlist`, `pacman.conf`.
- Firmware: `/usr/lib/firmware` (only if drivers use it).

## pacman inside the new kernel

Requirements are covered in `04`; here is what is FS-specific:

- `renameat2(RENAME_NOREPLACE|RENAME_EXCHANGE)`, `linkat`, `symlinkat`,
  `unlinkat`, `mkdirat`, `fchmodat2`, `fchownat`, `utimensat`.
- xattrs (`setxattr`, `getxattr`, `listxattr`) for capabilities/ACLs.
- `flock`/`fcntl(F_SETLK)` for the DB lock.
- `fallocate`, `fsync`, `fdatasync`, `syncfs`.
- tar/zstd/xz/gzip: pacman uses libarchive; the kernel only provides I/O.
- gpg: `fork`/`exec`, pipes, Unix sockets, `wait4`, signals, `/dev/urandom`.
- Network: `socket`, `connect`, `poll/epoll`, DNS (glibc resolves;
  `/etc/resolv.conf`).
- Signatures: `[x]` uses `SigLevel = Required`; without a valid keyring pacman
  refuses. For the MVP you can use a test rootfs with `SigLevel = Never` or
  pre-seed the keyring.

L2 acceptance test:

```bash
pacman -Q                       # local DB
pacman -Sy                      # network + sync DB
pacman -S --noconfirm tree      # download, verify signature, install
tree --version                  # new binary runs
pacman -Qkk tree                # file verification
```

## Persistence and crash consistency

- ext4: journal (`data=ordered`), `fsync` before critical renames; recovery
  after power cut.
- btrfs: COW + checksums + transactions; writing it correctly is hard; for v1,
  RO.
- Overlay/tmpfs: not persistent; document it.
- Tests: kill QEMU (`kill -9`, `-no-reboot`) at random moments and check
  `fsck`/mount; vibeOS does this with its CoW FS.
- `fsync`/`fdatasync` must be real; if ignored, pacman lies and packages are
  lost.

## LUKS, Secure Boot and generations

- LUKS2: dm-crypt + Argon2id; requires crypto in the kernel or userspace
  (cryptsetup in the initramfs). For kernel, leave it until after the MVP.
- Secure Boot: sign the UKI/kernel; measure PCRs; TPM2 enroll
  (systemd-cryptenroll).
- X generations: the kernel must boot `@` via `subvolid`/`rootflags`; boot
  entries and `x-rescue` are managed by `x` (scripts), not the kernel.

## Common mistakes

- Mounting `@` without `subvol=`/`subvolid=` and ending up at the btrfs
  top-level.
- RO rootfs without overlay: pacman fails to write; it looks like an ABI bug.
- Not mounting `/proc`/`/sys`/`/dev`: bash and systemd fail in strange ways.
- `fsync` as a no-op: silent corruption after a power cut.
- Implementing btrfs write before ext4 read: months lost.
- Forgetting coherent `/etc/mtab`/`/proc/mounts`: `mount`, `findmnt`, `pacman`
  and systemd get confused.
