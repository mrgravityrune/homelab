# Kali VM on KVM

**Status:** In progress / Built (details unconfirmed).

I have a Kali virtual machine on `coyote`. I have not confirmed that libvirt's default network stayed up after the fix in [incident 08](../troubleshooting/incident-08-libvirt-nat.md).

The VM uses NAT. It is not an isolated lab. A network with no path to my house is [planned](../lab-network/isolated-lab-design.md) and is not built.

## Verification

- [ ] `libvirtd` is running
- [ ] Your user is in the `libvirt` group
- [ ] `virsh net-start default` succeeds and the network is marked autostart
- [ ] The Kali VM boots
- [ ] The USB Wi-Fi adapter is visible inside the guest
- [ ] You have only used it on your own network

TODO(Marlo): confirm the NAT network started and the VM boots. Add a screenshot of virt-manager with no addresses visible.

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

The first time I started `default`, it failed because firewalld did not have libvirt's zone. See [incident 08](../troubleshooting/incident-08-libvirt-nat.md). The fix was recommended. I have not confirmed the result.

State this plainly: NAT means the VM can reach the internet. It is not isolated from my network either, in the sense that isolation would require an internal or host-only network with no NAT for targets. That design is planned. It is not what this VM uses today.

## USB Wi-Fi adapter

A USB Wi-Fi adapter is passed into the VM: Linksys WUSB600N v1, Ralink RT2870. Linux supports monitor mode on that chipset. I check with `iw list` rather than assuming the mode is available.

In virt-manager: Add Hardware, then USB Host Device.

The rule for that adapter is the same as the rest of this repo. I only touch my own network.

TODO(Marlo): confirm the adapter shows up in the guest, and whether `iw list` shows monitor mode. Do not include a MAC address.

## Snapshots

The practice I want is a clean snapshot before an experiment, so I can revert the VM. I am labeling that as the intended habit. I am not claiming a snapshot library exists yet.

## Related

- [Isolated lab design](../lab-network/isolated-lab-design.md) (Planned)
- [Targets](../lab-network/targets.md) (Planned)
