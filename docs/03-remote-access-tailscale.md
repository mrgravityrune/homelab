# Remote access with Tailscale

**Status:** Tailscale is in use (Built). Subnet-route details are Built (details unconfirmed). ACLs are Planned. An exit node is not how I reach home services.

## Verification

- [ ] No lab service depends on a router port forward
- [ ] Plex remote access is off
- [ ] `jackal` advertises `<LAN_SUBNET>` and the route is approved in the admin console
- [ ] Devices that stay on the LAN do not accept subnet routes
- [ ] Phones, which leave the house, do accept them
- [ ] 2FA is on for the Tailscale account

2FA on the Tailscale account is not recorded as enabled. It belongs with the planned ACL work below. `hyena` is recorded as a subnet router and an exit node. **Status: Built (details unconfirmed).**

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

`hyena` is also recorded as a subnet router and an exit node, with Tailscale SSH on. **Status: Built (details unconfirmed).**

Linux clients need `--accept-routes` when they are away from the LAN and should use the advertisement. Devices that are already on the LAN should leave it off. I learned that the hard way. See [incident 02](../troubleshooting/incident-02-tailscale-routes.md).

On the workstation, accept-subnet-routes stays off on purpose.

## Exit node

An exit node is not required to open a home service. With Tailscale I reach a service by its tailnet name, or by the LAN address through the subnet route.

An exit node would send all internet traffic through the home connection. I do not use one to reach home services. The `hyena` exit-node setting is recorded with unconfirmed details. It is not the path I use to open the dashboard or the music server.

## What a signed-in device can reach

Any device on the tailnet can reach the whole advertised LAN. That is the trade-off. The account should have 2FA. Tightening that with Tailscale ACLs is **Planned**.

## Other access

Remote Desktop goes over Tailscale only. I do not port-forward RDP.

SSH from my phone uses Termius. I was setting that up on Oct 31. On `coyote`, `sshd` and `tailscaled` were active on Dec 7 2026. **Status: Built.** See [security-lab](https://github.com/mrgravityrune/security-lab/blob/main/host/02-remote-access.md). That afternoon `tailscaled` crash-looped until a reboot: [incident 10](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-10-tailscaled-no-backend.md).

Taildrop can move a file between my own devices on the tailnet. I do not have a routine written down for it.

Lab services are designed not to use a router port forward. I have not checked the router UI. Turning UPnP off was advice only, so that change is **Planned**. See [hardening](08-security-hardening.md).

## Related

- [Incident 02](../troubleshooting/incident-02-tailscale-routes.md)
- [Hardening](08-security-hardening.md)
