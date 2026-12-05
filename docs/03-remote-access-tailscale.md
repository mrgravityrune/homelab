# Remote access with Tailscale

**Status:** Tailscale is in use (Built). Subnet-route details are Built (details unconfirmed). ACLs are Planned. An exit node is not how I reach home services.

## Verification

- [ ] No lab service depends on a router port forward
- [ ] Plex remote access is off
- [ ] `jackal` advertises `<LAN_SUBNET>` and the route is approved in the admin console
- [ ] Devices that stay on the LAN do not accept subnet routes
- [ ] Phones, which leave the house, do accept them
- [ ] 2FA is on for the Tailscale account

TODO(Marlo): confirm 2FA is enabled on the Tailscale account. I am not marking it done.

TODO(Marlo): confirm whether `hyena` is still advertising a subnet route and an exit node.

## Why Tailscale

I do not want lab services published on the router. Family members reach the music and media servers from their phones by joining the tailnet. Plex's own remote-access setting stays off.

I am not putting tailnet names, device lists, or tailnet addresses in this repo. A machine's tailnet address is `<TAILNET_IP>` if I need to refer to one.

## Subnet routes

**Status:** Built (details unconfirmed).

An app bound to the LAN address answers on the LAN. It does not answer on the machine's tailnet address. That is why a subnet route exists. Off-LAN devices reach `<MEDIA_SERVER_IP>` through a node that advertises the LAN.

`jackal` is the node I configured for this on Oct 27. The commands I used:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale set --advertise-routes=<LAN_SUBNET>/24
# then approve the route in the Tailscale admin console
```

The same notes are in [examples/tailscale-subnet-router.md](../examples/tailscale-subnet-router.md).

`hyena` is also recorded as a subnet router and an exit node, with Tailscale SSH on. **Status: Built (details unconfirmed).** TODO(Marlo): confirm what `hyena` advertises today.

Linux clients need `--accept-routes` when they are away from the LAN and should use the advertisement. Devices that are already on the LAN should leave it off. I learned that the hard way. See [incident 02](../troubleshooting/incident-02-tailscale-routes.md).

On the workstation, accept-subnet-routes stays off on purpose.

## Exit node

An exit node is not required to open a home service. With Tailscale I reach a service by its tailnet name, or by the LAN address through the subnet route.

An exit node would send all internet traffic through the home connection. I do not use one for this. The `hyena` exit-node setting, if it is still on, is a leftover I need to confirm. It is not the path I use to play music or open the dashboard.

## What a signed-in device can reach

Any device on the tailnet can reach the whole advertised LAN. That is the trade-off. The account should have 2FA. Tightening that with Tailscale ACLs is **Planned**.

## Other access

Remote Desktop goes over Tailscale only. I do not port-forward RDP.

SSH from my phone uses Termius. I was setting that up on Oct 31. On `coyote`, sshd and Tailscale are **Built (details unconfirmed)**. See the staged [security-lab notes](../_staging/security-lab/host/02-remote-access.md).

Taildrop can move a file between my own devices on the tailnet. I do not have a routine written down for it.

TODO(Marlo): confirm in the router UI that no port forwards exist. The design says there are none. I have not marked that check done. UPnP off on the router was advice, not a confirmed change. See [hardening](08-security-hardening.md).

## Related

- [Incident 02](../troubleshooting/incident-02-tailscale-routes.md)
- [Hardening](08-security-hardening.md)
