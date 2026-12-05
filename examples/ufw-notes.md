# ufw notes

**Status:** Planned. These commands were written down Nov 7 to Nov 9. I am not saying ufw is enabled with this policy.

`jackal` has ufw installed. That is not the same as a finished default-deny ruleset.

Fedora on `control` uses firewalld, the distribution default. A written firewalld policy is also Planned. These ufw lines do not apply to Fedora.

Add the allows before `ufw enable`. If you enable default-deny first, remote SSH stops.

```bash
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp   # SSH only, over the tailnet
sudo ufw allow 41641/udp                                   # direct Tailscale connections
# add these BEFORE `ufw enable` or you lock yourself out of remote SSH
```

Docker can still publish around ufw. Bind container ports to `<MEDIA_SERVER_IP>` or `127.0.0.1` and check `ss -tlnp`. See [docs/08-security-hardening.md](../docs/08-security-hardening.md).

TODO(Marlo): when you apply this, paste `sudo ufw status verbose` with addresses removed.
