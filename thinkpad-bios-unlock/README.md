# ThinkPad T470 Supervisor Password (SVP) Removal

A hands-on BIOS firmware project: removing a BIOS supervisor password from a Lenovo ThinkPad T470 I bought used, by reading the SPI flash with a CH341A programmer, patching a copy, and writing it back.

## Why
I bought this ThinkPad T470 used on eBay. It arrived factory-reset to Windows 10 Pro with a BIOS supervisor password set by a previous owner. I wanted to change firmware settings on a laptop I use, and a password I do not know gets in the way of that.

TODO(Marlo): rewrite this Why in your own words. On Nov 7 your working list did not mention firmware at all. Say if this folder should stay in the public repo.

## The Journey (read in order)
1. [CH341A Programmer Mod](01-ch341a-mod.md)
2. [BIOS Dump & Verify](02-bios-dump.md)
3. [First Patch Attempt & Signature Mismatch](03-patch-signature-mismatch.md)
4. [Archived BIOS from Badcaps](04-archived-bios.md)
5. [Patching & Injecting the Unlock Drivers](05-patch-inject.md)
6. [Restore Original & Confirm SVP Cleared](06-restore-confirm.md)

## Hardware & Tools
- ThinkPad T470 (Kaby Lake), Winbond W25Q128.V 16MB SPI flash
- CH341A SPI programmer + SOIC-8 clip (3.3V-modded)
- flashrom, Lenovo BIOS Auto-Patcher
- Host machine: `control`, my Fedora workstation, flashrom 1.6.0

## Disclaimer
This was a laptop I bought. Someone with physical access to the chip can work around a firmware password. That is the limit of this project. Full-disk encryption is what protects the data if the machine is lost. I am not describing how to unlock a machine that is not yours.
