# Troubleshooting

Each incident is symptom, diagnosis, root cause, fix, and lesson. Where a step was not written down, the incident says so instead of inventing it.

Dates are 2026.

| ID | Date | Status | Symptom | Write-up |
|---|---|---|---|---|
| 01 | about Oct 24 to 26 | Built | DNS failed for the whole house | [DNS bootstrap](incident-01-dns-bootstrap.md) |
| 02 | about Oct 25 to 27 | Built | Workstation lost the LAN while a VPN client was up | [Tailscale routes](incident-02-tailscale-routes.md) |
| 03 | Oct 26 | Built | SSH to the server refused | [fail2ban](incident-03-fail2ban-ssh.md) |
| 04 | Oct 28 | Built (mount unconfirmed) | Fedora could not mount the Samba share | [Samba / CIFS](incident-04-samba-cifs.md) |
| 05 | Nov 6 to 7 | Built | Switch web page would not open | [HP 1810](incident-05-hp1810-unreachable.md) |
| 06 | Nov 3 | Built | Manual install would not boot | [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-06-install-would-not-boot.md) |
| 07 | Nov 3 | Built | Wi-Fi up, names did not resolve | [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-07-wifi-no-dns.md) |
| 08 | Nov 7 | Resolved Dec 7 | libvirt NAT network would not start | [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-08-libvirt-nat.md) |
| 09 | Nov 4 | Built | `dd` of the install USB failed twice | [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-09-dd-usb.md) |
| 10 | Dec 7 | Resolved | `tailscaled` crash loop, no backend | [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-10-tailscaled-no-backend.md) |

Incidents 06 to 10 are in [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/README.md).

## Firmware incidents

These are already written in [thinkpad-bios-unlock/](../thinkpad-bios-unlock/README.md). I am not copying them.

| What happened | Where |
|---|---|
| USB programmer not enumerating | [Dump](../thinkpad-bios-unlock/02-bios-dump.md) |
| Clip reversed, "no EEPROM found" | [Dump](../thinkpad-bios-unlock/02-bios-dump.md) |
| `-r` typed instead of `-w` | [First patch](../thinkpad-bios-unlock/03-patch-signature-mismatch.md) |
| Missing Qt library reported as a corrupt file | [First patch](../thinkpad-bios-unlock/03-patch-signature-mismatch.md) |
| Boot Guard signature failure, 8 fast beeps | [First patch](../thinkpad-bios-unlock/03-patch-signature-mismatch.md) |
| `LIBUSB_TRANSFER_OVERFLOW` during a write | [Inject](../thinkpad-bios-unlock/05-patch-inject.md) |
| "Bad CRC of security block" after restore | [Restore](../thinkpad-bios-unlock/06-restore-confirm.md) |

## Lessons

A short consolidation is in [lessons.md](lessons.md).
