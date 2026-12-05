# Incident 09: Writing the install USB with dd

**Status:** Built
**Date:** Nov 4 2026
**Where:** writing an EndeavourOS ISO to a USB stick for `coyote`.

This is a small note. It sits next to [incident 06](incident-06-install-would-not-boot.md) because both are part of getting an OS onto the laptop.

## Symptom

`dd` failed twice:

- `dd: failed to open '~/Downloads/<iso>'`
- `of=dev/sdc` with no leading slash

## Root cause

The fish shell does not expand `~` after `if=`. The output path was missing `/`, so it was not a device node.

## Fix

Check `lsblk` and be sure the target is the USB stick. `dd` overwrites whatever path you give it.

```bash
sudo umount /dev/sdX*
sudo dd if=$HOME/Downloads/<iso> of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

`<iso>` is the EndeavourOS image file. `sdX` is the USB stick from `lsblk`, not a guess.

## Lesson

Check the target device. Use `$HOME` in `dd` arguments when the shell is fish.
