# AdGuard Home notes

**Status:** primary on `hyena` and backup on `jackal` are Built. The upstream addresses at the bottom are Planned for a rebuild.

## What is running

- `hyena` (dns-primary): AdGuard Home on Debian. Web UI on port 80, not the default port 3000.
- `jackal` (media-server): AdGuard Home container, `network_mode: host`, so it can answer on port 53.
- The workstation uses `hyena` first and `jackal` second.
- A commercial VPN client on the workstation is set to use `hyena` for DNS. The product name is not in this repo.

## Bootstrap DNS

Bootstrap DNS is what a DNS-over-HTTPS upstream needs in order to resolve its own name. It has to be a resolver that works when nothing else does.

In [incident 01](../troubleshooting/incident-01-dns-bootstrap.md) the bootstrap resolver only worked through a VPN tunnel. When that path was down, AdGuard could not reach its upstreams, and DNS failed for clients using it.

TODO(Marlo): write the upstream and bootstrap addresses that are live today. Add a screenshot of the AdGuard DNS settings page with anything personal cropped out.

## Rebuild-plan values (not a claim about production)

**Status:** Planned.

For the rebuild I wrote down:

- Bootstrap `9.9.9.9`
- Fallback `149.112.112.112`
- DNS-over-HTTPS upstreams (public resolvers only; I am not naming a VPN provider here)

Those are the values I want to standardize on. Incident 01 changed the live bootstrap earlier, and I do not have that day's exact addresses in these notes.
