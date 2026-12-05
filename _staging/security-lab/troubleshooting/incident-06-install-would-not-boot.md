# Incident 06: Manual install would not boot

**Status:** Built
**Date:** Nov 3 2026
**Where:** ThinkPad T470 (`coyote`), during a manual Arch-style install via the Arch ISO (systemd-boot), before the move to EndeavourOS (Arch-based).

## Symptom

After a reboot, the live USB environment looked empty. "Everything is gone." After I removed the USB stick, the installed system would not boot.

## Diagnosis

I booted the installer ISO again. `lsblk` and `blkid` showed the partitions. One that would not mount was swap. I mounted root, the EFI system partition, and home, then:

```bash
arch-chroot /mnt
bootctl status
```

I read `/boot/loader/entries/*.conf`.

## Root cause

Nothing was lost. The installer ISO runs from RAM, so a live session that was not saved looks empty after a reboot.

The boot failure was a systemd-boot entry. `root=PARTUUID=` was empty, and two names were mistyped: `vmlinuz=linux` and `initrid`.

## Fix

I took the root partition's PARTUUID from `blkid` and edited the entry:

```
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=PARTUUID=<PARTUUID_FROM_BLKID> rw
```

The `title` line is what that boot entry said. The laptop later moved to EndeavourOS (Arch-based). I am not describing the current OS with that title.

Then I rebooted.

## Lesson

When it looks like the data is gone after a reboot, check which environment you booted, and mount the real disk before you reinstall. Read the whole boot entry one line at a time.

Mistyped device names (`nvme0np1` versus `nvme0n1p1`) cost a loop on the same day. I am not publishing the real device path.
