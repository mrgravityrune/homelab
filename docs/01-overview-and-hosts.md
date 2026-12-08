# Hosts

**Status:** Built, except where a line says otherwise.

What I want from the lab: practice Linux administration, DNS filtering, remote access that does not open the router, backups, and basic network security.

## Verification

Tick these after you check them yourself. The tags in the sections are the evidence level of this draft.

- [ ] `hyena` is headless Debian, lid closed, AdGuard Home on port 80, Wi-Fi plus a USB Ethernet adapter
- [ ] `jackal` matches the hardware and services on this page
- [ ] `control` is the Fedora workstation, migrated Oct 28 2026
- [ ] `coyote` is the ThinkPad on EndeavourOS (Arch-based) with a Kali VM
- [ ] The SSH and remote-desktop notes match how you actually log in

TODO(Marlo): add hyena's CPU, RAM, and disk. They were never written down. On hyena: `nproc && free -h && df -h /`.

The workstation hostname in this repo is `control`. Linux account names are not published.

## dns-primary / `hyena`

**Status:** Built.

An old Debian laptop. The case is off, the lid stays closed, and it is meant to stay on. It has no built-in Ethernet. The network is Wi-Fi, with a USB Ethernet adapter added.

It runs AdGuard Home as the primary DNS resolver for the LAN. The web UI listens on port 80.

The primary DNS server is on Wi-Fi. That is a weak place for the only resolver, which is why `jackal` runs a second one.

Tailscale on `hyena` is recorded as a subnet router and an exit node, with Tailscale SSH on. **Status: Built (details unconfirmed).** I do not use an exit node to reach home services. See [remote access](03-remote-access-tailscale.md).

A direct Ethernet cable to the workstation was tested on its own subnet. **Status: tested Oct 25, not permanent.** It was unplugged by Oct 28. See [network and DNS](02-network-and-dns.md).

I reach it over SSH. Account names are not published.

## media-server / `jackal`

**Status:** Built.

A small Ubuntu desktop, micro-ATX.

| Item | What I recorded |
|---|---|
| CPU | Intel i7-4770, 8 threads |
| RAM | about 14 GB |
| System disk | about 114 GB, LVM |
| Data disk | 2 TB external USB, mounted at `/data` |
| Desktop | Cinnamon installed alongside the default install |
| Remote desktop | Enabled. SSH is how I usually log in |

The plan for `/data` on a future rebuild is to mount it by UUID with `nofail`, so a missing disk does not stop boot. Today the notes only record the path `/data`.

TODO(Marlo): run `findmnt /data` on jackal and record whether the current mount is by UUID.

Apps that run in Docker come from a Compose project in `~/mediaserver`. Plex itself is a normal system service, not a container. The service list, the read-only music mount, and backups are on the [media-server page](04-media-server-jackal.md).

SSH is key-only. fail2ban is running. ufw is present. A default-deny ruleset is **Planned**, not something I am claiming is finished. See [hardening](08-security-hardening.md).

The NVIDIA RTX 2060 Super is in the workstation, not in this machine.

## workstation / `control`

**Status:** Built.

This is the main PC. On Oct 28 2026 I installed Fedora Workstation on it. Before that it ran Windows 11 Pro on the same hardware.

| Item | What I recorded |
|---|---|
| Board | MSI B560M PRO-VDH WIFI |
| CPU | Intel. My migration notes list an i5-11400F |
| RAM | about 31 GB |
| GPU | NVIDIA RTX 2060 Super |
| Disks | NVMe and SATA. The old Windows drive is still installed and visible from Fedora |

How I reach it: local login, SSH from my other machines, and (on the Windows install) Remote Desktop from my phone over Tailscale. Fedora's firewall is firewalld, which is the distribution default. I have not written a custom policy for it.

DNS on this PC points at `hyena` first and `jackal` second. The move from Windows is written up in [workstation](06-workstation-windows-to-fedora.md).

## pentest-laptop / `coyote`

**Status:** In progress for the lab VM. The OS install is Built.

A used ThinkPad T470. CPU generation is Kaby Lake, graphics are Intel HD 620, Wi-Fi is an Intel 8265. Checked Dec 7 2026: 4 CPU threads, 7.5 GiB RAM, 232 GB NVMe root with 16% used, running kernel 6.18 LTS.

The installed system is EndeavourOS (Arch-based). On Nov 3 I did a manual Arch-style install from the Arch ISO, with systemd-boot. That install was wiped. `pacman.log` starts 2026-11-04, so EndeavourOS was installed fresh that day. The note is in [security-lab](../_staging/security-lab/host/01-coyote-endeavouros.md).

The supervisor-password removal is [in this repo](../thinkpad-bios-unlock/README.md). The rest of the laptop notes are in [`../_staging/security-lab/`](../_staging/security-lab/README.md) until that tree is on <https://github.com/mrgravityrune/security-lab>.

`sshd`, `tailscaled`, and `libvirtd` were active on Dec 7. **Status: Built.** The Kali VM is defined as `KALI` and was shut off. libvirt's `default` NAT network was active and set to autostart.

## Managed switch

**Status:** Built for basic setup. VLANs are Planned.

HP 1810-24G (J9803A), firmware PL.1.5. One uplink to the router. Write-up: [managed switch](07-managed-switch-hp1810.md).

## Related

- [Network and DNS](02-network-and-dns.md)
- [Hardening](08-security-hardening.md)
- [Roadmap](10-roadmap.md)
