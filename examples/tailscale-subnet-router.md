# Tailscale subnet router

**Status:** Built (details unconfirmed) for the commands below on `jackal`. Accept-routes on LAN devices stays off. ACLs are Planned.

Longer write-up: [docs/03-remote-access-tailscale.md](../docs/03-remote-access-tailscale.md).

An app bound to `<MEDIA_SERVER_IP>` does not answer on the tailnet address `<TAILNET_IP>`. The subnet route is how a phone off the LAN still opens that app.

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale set --advertise-routes=<LAN_SUBNET>/24
# approve the route in the Tailscale admin console before it does anything
```

On a Linux client that is away from home:

```bash
sudo tailscale set --accept-routes
```

On a machine that is already on the LAN, leave accept-routes off. Accepting the route sent local traffic into Tailscale. See [incident 02](../troubleshooting/incident-02-tailscale-routes.md).

`hyena` is recorded as a subnet router and an exit node. **Status: Built (details unconfirmed).** I do not use an exit node to reach home services. An exit node would send all internet traffic through the house. Route approval in the admin console is part of that unconfirmed detail. Tailnet names and device lists stay out of this repo.
