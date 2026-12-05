# Homelab

A small home network I built from scratch in 2026 to learn Linux administration, DNS, remote access and network security.

I started in October 2026. I am self-taught. I do not have a degree, a professional IT job, or a certification. I want an entry-level remote help desk or IT support role. This repository is the lab record: what is running, what is unfinished, and what is only a plan.

Notes drafted with AI assistance from my own build logs; commands and configs are mine and sanitised.

TODO(Marlo): delete the sentence above if you do not want that disclosure on the public page.

## Status tags

I use these words as written. A Planned item is not running.

| Tag | Meaning |
|---|---|
| Built | I did this. |
| Built (details unconfirmed) | I treat it as done, and I do not have a saved command output for it. |
| In progress | Started, not finished. |
| Planned | Designed or discussed only. Not running. |

## Hosts

| Role | Hostname | What it is | OS | Status |
|---|---|---|---|---|
| dns-primary | `hyena` | Old laptop, headless, lid closed, case removed. No built-in Ethernet. Wi-Fi, plus a USB Ethernet adapter. | Debian | Built |
| media-server | `jackal` | Small desktop. Intel i7-4770, 8 threads, about 14 GB RAM, about 114 GB system volume (LVM), 2 TB USB drive at `/data`. | Ubuntu | Built |
| workstation | `control` | Daily PC. MSI B560M PRO-VDH WIFI, Intel CPU (my migration notes say i5-11400F), about 31 GB RAM, NVIDIA RTX 2060 Super. Windows 11 Pro until Oct 28 2026, then Fedora on the same hardware. | Fedora | Built |
| pentest-laptop | `coyote` | ThinkPad T470. Kaby Lake, Intel HD 620, Intel 8265 Wi-Fi. | EndeavourOS (Arch-based), Kali VM under KVM | In progress |
| managed switch | — | HP 1810-24G (J9803A). 24 gigabit ports and 2 SFP, web-managed. | Firmware PL.1.5 | Built |

Hostnames are lab nicknames. I do not publish Linux account names.

TODO(Marlo): confirm you are fine publishing the hostname `control`. The account name stays out of this repo.

TODO(Marlo): hyena's CPU, RAM, and disk were never written down. Add the output of `nproc`, `free -h`, and `df -h /` on the [hosts page](docs/01-overview-and-hosts.md).

Coyote's notes are in [`_staging/security-lab/`](_staging/security-lab/README.md) until that repository exists. The intended public URL is <https://github.com/mrgravityrune/security-lab>.

TODO(Marlo): create the public `security-lab` repo, push the staged tree, point this link at it, and delete `_staging/`.

## Network

```mermaid
flowchart TB
  isp["ISP gateway / router"]
  sw["HP 1810-24G switch"]
  jackal["jackal - media-server"]
  control["control - workstation"]
  hyena["hyena - dns-primary"]
  coyote["coyote - pentest laptop"]
  phones["phones via Tailscale"]
  opnsense["OPNsense - planned"]
  vlan["lab VLAN - planned"]
  wazuh["Wazuh - planned"]

  isp --> sw
  sw --> jackal
  sw --> control
  isp -. "Wi-Fi" .-> hyena
  isp -. "Wi-Fi" .-> coyote
  control -. "direct cable, tested, not permanent" .-> hyena
  phones --> jackal
  phones --> hyena
  opnsense -.-> isp
  vlan -.-> sw
  vlan -.-> coyote
  wazuh -.-> jackal
```

Wired links are solid. Wi-Fi and the direct cable are dotted. OPNsense, the lab VLAN, and Wazuh are dotted and labeled planned. They are not built. The direct cable between `control` and `hyena` was tested on Oct 25 and was unplugged by Oct 28.

Phones are meant to reach home through Tailscale subnet routes on `jackal` and `hyena`. Those route details are unconfirmed. I have not confirmed that the router has no port forwards. See [remote access](docs/03-remote-access-tailscale.md).

## What is built

- AdGuard Home on `hyena` is primary LAN DNS. The web UI is on port 80.
- A second AdGuard Home on `jackal` is backup DNS. It is a container with host networking so it can listen on port 53.
- Tailscale on the servers, the workstation, and my phone. Family members use it to reach the media and music servers from their phones (details unconfirmed). Plex remote access stays off.
- Docker Compose on `jackal` from `~/mediaserver`. Named services are on the [media-server page](docs/04-media-server-jackal.md). I am not publishing a container count.
- Samba on `jackal`. SSH key-only login and fail2ban on `jackal`.
- Nightly backups of the compose project and configs to `/data/backups` (details unconfirmed). A restore test is planned, not done.
- Workstation cleanup on Windows, then a move to Fedora on Oct 28 2026.
- HP 1810-24G factory-reset, password set, one uplink to the router. VLANs are not configured.
- Supervisor-password removal on the ThinkPad, written up in [thinkpad-bios-unlock/](thinkpad-bios-unlock/README.md).
- Security+ SY0-701 practice questions and acronym flashcards from Oct 29 to Nov 2 2026. I do not hold Security+, Network+, or any other certification. I have no exam date.

## In progress

- Kali VM on `coyote` under KVM/libvirt. I have confirmed the VM. It uses libvirt's default NAT network, which is not an isolated lab. The network-start problem in the security-lab notes is not confirmed fixed.

## Planned

- Rebuild the media server by hand, in git, so I can explain every step.
- A real restore of the nightly backups.
- Host firewall rules (ufw default-deny, and a written firewalld policy on Fedora). Fedora already runs firewalld as the default firewall. I have not finished a ruleset.
- Tailscale ACLs, a lab VLAN, port mirroring, and OPNsense.
- Monitoring, starting with Uptime Kuma, then Ansible for the rebuild.
- Wazuh, after a machine is chosen. An earlier template of this README listed Wazuh as a service on `jackal`. That was wrong. It is not installed. See [the feasibility note](docs/11-wazuh-feasibility.md).

## Pages

| Page | What it covers |
|---|---|
| [Hosts](docs/01-overview-and-hosts.md) | Hardware, OS, and how I reach each machine |
| [Network and DNS](docs/02-network-and-dns.md) | Addressing, AdGuard, the direct cable |
| [Tailscale](docs/03-remote-access-tailscale.md) | Remote access without open ports |
| [Media server](docs/04-media-server-jackal.md) | Services on `jackal`, and backups |
| [Files and SSH](docs/05-file-sharing-and-ssh.md) | Samba, SSH keys, Wake-on-LAN |
| [Workstation](docs/06-workstation-windows-to-fedora.md) | Windows cleanup, then Fedora |
| [Switch](docs/07-managed-switch-hp1810.md) | HP 1810-24G setup and the old firmware |
| [Hardening](docs/08-security-hardening.md) | Controls in place, and firewall rules not applied yet |
| [Rebuild plan](docs/09-rebuild-plan.md) | Planned hand rebuild |
| [Roadmap](docs/10-roadmap.md) | Later work, all unchecked |
| [Wazuh note](docs/11-wazuh-feasibility.md) | Planned. Not installed |
| [Troubleshooting](troubleshooting/README.md) | Incidents |
| [Examples](examples/compose.example.yml) | Sanitised snippets |
| [BIOS unlock](thinkpad-bios-unlock/README.md) | T470 supervisor password removal |
| [Pentest laptop (staged)](_staging/security-lab/README.md) | Draft of the `security-lab` repo |

## Security note

I do not publish real home-LAN addresses, tailnet names, MAC addresses, account names, keys, or passwords. Placeholders look like `<LAN_SUBNET>`. The numeric addresses that do appear are HP's factory default `192.168.2.10`, a temporary address on that same factory subnet, a wrong guess and a typo from switch setup, Quad9's public resolvers in the rebuild plan (`9.9.9.9` and `149.112.112.112`), and localhost `127.0.0.1`.

Lab nicknames (`hyena`, `jackal`, `control`, `coyote`) are the only hostnames in this repo.
