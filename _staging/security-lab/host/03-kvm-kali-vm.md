# Kali VM on KVM

**Status:** `libvirtd` and the `default` NAT network are Built. Checked Dec 7 2026. The VM is defined and shut off.

`libvirtd` is active. The Kali VM is defined in libvirt as `KALI`. It is currently shut off, and it boots on demand. These notes do not yet record a boot.

The VM uses NAT. It is not an isolated lab. A network with no path to my house is [planned](../lab-network/isolated-lab-design.md) and is not built.

## Verification

- [ ] `libvirtd` is still active
- [ ] `default` is still active and set to autostart
- [ ] `KALI` has booted once, and the date is written down
- [ ] The USB Wi-Fi adapter is visible inside the guest
- [ ] You have only used it on your own network

TODO(Marlo): record one boot of `KALI`. It is defined and shut off. A successful boot is not written down yet.

## Install

On EndeavourOS (Arch-based):

```bash
sudo pacman -S qemu-full libvirt virt-manager dnsmasq
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt <USER>
# log out and back in so the group applies
```

## Network

The VM is on libvirt's `default` NAT network:

```bash
sudo virsh net-start default
sudo virsh net-autostart default
```

I am not bridging the VM to the laptop's Wi-Fi. A Wi-Fi client interface cannot be bridged. The access point drops frames from MAC addresses that did not associate to it. NAT avoids that.

The first time I started `default`, it failed because firewalld did not have libvirt's zone. See [incident 08](../troubleshooting/incident-08-libvirt-nat.md). That incident is resolved. On Dec 7 2026 the `default` NAT network was active and set to autostart.

State this plainly: NAT means the VM can reach the internet. It is not isolated from my network either, in the sense that isolation would require an internal or host-only network with no NAT for targets. That design is planned. It is not what this VM uses today.

## USB Wi-Fi adapter

A USB Wi-Fi adapter is meant to be passed into the VM: Linksys WUSB600N v1, Ralink RT2870. Linux supports monitor mode on that chipset.

In virt-manager: Add Hardware, then USB Host Device.

On Dec 7 2026 the host showed only the built-in `wlan0`. The Ralink USB adapter was not detected. It was likely unplugged, so it was not present in the guest either.

The rule for that adapter is the same as the rest of this repo. I only touch my own network.

TODO(Marlo): when the adapter is plugged in, run `iw dev` in the guest and record whether it appears. Do not include a MAC address.

## Snapshots

The practice I want is a clean snapshot before an experiment, so I can revert the VM. I am labeling that as the intended habit. I am not claiming a snapshot library exists yet.

## Related

- [Isolated lab design](../lab-network/isolated-lab-design.md) (Planned)
- [Targets](../lab-network/targets.md) (Planned)
