# Isolated lab design

**Status:** Planned. This network does not exist.

The Kali VM on `coyote` uses libvirt's default NAT network. That is a different thing. NAT can reach the internet. See [the VM page](../host/03-kvm-kali-vm.md).

## What I want

- The attacker VM and the target VMs sit on an internal or host-only network.
- That network is not bridged to the home LAN.
- Target VMs do not use NAT.
- Target VMs never touch the real LAN or the media server.
- I take a clean snapshot before I change a target, and I revert to it.

Later, a dedicated VLAN on the HP 1810-24G, with OPNsense. The reason I was given: scans from `coyote` would otherwise hit family phones, the TV, and the server. Those devices are not targets.

None of the VLAN work is done. The switch write-up is in the homelab repo: [HP 1810](https://github.com/mrgravityrune/homelab/blob/main/docs/07-managed-switch-hp1810.md).

## Verification

- [ ] Still planned
- [ ] No target VM is running on the home LAN

## Related

- [Targets](targets.md)
- [Scope](../SCOPE-AND-LEGALITY.md)
