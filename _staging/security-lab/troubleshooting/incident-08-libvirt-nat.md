# Incident 08: libvirt default network would not start

**Status:** Resolved. Checked Dec 7 2026: `libvirtd` is active, and the `default` NAT network is active and set to autostart.
**Date:** Nov 7 2026. Confirmed Dec 7 2026.
**Where:** `coyote`, EndeavourOS (Arch-based), virt-manager and libvirt.

## Symptom

virt-manager only offered a bridge to the Wi-Fi interface, so the VM had no usable network. Then `virsh net-start default` failed. It could not find the `libvirt` firewalld zone.

## Diagnosis

Bridging a Wi-Fi client does not work. The access point drops frames from MAC addresses that did not associate. I used libvirt's NAT network instead, and I read the error from `virsh`.

## Root cause

firewalld was already running when libvirt was installed, so firewalld had not loaded libvirt's zone. A service-name typo (`firewall` instead of `firewalld`) cost one attempt.

## Fix

```bash
sudo systemctl restart firewalld
sudo systemctl restart libvirtd
sudo virsh net-start default
sudo virsh net-autostart default
```

If that still fails, set `firewall_backend = "nftables"` in `/etc/libvirt/network.conf`.

On Dec 7 2026 the network was up, so this incident is closed. The current state is on the [Kali VM page](../host/03-kvm-kali-vm.md).

## Lesson

How you attach a VM depends on the kind of link the host has. After you install software that adds a firewall zone, restart the firewall daemon.
