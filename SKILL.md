---
name: secure-boot-locked-bios
description: >
  Guide for installing and maintaining Linux on Dell laptops with a locked
  BIOS supervisor password and Secure Boot that cannot be disabled.
  Use when dealing with Secure Boot bypass via Ubuntu shim + MOK keys,
  kernel signing, systemd-boot disguised as grubx64.efi, automated
  pacman hooks for signature persistence, and UEFI firmware recovery
  without BIOS access. Tested on Dell Latitude 7330 with CachyOS (Arch-based).
  Applicable to any Dell with locked BIOS + active Secure Boot.
---

# Secure Boot on Dell with Locked BIOS

Complete guide for installing and maintaining Linux on Dell laptops where the BIOS
supervisor password is unknown and Secure Boot cannot be disabled.

## The Problem

Many second-hand or ex-corporate Dell laptops have:
- BIOS supervisor password set by previous owner/organization
- Secure Boot enabled and locked (cannot be toggled)
- F12 boot menu blocked for unregistered devices
- No way to reset the password (modern Dell uses a dedicated security chip, not CMOS)

This blocks normal Linux installation because:
1. You cannot boot from USB (F12 blocked or Secure Boot rejects unsigned bootloaders)
2. You cannot disable Secure Boot (BIOS locked)
3. Most Linux distros (Arch, CachyOS, Gentoo, etc.) don't have Microsoft-signed bootloaders

## The Solution — Ubuntu Shim + MOK Keys

Ubuntu's bootloader (shim) is signed by Microsoft. We use it as a "Trojan horse"
to bypass Secure Boot, then sign our actual Linux bootloader and kernel with
personal MOK (Machine Owner Key) keys.

### Architecture Overview

```
BIOS (only trusts Microsoft)
  ↓
BOOTX64.EFI = Ubuntu's shim (signed by Microsoft) ← the Trojan horse
  ↓
Shim looks for grubx64.efi (hardcoded filename)
  ↓
grubx64.efi = systemd-boot RENAMED and signed with MOK
  ↓
vmlinuz-linux = kernel signed with MOK
  ↓
Linux boots successfully
```

### Key Concepts

- **Shim:** A small bootloader signed by Microsoft that acts as a bridge.
  The BIOS trusts it because of Microsoft's signature.
- **MOK (Machine Owner Key):** Your personal signing key. The shim consults
  enrolled MOK keys to validate the next bootloader in the chain.
- **grubx64.efi:** The shim searches for this filename specifically. It doesn't
  care what's inside — it can be GRUB, systemd-boot, or any other bootloader,
  as long as it's signed with an enrolled MOK key.
- **mmx64.efi:** The MOK Manager — handles key enrollment. Must exist alongside
  the shim in `/EFI/BOOT/`.

### Critical Rules

1. **NEVER overwrite BOOTX64.EFI** — it's the Ubuntu shim (Microsoft-signed).
   If overwritten, the BIOS will reject boot entirely.
2. **grubx64.efi must be re-signed** after every systemd update — systemd-boot
   overwrites it with an unsigned version.
3. **Kernels must be signed** with MOK after every kernel update.
4. **mmx64.efi must exist** in `/EFI/BOOT/` — the shim expects it for MOK management.

## Phase 1 — Generate and Enroll MOK Keys

This must be done from a working Linux installation on the target machine.
Ubuntu installed via the "trampoline disk" method (see Phase 0) works.

### Generate keys

```bash
mkdir ~/mok-keys && cd ~/mok-keys

openssl req -newkey rsa:4096 -nodes -keyout MOK.key \
  -new -x509 -sha256 -days 3650 \
  -subj "/CN=My Secure Boot Key/" \
  -out MOK.crt

openssl x509 -outform DER -in MOK.crt -out MOK.der
```

### Enroll in firmware

```bash
sudo mokutil --import ~/mok-keys/MOK.der
# Enter a temporary password — needed at next reboot only
```

Reboot → Blue screen "MOK Management" appears → Enroll MOK → Continue → Yes →
Enter the password → Reboot.

**This does NOT require the BIOS password.** MOK enrollment happens at the
shim level, not at the BIOS level.

### Verify enrollment

```bash
sudo mokutil --list-enrolled | grep "CN="
# Should show your key: CN=My Secure Boot Key
```

## Phase 0 — The Trampoline Disk (Getting Linux Running)

If you have no working Linux on the target machine, you need a "trampoline":

1. Install Ubuntu on an NVMe disk using a **different computer** (via USB installer)
2. Physically install that disk in the Dell's M.2 slot
3. Dell boots Ubuntu — Secure Boot accepts it (Ubuntu's shim is Microsoft-signed)
4. From Ubuntu, enroll your MOK keys (Phase 1)
5. Proceed to install your target distro

### Why this works

The Dell BIOS blocks **selecting** unregistered boot devices via F12, but it
**automatically boots** from the internal M.2 disk. Ubuntu's shim passes
Secure Boot validation because it carries Microsoft's signature.

## Phase 2 — Prepare the Installation Media

Standard USB installers won't boot (Secure Boot rejects them). Solution:
write the ISO to an NVMe disk and inject the signed shim.

### Write ISO to NVMe disk

```bash
sudo dd if=your-distro.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

### Mount the EFI partition of the installer disk

```bash
# Identify the EFI partition (small FAT32/vfat partition)
lsblk -o NAME,FSTYPE,SIZE,LABEL
sudo mkdir -p /mnt/target_efi
sudo mount /dev/sdX2 /mnt/target_efi  # adjust partition number
```

### Inject the shim and sign the bootloader

```bash
# Replace bootloader with Ubuntu's shim (Microsoft-signed)
sudo cp /boot/efi/EFI/ubuntu/shimx64.efi /mnt/target_efi/EFI/BOOT/BOOTx64.EFI

# Copy Ubuntu's GRUB and sign it with MOK
sudo cp /boot/efi/EFI/ubuntu/grubx64.efi /mnt/target_efi/EFI/BOOT/grubx64.efi
sudo sbsign --key ~/mok-keys/MOK.key --cert ~/mok-keys/MOK.crt \
  --output /mnt/target_efi/EFI/BOOT/grubx64.efi \
  /mnt/target_efi/EFI/BOOT/grubx64.efi

# Copy the grub.cfg from the installer to the EFI partition
sudo mkdir -p /mnt/target_efi/boot/grub
sudo mount /dev/sdX1 /mnt/target_iso  # mount the ISO partition
sudo cp /mnt/target_iso/boot/grub/grub.cfg /mnt/target_efi/boot/grub/grub.cfg
```

### Important notes

- The EFI partition may be read-only if it's ISO9660. Kernels inside cannot
  be signed directly — the installer GRUB menu may show "bad shim lock signature"
  for the kernel. This is expected and resolved after installation.
- If the GRUB menu doesn't appear automatically, at the `grub>` prompt type:
  `configfile (cd0)/boot/grub/grub.cfg`

## Phase 3 — Post-Installation Signing

After installing your distro, the bootloader and kernel on the target disk
must be signed before the first reboot.

### From a working Linux (Ubuntu trampoline or Live environment)

```bash
# Mount the new installation's EFI partition
sudo mount /dev/nvme0n1p1 /mnt/new_efi

# Sign all kernels
sudo find /mnt/new_efi -name "vmlinuz*" -exec \
  sbsign --key /mnt/new_efi/mok-keys/MOK.key \
         --cert /mnt/new_efi/mok-keys/MOK.crt \
         --output {} {} \;

# Sign systemd-boot
sudo sbsign --key /mnt/new_efi/mok-keys/MOK.key \
            --cert /mnt/new_efi/mok-keys/MOK.crt \
            --output /mnt/new_efi/EFI/systemd/systemd-bootx64.efi \
            /mnt/new_efi/EFI/systemd/systemd-bootx64.efi

# Copy systemd-boot as grubx64.efi (shim expects this name)
sudo cp /mnt/new_efi/EFI/systemd/systemd-bootx64.efi /mnt/new_efi/EFI/BOOT/grubx64.efi
sudo sbsign --key /mnt/new_efi/mok-keys/MOK.key \
            --cert /mnt/new_efi/mok-keys/MOK.crt \
            --output /mnt/new_efi/EFI/BOOT/grubx64.efi \
            /mnt/new_efi/EFI/BOOT/grubx64.efi

# Inject the shim as the master bootloader
sudo cp /path/to/ubuntu/shimx64.efi /mnt/new_efi/EFI/BOOT/BOOTX64.EFI

# Copy MOK Manager
sudo cp /path/to/ubuntu/mmx64.efi /mnt/new_efi/EFI/BOOT/mmx64.efi

# Copy MOK keys to the new disk for future use
sudo cp -r ~/mok-keys /mnt/new_efi/mok-keys/

# Unmount
sudo umount /mnt/new_efi
```

## Phase 4 — Automated Signing with Pacman Hooks (Arch/CachyOS)

Without automation, every kernel or systemd update will break boot.

### Install signing tools

```bash
sudo pacman -S sbsigntools
```

### Create hooks directory

```bash
sudo mkdir -p /etc/pacman.d/hooks
```

### Hook: Sign kernel after update

File: `/etc/pacman.d/hooks/90-sign-kernel.hook`

```ini
[Trigger]
Type = Package
Operation = Install
Operation = Upgrade
Target = linux
# Change Target to your kernel package name, e.g.:
# Target = linux-cachyos
# Target = linux-zen

[Action]
Description = Signing kernel for Secure Boot...
When = PostTransaction
Exec = /bin/sh -c 'sbsign --key /boot/mok-keys/MOK.key --cert /boot/mok-keys/MOK.crt --output /boot/vmlinuz-linux /boot/vmlinuz-linux'
# Adjust the vmlinuz path to match your kernel
```

### Hook: Sign systemd-boot after update (MUST be 99, not 90)

File: `/etc/pacman.d/hooks/99-sign-systemd-boot.hook`

```ini
[Trigger]
Type = Package
Operation = Install
Operation = Upgrade
Target = systemd

[Action]
Description = Signing systemd-boot for Secure Boot (final step)...
When = PostTransaction
Exec = /bin/sh -c 'sbsign --key /boot/mok-keys/MOK.key --cert /boot/mok-keys/MOK.crt --output /boot/EFI/systemd/systemd-bootx64.efi /boot/EFI/systemd/systemd-bootx64.efi && cp /boot/EFI/systemd/systemd-bootx64.efi /boot/EFI/BOOT/grubx64.efi && sbsign --key /boot/mok-keys/MOK.key --cert /boot/mok-keys/MOK.crt --output /boot/EFI/BOOT/grubx64.efi /boot/EFI/BOOT/grubx64.efi'
```

**WHY 99 AND NOT 90:** During a systemd update, the package manager runs its own
systemd-boot update routine that copies a fresh (unsigned) `systemd-bootx64.efi`
to `/EFI/BOOT/grubx64.efi`. If the signing hook runs at priority 90, it signs
the file BEFORE systemd overwrites it — resulting in an unsigned bootloader and
a `Security Violation` error on next boot. Priority 99 ensures the hook runs
AFTER systemd finishes, so the signature sticks.

## Recovery Without Opening the Laptop

If boot fails after an update (Security Violation):

1. Connect a disk with Ubuntu via NVMe-to-USB adapter (do NOT open the laptop)
2. Power on the Dell — it will try to boot from the internal disk and fail
3. Press OK on the Security Violation error
4. The firmware falls through to the next registered UEFI entry → Ubuntu boots
5. From Ubuntu, mount the internal disk's EFI partition and re-sign grubx64.efi
6. For editing system files on btrfs, mount with the correct subvolume:
   `sudo mount -o subvol=@ /dev/nvme0n1p2 /mnt/root`

**Note:** F12 is blocked by the BIOS password, but already-registered UEFI entries
(like "Ubuntu") boot without needing F12.

## NVRAM Considerations

### "Volume Full" Error

```
Failed to set MokListRT: Volume Full
```

This means the Dell's NVRAM is full — not the disk. Solutions:

```bash
# Clean Dell crash dumps
sudo rm -f /sys/fs/pstore/*
sudo rm -f /sys/firmware/efi/efivars/dump-*

# Remove orphan boot entries
efibootmgr  # list entries
sudo efibootmgr -b XXXX -B  # delete by number
```

### Important

- NVRAM is a small chip on the motherboard with very limited space
- Multiple MOK enrollments and boot entry creations can fill it
- Dell diagnostic/telemetry data also consumes NVRAM space

## EFI Partition Structure Reference

After a successful setup, the EFI partition should contain:

```
/EFI/BOOT/BOOTX64.EFI        ← Ubuntu shim (Microsoft-signed) — NEVER TOUCH
/EFI/BOOT/grubx64.efi        ← systemd-boot renamed, signed with MOK
/EFI/BOOT/mmx64.efi          ← MOK Manager from Ubuntu
/EFI/systemd/systemd-bootx64.efi  ← original systemd-boot, signed with MOK
/mok-keys/MOK.key            ← private key (keep secure)
/mok-keys/MOK.crt            ← certificate
/vmlinuz-linux-*              ← kernel(s), signed with MOK
/initramfs-linux-*.img        ← initramfs images
/loader/entries/*.conf        ← systemd-boot menu entries
```

## Tested Hardware

- Dell Latitude 7330 (i7-1265U, BIOS 1.37.0)
- Should work on any Dell with UEFI Secure Boot and locked supervisor password

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Verification failed: (0x1A) Security Violation` | grubx64.efi lost its MOK signature | Re-sign from Ubuntu recovery |
| `Failed to open \EFI\Boot\mmx64.efi - Not Found` | MOK Manager missing | Copy mmx64.efi from Ubuntu |
| `bad shim lock signature` | Kernel not signed with MOK | Sign the kernel with sbsign |
| `Failed to set MokListRT: Volume Full` | NVRAM full | Clean pstore and orphan entries |
| Kernel Panic: unable to mount root fs | Wrong root= parameter or unsigned kernel | Fix boot entry or sign kernel |
| GRUB prompt `grub>` with no menu | grub.cfg not found | `configfile (cd0)/boot/grub/grub.cfg` |

## Credits

Developed through extensive trial-and-error on a Dell Latitude 7330 with
CachyOS (Arch-based). The shim bypass technique leverages Ubuntu's
Microsoft-signed bootloader chain and is applicable to any Linux distribution.

Author: Ascencio Ladino (@ascladino)
