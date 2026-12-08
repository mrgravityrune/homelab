# Rebuild plan

**Status:** Planned. I chose this on Oct 27. I wanted to rebuild the media server by hand, and keep it in git, instead of copying the current configs. The point is that I can explain every step and do it again.

I have not done this rebuild. The checkbox in my notes for "new server rebuilt, checks passed, repo published" is still empty.

## Verification

There is nothing to tick until the work starts.

- [ ] Phase 1 done
- [ ] Data disk mounts by UUID with `nofail`
- [ ] Each service was brought up on its own and committed
- [ ] A backup was restored on purpose, not only copied

## Phases

1. Install Ubuntu Server LTS or Debian. SSH is key-only (`PasswordAuthentication no`, `PermitRootLogin no`). ufw defaults to deny incoming, allows SSH from the LAN, and unattended-upgrades is on.
2. Mount the data drive by UUID in `/etc/fstab` with `nofail`. Test with `mount -a` before relying on it.
3. Install Docker Engine and Compose from Docker's apt repository. A GPU stack only if that machine has a GPU. The current `jackal` rebuild target should not assume the workstation's RTX 2060 Super is inside the server.
4. Bring services up one at a time: `docker compose up -d <name>`, then `docker compose logs -f`, until that service is healthy. Commit after each one. `.env` stays in `.gitignore`.
5. Tailscale and Samba. ufw allows them from the LAN only.
6. Check from another host: `docker compose ps`, and `nslookup example.com <DNS_PRIMARY_IP>`.
7. A nightly backup script, and an actual test restore. Copying files into `/data/backups` is not the same as knowing they restore.

The current nightly copy is **Built (details unconfirmed)**. Step 7's restore is the part that is still planned. See [the media server page](04-media-server-jackal.md).

## Stretch goals

Still planned, after the seven steps:

- An Ansible playbook.
- Monitoring, Uptime Kuma first, then Prometheus and Grafana if the first one is not enough.
- Caddy or Traefik, with HTTPS, reached over Tailscale.
- VLANs. See the [switch page](07-managed-switch-hp1810.md).

## Repo shape I would use

```text
compose/
scripts/
ansible/
.env.example
```

`.env` is gitignored. `.env.example` has placeholders only, like [examples/env.example](../examples/env.example).

## A paper alternative

**Status:** Planned. I talked through recreating the server in a VirtualBox VM so I could write the steps without touching `jackal`. I have no evidence that VM exists. I am not counting it as built.

## What this plan does not include

I am not writing up a second NAS, a rack, or faster-than-gigabit cards here. Those ideas are not this project.

## Related

- [Roadmap](10-roadmap.md)
- [Network and DNS](02-network-and-dns.md) for the golden rule: same IP, same account name, so bookmarks survive.
