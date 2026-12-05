# Incident 02: Tailscale accept-routes broke local access

**Status:** Built
**Date:** about Oct 25 to 27 2026. The session where this was fixed is not in the notes I can re-read line by line.
**Where:** workstation (`control`), while a commercial VPN client was running.

## Symptom

The workstation lost working access to the local network when a commercial VPN client was active, after the PC accepted the LAN route advertised by `hyena` (dns-primary, also a subnet router).

## Diagnosis

The cause was identified as route acceptance. The step-by-step checks are not in the notes I can re-read.

TODO(Marlo): add the checks you ran (routing table, which interface answered, VPN on and off). Add the exact date if you have it.

## Root cause

The workstation sits on that same LAN. Accepting the advertised subnet route made traffic for the local network take a Tailscale path instead of the direct one.

## Fix

"Use Tailscale subnet routes" / accept routes is **off** on devices that are always on the LAN. It stays **on** only for devices that roam, such as phones.

The workstation still has accept-subnet-routes off on purpose.

## Lesson

Subnet routes are for devices that are away from the network. Advertise the route on the node that can forward it. Accept the route only where it is needed.
