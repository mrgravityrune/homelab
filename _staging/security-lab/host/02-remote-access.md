# Remote access on `coyote`

**Status:** Built (details unconfirmed).

## Verification

- [ ] `sshd` is enabled and starts on boot
- [ ] Tailscale is up on the laptop
- [ ] You can open an SSH session from Termius on your phone
- [ ] ufw is still not enabled, or if it is, the allow rules were added first

## What I set up

I enabled `sshd` and Tailscale on the laptop, and I use Termius on my phone. I do not publish the tailnet name or any address.

ufw rules, if I turn the firewall on, have to be added before `ufw enable`. Otherwise I lock out SSH. **Status of those rules: Planned.** The command block is in the homelab repo: [examples/ufw-notes.md](https://github.com/mrgravityrune/homelab/blob/main/examples/ufw-notes.md).

TODO(Marlo): confirm `systemctl status sshd` and `tailscale status` on the laptop. Paste nothing that contains an address or a tailnet name.

## Related

- Homelab remote-access page: [docs/03-remote-access-tailscale.md](https://github.com/mrgravityrune/homelab/blob/main/docs/03-remote-access-tailscale.md)
- [Kali VM](03-kvm-kali-vm.md)
