# Network and DNS

**Status:** the DNS design and the workstation DNS settings are Built. The direct cable is tested, not permanent. VLAN, OPNsense, and port mirroring are Planned.

## Verification

- [ ] The router is the DHCP server for `<LAN_SUBNET>`
- [ ] Devices that should stay put have reserved addresses (values stay out of git)
- [ ] Workstation DNS is `hyena`, then `jackal`
- [ ] AdGuard's web UI on `hyena` is port 80
- [ ] The jackal AdGuard container uses host networking
- [ ] You have written down the upstream and bootstrap DNS that are live today

TODO(Marlo): write down the upstream and bootstrap DNS that are live today. The Quad9 addresses further down are the rebuild plan, not a claim about what is running.

TODO(Marlo): confirm whether the direct cable is plugged in. It was tested on Oct 25 and unplugged by Oct 28.

## Topology

The ISP gateway is the router and the DHCP server. I refer to its address as `<ROUTER_IP>` and the LAN as `<LAN_SUBNET>` (a /24). I am not publishing either value.

The HP 1810-24G sits behind the router. `jackal` (media-server) and `control` (workstation) connect through the switch. `hyena` (dns-primary) is on Wi-Fi because that laptop has no built-in Ethernet. `coyote` (pentest-laptop) is also on Wi-Fi.

Addresses I want to keep stable are DHCP reservations. This page does not list them.

## DNS

**Status:** Built.

AdGuard Home on `hyena` is the primary resolver. AdGuard Home in a container on `jackal` is the backup. The workstation uses that order: primary, then backup.

A commercial VPN client on the workstation is set to use `hyena` for DNS. I am not naming the VPN product. Tailscale "accept subnet routes" is off on this PC on purpose. See [incident 02](../troubleshooting/incident-02-tailscale-routes.md).

On `hyena` the AdGuard web UI is on port 80, not the application's default port 3000.

On `jackal` the container uses host networking so it can serve port 53:

```yaml
# backup resolver only — illustrative
services:
  adguardhome:
    image: <ADGUARD_IMAGE>
    network_mode: host
```

The full illustrative snippet is [examples/compose.example.yml](../examples/compose.example.yml). Notes are in [examples/adguard-dns-notes.md](../examples/adguard-dns-notes.md).

### Upstream DNS

**Status of the specific addresses below:** Planned for the rebuild. Not a description of the live config.

During the outage in [incident 01](../troubleshooting/incident-01-dns-bootstrap.md) I changed the live bootstrap DNS. I do not have the exact addresses from that day in these notes.

The rebuild plan lists public, always-reachable bootstrap DNS. The values I wrote down for that plan are Quad9 `9.9.9.9` and fallback `149.112.112.112`, plus DNS-over-HTTPS upstreams. I am not naming a VPN provider as an upstream.

Bootstrap DNS is how a DNS-over-HTTPS client finds its upstream names. If bootstrap only works while a VPN is up, DNS breaks when the VPN is down. That is what happened in incident 01.

## Direct cable

**Status:** tested Oct 25, not permanent.

I ran an Ethernet cable directly between the workstation and `hyena` on its own subnet, `<P2P_SUBNET>`. The point was faster file copies and a management path that does not depend on Wi-Fi. General traffic stayed on Wi-Fi. By Oct 28 the cable was unplugged. I am not describing it as part of the everyday network.

## Addressing on a rebuild

**Status:** Planned.

If I rebuild the media server, it keeps the same IP and the same account name. Clients, bookmarks, and the Homepage dashboard then keep working. I call that the golden rule for the rebuild. The values stay in my head and in DHCP reservations, not in this repo. Placeholders: `<MEDIA_SERVER_IP>`, `<USER>`.

## Planned segmentation

None of this is built.

- A lab VLAN for `coyote`, so scans do not hit phones, the TV, or the server.
- OPNsense, in the roadmap, as an edge firewall.
- Port mirroring on the HP switch for packet capture.

Details: [roadmap](10-roadmap.md) and [switch](07-managed-switch-hp1810.md).

## Related

- [Incident 01, DNS outage](../troubleshooting/incident-01-dns-bootstrap.md)
- [Remote access](03-remote-access-tailscale.md)
- [Wazuh feasibility](11-wazuh-feasibility.md) is a separate planned item and is not part of DNS.
