# `coyote`: EndeavourOS (Arch-based)

**Status:** Built. Read on the machine Dec 7 2026.

## Verification

- [ ] The Dec 7 readings below still match the laptop

## Hardware (Dec 7 2026)

- 4 CPU threads
- 7.5 GiB RAM
- 232 GB NVMe root, 16% used
- Kaby Lake, Intel HD 620, Intel 8265 Wi-Fi
- Running kernel: 6.18 LTS

## Where the machine came from

I bought the ThinkPad T470 used. It had a BIOS supervisor password set by a previous owner. Removing that password is written up in the homelab repo: [thinkpad-bios-unlock](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md).

## Install history

On Nov 3 I did a manual Arch-style install via the Arch ISO (systemd-boot). That install was wiped.

On Nov 4 2026 I installed EndeavourOS fresh. `pacman.log` on the machine starts 2026-11-04, which is how the fresh install is dated. Writing that ISO to a USB stick failed twice for shell reasons. See [incident 09](../troubleshooting/incident-09-dd-usb.md).

The installed system is **EndeavourOS (Arch-based)**. On Dec 7 2026 it was running kernel 6.18 LTS.

The Nov 3 boot problems are [incident 06](../troubleshooting/incident-06-install-would-not-boot.md). DNS on that wiped install is [incident 07](../troubleshooting/incident-07-wifi-no-dns.md). Those notes are history. They are not the current disk.

Partitions on the wiped install, described generically: EFI system partition, swap, root, and home, on the NVMe drive. I am not publishing device paths. In the chroot I installed the bootloader with `bootctl install`.

Packages from that wiped install, for this Kaby Lake machine:

```text
intel-ucode mesa vulkan-intel intel-media-driver linux-firmware sof-firmware alsa-ucm-conf networkmanager iwd fwupd tlp
```

## Desktop

The session is a tiling Wayland desktop (niri).

## Firewall

**Status:** Planned.

I plan to run ufw on the host. ufw would not block outbound scans. It would limit inbound connections. The rules are not applied. See the homelab [ufw notes](https://github.com/mrgravityrune/homelab/blob/main/examples/ufw-notes.md) for the shape, including the warning about enabling ufw before the allow rules exist.

## Related

- [Remote access](02-remote-access.md)
- [Kali VM](03-kvm-kali-vm.md)
