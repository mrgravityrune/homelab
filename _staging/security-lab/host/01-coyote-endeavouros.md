# `coyote`: EndeavourOS (Arch-based)

**Status:** Built for the installed OS. One open question about the Nov 3 install is below.

## Verification

- [ ] The laptop you are using is the T470 on EndeavourOS (Arch-based)
- [ ] You are fine with the Nov 3 package list below
- [ ] The desktop line (one sentence) is all you want said about the session

TODO(Marlo): confirm whether the Nov 3 manual install was wiped when you moved to EndeavourOS. These notes say the machine now runs EndeavourOS (Arch-based). They do not claim both installs are still on disk.

## Where the machine came from

I bought the ThinkPad T470 used. It had a BIOS supervisor password set by a previous owner. Removing that password is written up in the homelab repo: [thinkpad-bios-unlock](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md).

## Install history

On Nov 3 I did a manual Arch-style install via the Arch ISO (systemd-boot), before moving to EndeavourOS.

Partitions, described generically: EFI system partition, swap, root, and home, on the NVMe drive. I am not publishing device paths. In the chroot I installed the bootloader with `bootctl install`.

Packages I installed for this Kaby Lake machine:

```text
intel-ucode mesa vulkan-intel intel-media-driver linux-firmware sof-firmware alsa-ucm-conf networkmanager iwd fwupd tlp
```

On Nov 4 I wrote an EndeavourOS ISO to a USB stick with `dd`. That attempt failed twice for shell reasons. See [incident 09](../troubleshooting/incident-09-dd-usb.md).

The installed system now is **EndeavourOS (Arch-based)**.

The manual install's boot problems are [incident 06](../troubleshooting/incident-06-install-would-not-boot.md). DNS on that fresh install is [incident 07](../troubleshooting/incident-07-wifi-no-dns.md).

## Desktop

The session is a tiling Wayland desktop (niri).

## Firewall

**Status:** Planned.

I plan to run ufw on the host. ufw would not block outbound scans. It would limit inbound connections. The rules are not applied. See the homelab [ufw notes](https://github.com/mrgravityrune/homelab/blob/main/examples/ufw-notes.md) for the shape, including the warning about enabling ufw before the allow rules exist.

## Related

- [Remote access](02-remote-access.md)
- [Kali VM](03-kvm-kali-vm.md)
