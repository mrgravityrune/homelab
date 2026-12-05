# Incident 01: Network-wide DNS outage

**Status:** Built
**Date:** around Oct 24 to 26 2026. The exact day was in an earlier note I cannot re-read.
**Where:** AdGuard Home on `hyena` (dns-primary). Clients that used it could not resolve names.

## Symptom

DNS stopped working across the home network. Devices that use the AdGuard resolver could not resolve names.

## Diagnosis

The detailed checks are not in the notes I can re-read. What I can say is that the failure traced back to AdGuard's bootstrap DNS setting.

TODO(Marlo): add what you tested. Useful checks would be `nslookup` against each resolver, the AdGuard query log, and whether a VPN was connected. Write the checks you actually ran.

TODO(Marlo): add the exact date, and a screenshot of the DNS settings with nothing personal in the frame.

## Root cause

The bootstrap DNS server was a resolver that only worked while a VPN was connected. AdGuard could not resolve its own upstream DNS-over-HTTPS hostnames once that VPN was off.

I am describing it as a bootstrap resolver reachable only through a VPN tunnel. I am not naming the VPN.

## Fix

I replaced the bootstrap and fallback with public resolvers that are reachable without a VPN. I also added a second AdGuard Home instance on `jackal` (media-server) as backup DNS, so one failure does not take name resolution down for the house.

TODO(Marlo): record the exact resolver addresses you set that day.

The rebuild plan, which is not automatically what I set during this outage, uses Quad9 `9.9.9.9` and fallback `149.112.112.112`. Those addresses are written as planned values in [network and DNS](../docs/02-network-and-dns.md).

## Lesson

Bootstrap DNS is what DNS-over-HTTPS upstreams need in order to resolve themselves. It must not depend on a VPN or on anything else that can go down. Keep a second resolver.
