# Incident 01: Network-wide DNS outage

**Status:** Built
**Date:** around Oct 24 to 26 2026.
**Where:** AdGuard Home on `hyena` (dns-primary). Clients that used it could not resolve names.

## Symptom

DNS stopped working across the home network. Devices that use the AdGuard resolver could not resolve names.

## Diagnosis

The failure traced back to AdGuard's bootstrap DNS setting.

## Root cause

The bootstrap DNS server was a resolver that only worked while a VPN was connected. AdGuard could not resolve its own upstream DNS-over-HTTPS hostnames once that VPN was off.

## Fix

I replaced the bootstrap and fallback with public resolvers that are reachable without a VPN. I also added a second AdGuard Home instance on `jackal` (media-server) as backup DNS, so one failure does not take name resolution down for the house.

The rebuild plan uses Quad9 `9.9.9.9` and fallback `149.112.112.112`. See [network and DNS](../docs/02-network-and-dns.md).

## Lesson

Bootstrap DNS is what DNS-over-HTTPS upstreams need in order to resolve themselves. It must not depend on a VPN or on anything else that can go down. Keep a second resolver.
