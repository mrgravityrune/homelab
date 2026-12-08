# Remote access on `coyote`

**Status:** Built. Checked Dec 7 2026. `sshd` and `tailscaled` are active.

## Verification

- [ ] `sshd` and `tailscaled` are still active
- [ ] You can open an SSH session from Termius on your phone
- [ ] ufw is still not enabled, or if it is, the allow rules were added first

## What is running

SSH and Tailscale are running. I use Termius on my phone. I do not publish tailnet names or addresses.

On Dec 7, `tailscaled` was crash-looping until a reboot. After that reboot SSH still did not answer, so I enabled `sshd`. The node also re-registered under a new MagicDNS name and left a stale entry. Names are not in this repo. See [incident 10](../troubleshooting/incident-10-tailscaled-no-backend.md).

ufw rules, if I turn the firewall on, have to be added before `ufw enable`. Otherwise I lock out SSH. **Status of those rules: Planned.** The command block is in the homelab repo: [examples/ufw-notes.md](https://github.com/mrgravityrune/homelab/blob/main/examples/ufw-notes.md).

## Related

- Homelab remote-access page: [docs/03-remote-access-tailscale.md](https://github.com/mrgravityrune/homelab/blob/main/docs/03-remote-access-tailscale.md)
- [Kali VM](03-kvm-kali-vm.md)
