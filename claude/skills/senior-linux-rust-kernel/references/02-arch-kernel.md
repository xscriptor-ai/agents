# Arch Linux: kernel, package, initramfs and boot

Snapshot: **2026-12-06**. Sources: official PKGBUILD at
<https://gitlab.archlinux.org/archlinux/packaging/packages/linux>, ArchWiki
(`Kernel`, `Mkinitcpio`, `Unified kernel image`), archlinux.org API.

## Official kernels

| Package | Version | Repo | Profile |
|---|---|---|---|
| `linux` | **7.3.6.arch1-2** | core | stable, Arch config, `CONFIG_HZ=1000` |
| `linux-lts` | **6.18.66-1** | core | LTS 6.18 (the "new" LTS) |
| `linux-zen` | **7.3.6.zen1-2** | extra | desktop/low latency (Zen patchset) |
| `linux-hardened` | **7.3.7.hardened1-1** | extra | extra mitigations and hardening |
| `linux-rt` | **7.2.15.rt3.arch1-5** | extra | `PREEMPT_RT` |
| `linux-rt-lts` | **6.18.66.rt10.arch1-1** | extra | RT on LTS |

Derived names: `linux-headers` (or `linux-lts-headers`, ...), `linux-docs`.
`linux` provides `KSMBD-MODULE`, `NTSYNC-MODULE`, `VIRTUALBOX-GUEST-MODULES`,
`WIREGUARD-MODULE` and depends on `coreutils`, `initramfs` (provided by
`mkinitcpio`) and `kmod`.

## Anatomy of the official PKGBUILD (7.3.7.arch1)

```bash
pkgbase=linux
pkgver=7.3.7.arch1
pkgrel=1
_srcname=linux-${pkgver%.*}
_srctag=v${pkgver%.*}-${pkgver##*.}
source=(
  https://cdn.kernel.org/pub/linux/kernel/v${pkgver%%.*}.x/${_srcname}.tar.{xz,sign}
  $url/releases/download/$_srctag/linux-$_srctag.patch.zst{,.sig}
)
source_x86_64=(config.x86_64)
```

- Source: kernel.org tarball + **Arch's own patch** (`archlinux/linux`, GitHub)
  + `config.x86_64` versioned in the package repo.
- `prepare()`: writes `localversion.10-pkgrel` (the `-2`), applies the patch,
  `cp config.$CARCH .config`, `make olddefconfig`, and leaves `version` with
  `make -s kernelrelease`.
- `build()`: `make all` + `make -C tools/bpf/bpftool vmlinux.h
  feature-clang-bpf-co-re=1` + `make htmldocs` in parallel.
- `_package()`: installs the kernel as
  `/usr/lib/modules/$(kernelrelease)/vmlinuz` (systemd expects it there for
  hibernation), writes `pkgbase`, and runs `make modules_install` with
  `ZSTD_CLEVEL=19 INSTALL_MOD_STRIP=1 DEPMOD=/doesnt/exist` (modules are
  zstd-compressed and the pacman hook runs `depmod`).
- `_package-headers()`: installs the build tree in
  `/usr/lib/modules/$(ver)/build`, `Module.symvers`, scripts, headers,
  `vmlinux.h`, an unstripped VDSO, and **Rust `.rmeta`/`.so` files** if
  `CONFIG_RUST=y`; symlinks `/usr/src/linux`.
- `_package-docs()`: copies `Documentation/` to `/usr/share/doc/linux`.

Lessons for X: the contract is not "a vmlinuz in /boot", it is
`/usr/lib/modules/$(uname -r)/{vmlinuz,pkgbase}` + mkinitcpio preset + headers
in `build/` + zstd modules + `depmod` via hook.

## Arch config (real highlights, 7.3)

`config.x86_64` has ~12.8k lines. The relevant ones:

| Option | Value | Implication |
|---|---|---|
| `CONFIG_CC_IS_GCC` | y | C with GCC; Rust with rustc/LLVM separately |
| `CONFIG_RUST` | y | Rust abstractions compiled |
| `CONFIG_RUSTC_VERSION_TEXT` | rustc 1.100.1, LLVM 23.1.5 | Arch toolchain |
| `CONFIG_HZ_1000` / `CONFIG_HZ=1000` | y | 1000 Hz |
| `CONFIG_PREEMPT_DYNAMIC` | y | PREEMPT selectable at runtime |
| `CONFIG_SCHED_CLASS_EXT` | y | sched_ext (BPF schedulers, `scx-scheds`) |
| `CONFIG_MODULE_COMPRESS_ZSTD` | y | `.ko.zst` modules |
| `CONFIG_DEBUG_INFO_BTF` | y | BTF for eBPF/CO-RE |
| `CONFIG_LTO_NONE` | y | no LTO |
| `CONFIG_RUST_FW_LOADER_ABSTRACTIONS` | y | firmware from Rust |
| `CONFIG_DRM_NOUVEAU` | m | classic Nouveau |
| `CONFIG_DRM_NOVA` | **is not set** | Nova is disabled (WIP) |

Note: `CONFIG_RUST=y` does not imply active Rust drivers; only the abstractions
and whatever each driver selects.

## Initramfs: mkinitcpio 42.2

`mkinitcpio` **42.2** provides `initramfs` (hence the `linux` package
dependency). It is a Bash script that generates a compressed SVR4 CPIO image.

- **Two modes**: **systemd** initramfs (default, if `systemd` is in `HOOKS`)
  uses systemd units; **busybox** initramfs uses `init` + runtime hooks in ash.
  The choice is the presence/absence of the `systemd` hook.
- **Config**: `/etc/mkinitcpio.conf` + drop-ins in
  `/etc/mkinitcpio.conf.d/*.conf`. Variables: `MODULES`, `BINARIES`, `FILES`,
  `HOOKS`, `COMPRESSION`, `COMPRESSION_OPTIONS`, `MODULES_DECOMPRESS`.
- **Presets**: `/etc/mkinitcpio.d/<pkgbase>.preset` (e.g. `linux.preset`);
  generated automatically when the kernel is installed/upgraded, and a pacman
  hook regenerates the images. `mkinitcpio -P` regenerates all; `-p linux` one.
- **Typical hooks** (order): `base`, `systemd` (or `udev`), `autodetect`,
  `microcode`, `modconf`, `kms`, `keyboard`, `keymap`, `consolefont`, `block`,
  `filesystems`, `fsck`; optional `encrypt`/`sd-encrypt`, `lvm2`, `mdadm_udev`,
  `btrfs`, `resume`, `usr`, `net`.
- **Compression**: zstd by default for kernel >= 5.9; Arch compresses modules
  and firmware with zstd 19; `MODULES_DECOMPRESS=yes` only when chasing size.
- **Microcode**: the `microcode` hook packs it into the initramfs (replaces the
  old `--microcode` flag and separate `initrd` lines); AMD/Intel in
  `/usr/lib/firmware/{amd,intel}-ucode/`.
- **Inspection**: `lsinitcpio --analyze /boot/initramfs-linux.img`.

## UKI (Unified Kernel Image)

A UKI = UEFI stub (`systemd-stub`) + kernel + initramfs + cmdline + os-release
+ splash, in a signable PE file. systemd-boot auto-discovers it in
`ESP/EFI/Linux/*.efi`.

- With mkinitcpio: in the preset, set
  `default_uki="ESP/EFI/Linux/arch-linux.efi"` (and optionally comment out
  `default_image=` to avoid a duplicate initramfs); `mkinitcpio -P`. If
  `systemd-ukify` is installed, mkinitcpio delegates to it unless `--no-ukify`.
- Cmdline: `/etc/cmdline.d/*.conf` (concatenated) or `/etc/kernel/cmdline`.
  In a UKI the `.cmdline` is embedded; with Secure Boot active, parameters
  passed by the bootloader are ignored.
- Alternatives: `kernel-install` with `layout=uki` (`/etc/kernel/install.conf`),
  `ukify` directly, `dracut`, or manual `objcopy`.
- Booting: systemd-boot detects it automatically; GRUB can chainload it; it can
  also be booted via an `efibootmgr` entry or placed at
  `ESP/EFI/BOOT/BOOTx64.EFI`.

## Boot, Secure Boot and firmware

- Usual bootloaders: systemd-boot (UEFI, simple, UKI), GRUB (BIOS+UEFI, more
  flexible), Limine, rEFInd. X Linux supports GRUB (BIOS+UEFI) and systemd-boot
  (UEFI) with per-generation entries + `x-rescue`.
- Secure Boot: `sbctl` (create/enroll keys, sign), mkinitcpio post-hook with
  `sbsign`, or `systemd-sbsign`/`ukify`. Signing the UKI covers
  kernel+initramfs; without a UKI, kernel and modules must be signed
  separately.
- Firmware: `linux-firmware` **20261124**, with split packages; for NVIDIA GSP
  there is **`linux-firmware-nvidia`**. `linux-firmware` is an optdepends of
  `linux`, not a hard dependency.
- Modules: `kmod`, `depmod`, `modprobe.d`, `dkms` for out-of-tree (NVIDIA
  proprietary, VirtualBox, ZFS). `linux-headers` is a DKMS requirement.
- Microcode: `amd-ucode` / `intel-ucode`; the `microcode` hook integrates it.

## Recipe: your own kernel packaged as `linux-<something>`

```bash
# 1. Source and config
pkgctl repo clone --protocol=https linux
cd linux
cp config.x86_64 config.my-kernel
# edit config.my-kernel (or start from make localmodconfig)

# 2. Minimal PKGBUILD: pkgbase=linux-mykernel, _srcname, source,
#    prepare/build/package; keep /usr/lib/modules/$(ver)/vmlinuz, pkgbase,
#    zstd modules, headers

# 3. Build and install
makepkg -s
sudo pacman -U linux-mykernel-*.pkg.tar.zst linux-mykernel-headers-*.pkg.tar.zst

# 4. Preset and images (the package can ship its own)
sudo mkinitcpio -P
sudo bootctl list   # or grub-mkconfig -o /boot/grub/grub.cfg
```

Checklist for a healthy kernel package:

- `vmlinuz` inside `/usr/lib/modules/$(uname -r)/`.
- `pkgbase` file (mkinitcpio uses it for names).
- correct `depmod` (pacman hook, not the PKGBUILD).
- headers in `build/` and `/usr/src/<pkgbase>`.
- preset in `/etc/mkinitcpio.d/` and a pacman hook that regenerates.
- zstd modules and firmware available.
- if using UKI: entry in `ESP/EFI/Linux/`, signed when Secure Boot is on.

## Integration with X Linux (equislinux)

X contract (see the `xlnux` skill):

- btrfs layout: `@ -> /`, `@home -> /home`, `@snapshots -> /.snapshots`,
  `@xstate -> /var/lib/x`; 1 GiB FAT32 ESP; `/tmp` tmpfs.
- archiso v91 ISO: `bios.syslinux` + `uefi.grub`; GRUB (BIOS+UEFI) or
  systemd-boot (UEFI); per-generation entries and `x-rescue`.
- `[x]` is signed with `SigLevel = Required`; `xpm`/`xpkg` in Rust; btrfs
  generations with `manifest.json` schema 2; pacman pre/post hooks.
- For an X-specific kernel (`linux-x`/`kernel`): publish it in `[x]`, include
  preset, headers and firmware; the ISO must ship the package and keyring;
  generations must archive/restore kernels per generation (already do) and
  rewrite boot entries.
- Minimum test: install in QEMU (`xauto=1` + cidata), `mkinitcpio -P`, reboot,
  `x gen verify`, and confirm the new generation is the default.

## Common mistakes

- Kernel installed without `pkgbase` → mkinitcpio cannot find the preset.
- `make install` instead of packaging → `/boot` drifts from
  `/usr/lib/modules`.
- UKI without ESP space (1 GiB fills up with several kernels/UKIs).
- Signing the kernel but not the initramfs/UKI → Secure Boot fails.
- Modules without `depmod` or compressed differently → `modprobe` cannot find.
- `autodetect` in the primary image and booting on another machine → missing
  driver.
- Nova: `CONFIG_DRM_NOVA` is disabled in Arch; do not expect Nova in `linux`
  today.
