# Security hardening

**Status:** mixed. The bullets under "In place" are what I am willing to call Built, with the checks that still need a look. The firewall commands further down are Planned.

## Verification

- [ ] Plex remote access is off
- [ ] `jackal` SSH is key-only and fail2ban is running
- [ ] Controlled Folder Access is still on for the Windows habits I kept
- [ ] AdGuard is what clients use for DNS
- [ ] Compose ports that should be LAN-only are bound to `<MEDIA_SERVER_IP>` or `127.0.0.1`
- [ ] `.env` is not in git
- [ ] Router port-forward list is empty (not checked yet)
- [ ] ufw default-deny is applied (this box should stay empty until you do it)

TODO(Marlo): confirm in the router UI that there are no port forwards. I have not marked that check done.

TODO(Marlo): paste `ss -tlnp` from `jackal`.

## In place

- Lab services are not supposed to depend on a router port forward. Verification was advised. See the TODO above. Turning UPnP off on the router was advice. **Status for the router items: Planned / not confirmed.**
- SSH to `jackal` is key-only. fail2ban is running.
- Remote access uses Tailscale. See [remote access](03-remote-access-tailscale.md).
- Plex remote access is off.
- On the Windows install, Controlled Folder Access stayed on. I allow an application instead of turning the control off.
- AdGuard Home filters DNS. Primary on `hyena`, backup on `jackal`.
- Container ports are bound to the LAN address. See the lesson below.
- Secrets live in `.env` and in `*.cred` files. Both are gitignored.

## What I learned about Docker and ufw

This is a lesson from Oct 27 and Oct 30, not a separate outage write-up.

Docker publishes ports with its own iptables rules. Those rules bypass ufw. A container can be reachable on an interface even when ufw looks closed.

What I do about it: bind the published port to a specific address, for example `-p <MEDIA_SERVER_IP>:3000:3000` or `127.0.0.1`, and check with `ss -tlnp`.

The illustrative compose file calls this out: [examples/compose.example.yml](../examples/compose.example.yml).

## Planned firewall rules

**Status: Planned.** I was given these commands between Nov 7 and Nov 9. I am not saying they are enabled.

Fedora on `control` already uses firewalld because that is the default. A written policy for it is still planned.

ufw on the Ubuntu and Debian hosts, before anyone runs `ufw enable`:

```bash
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp   # SSH only, over the tailnet
sudo ufw allow 41641/udp                                   # direct Tailscale connections
# add these BEFORE `ufw enable` or you lock yourself out of remote SSH
```

The same block, with the warning repeated, is in [examples/ufw-notes.md](../examples/ufw-notes.md).

Also planned, not done:

- OPNsense at the edge. See the [roadmap](10-roadmap.md).
- Tailscale ACLs, so a signed-in device is not automatically a path to the whole LAN.
- UPnP off on the router, after I confirm the current setting.
- Move any leftover plain-text secret into `.env`.

## Related

- [Incident 03, fail2ban](../troubleshooting/incident-03-fail2ban-ssh.md)
- [Rebuild plan](09-rebuild-plan.md)
