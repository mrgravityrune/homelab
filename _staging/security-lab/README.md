# Security lab

Notes on my pentest laptop, the lab network I have not built yet, and a study plan I have not started checking off.

The host is a ThinkPad T470 I call `coyote`. It runs EndeavourOS (Arch-based). A Kali virtual machine runs under KVM. The study plan is a plan. I do not have findings, reports, or completed rooms to show.

I only test systems I own or have written permission to test. The full rule is [SCOPE-AND-LEGALITY.md](SCOPE-AND-LEGALITY.md).

Notes drafted with AI assistance from my own build logs; commands and configs are mine and sanitised.

TODO(Marlo): delete the sentence above if you do not want that disclosure on the public page.

## Status

| Piece | Status |
|---|---|
| EndeavourOS (Arch-based) on the T470 | Built |
| Manual Arch-style install on Nov 3, before EndeavourOS | Built (history). TODO(Marlo): confirm whether that install was wiped |
| sshd and Tailscale on the laptop | Built (details unconfirmed) |
| Kali VM under KVM | In progress / Built (details unconfirmed). I have confirmed the VM exists |
| libvirt `default` NAT network | Fix recommended Nov 7. End result not confirmed |
| Isolated lab network for targets | Planned |
| Study plan, rooms, and reports | Planned. Nothing is checked off |
| Certifications | None. Security+ SY0-701 is what I am studying toward. No exam date |

## Hardware

ThinkPad T470 (`coyote`):

- Kaby Lake
- Intel HD 620 graphics
- Intel 8265 Wi-Fi and Bluetooth
- Host OS: EndeavourOS (Arch-based)
- Hypervisor: KVM, libvirt, virt-manager
- Guest: Kali

The supervisor password that was set by a previous owner is documented in the homelab repo: [ThinkPad BIOS unlock](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md).

## Pages

| Page | Status |
|---|---|
| [Scope](SCOPE-AND-LEGALITY.md) | The rule I follow |
| [Host install](host/01-coyote-endeavouros.md) | EndeavourOS (Arch-based) |
| [Remote access](host/02-remote-access.md) | sshd and Tailscale |
| [Kali VM](host/03-kvm-kali-vm.md) | KVM, NAT, USB Wi-Fi |
| [Isolated lab](lab-network/isolated-lab-design.md) | Planned |
| [Targets](lab-network/targets.md) | Planned |
| [Study plan](study-plan/README.md) | Planned |
| [Progress](study-plan/progress.md) | All unchecked |
| [Notes](notes/README.md) | Only lessons I have already hit |
| [Troubleshooting](troubleshooting/) | Install and libvirt incidents |

Home network context lives in [mrgravityrune/homelab](https://github.com/mrgravityrune/homelab).

## Security note

No real addresses, keys, account names, or tailnet names. I do not publish scan output, because I do not have any to publish.
