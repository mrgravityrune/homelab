# Hi, I'm Marlo

Self-taught IT / help desk candidate in Eugene, OR. I build and break (my own) networks to learn.

Everything here is from personal projects, documented as I go. I do not have a degree, a certification, or professional IT experience. I am looking for entry-level remote IT support / help desk roles.

Notes drafted with AI assistance from my own build logs; commands and configs are mine and sanitised.

TODO(Marlo): delete the sentence above if you do not want that disclosure on your profile.

## What I'm doing now

- Running a home lab since October 2026: DNS filtering with a backup resolver, remote access with Tailscale, Docker Compose services, and a managed switch.
- Building a pentest laptop on EndeavourOS (Arch-based), with a Kali VM under KVM. The isolated lab network is still a plan.
- Studying networking and security fundamentals toward Network+ and Security+. No certifications yet. No exam date.

## Featured repos

| Repo | What it is |
|---|---|
| [homelab](https://github.com/mrgravityrune/homelab) | The home network: DNS, Tailscale, the media server, the switch, and the mistakes. |
| [security-lab](https://github.com/mrgravityrune/security-lab) | The ThinkPad, the Kali VM, and a study plan that is not checked off. |

TODO(Marlo): the security-lab link works after that public repo exists. The files are staged in homelab under `_staging/security-lab/` until then.

## Write-ups

- [DNS stopped for the whole house](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-01-dns-bootstrap.md) because bootstrap DNS depended on a VPN.
- [The workstation lost the LAN](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-02-tailscale-routes.md) after it accepted a Tailscale subnet route it did not need.
- [The switch web page was the wrong device](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-05-hp1810-unreachable.md) until I used HP's factory address.

## Skills

Each line is something I have done at home, or study I can point at. Planned tools are not listed.

| Skill | Evidence |
|---|---|
| DNS filtering and resilience | AdGuard Home as primary, plus a backup resolver. I traced a bootstrap-DNS outage. Details of the checks are thin. [Incident 01](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-01-dns-bootstrap.md). Built. |
| Remote access without open ports | Tailscale subnet routing. No port-forward design for lab services. Accept-routes conflict found and turned off on LAN devices. Built. |
| Linux administration | Ubuntu, Debian, Fedora, and EndeavourOS (Arch-based). systemd, fstab, SSH key login, fail2ban, Samba. Built. Docker Compose for services I run. Built. I do not publish a container count. |
| Network hardware | Factory-reset, locked down, and deployed a used HP managed switch. Looked up an old firmware CVE and decided to keep it on the LAN. Built. |
| Windows administration | Disk-space recovery, Defender Controlled Folder Access left on, Wake-on-LAN, and setup for a family member who is not technical. Built. |
| Troubleshooting | Separate DNS from connectivity. Read logs and boot entries. Check the vendor's document instead of guessing. Incidents 04 through 08. Built. |
| Virtualisation | KVM/libvirt, NAT versus a Wi-Fi bridge, USB passthrough. The VM exists. The end state of the network is unconfirmed. Built (details unconfirmed). |
| Firmware hygiene | Three matching chip reads, keep the original, recover from a failed flash. [T470 write-up](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md). Built. |
| Documentation | Git, `.gitignore` for secrets, sanitised config examples. Built. |
| Security concepts (study, not a job) | Defence in depth, least privilege (read-only mounts), segmentation (VLANs are planned), and a written scope rule for testing. Security+ study in progress. No certifications. |

## Looking for

Entry-level remote IT support / help desk roles.

## Contact

GitHub: [mrgravityrune](https://github.com/mrgravityrune)
