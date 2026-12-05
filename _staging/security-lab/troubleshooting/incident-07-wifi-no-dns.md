# Incident 07: Wi-Fi connected, no DNS

**Status:** Built
**Date:** Nov 3 2026
**Where:** the same manual install as incident 06, on `coyote`.

## Symptom

`ping archlinux.org` failed while Wi-Fi was associated.

## Diagnosis

The commands were still being typed into the `iwctl` shell, not a normal prompt. After I left that shell, I separated the link from name resolution. Ping by name failed, so the next question was DNS rather than the association.

## Root cause

No resolver was configured. `/etc/resolv.conf` was in a bad state, and `systemd-resolved` was not providing DNS. Replacement commands also had typos (`sudi`, `resolve.conf`).

## Fix

Enable `systemd-resolved`. Point `/etc/resolv.conf` at the stub resolver (a symlink), or write a static `nameserver` line. Tell `iwd` to use it. In `/etc/iwd/main.conf`:

```
[Network]
NameResolvingService=systemd-resolved
```

Leave the `iwctl` shell with `exit` before any of that. Those commands belong at the normal prompt.

TODO(Marlo): add the exact symlink command you ran, if you want it beside this paragraph.

## Lesson

"Wi-Fi works but nothing resolves" is a DNS problem, not a link problem. Test by address and by name separately.
