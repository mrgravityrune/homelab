# Incident 03: SSH refused after a fail2ban ban

**Status:** Built
**Date:** Oct 26 2026
**Where:** SSH on port 22 to `jackal` (media-server), from the workstation.

## Symptom

SSH to the server was closed. The client reported connection refused, after repeated failed logins from one client address.

TODO(Marlo): confirm what triggered the failed logins before this page says anything more specific about the cause. The symptom stays "repeated failed logins from one client."

## Diagnosis

Other services on the server were still up, so it was not a host outage. That pointed at fail2ban. On the server:

```bash
sudo fail2ban-client status sshd
```

## Root cause

fail2ban banned the client address after several failed authentication attempts.

## Fix

```bash
sudo fail2ban-client unban --all
```

Unbanning the one address is enough if you know which one. I am not publishing that address. Then confirm SSH is running and, if ufw is active, that port 22 is allowed:

```bash
systemctl status ssh
```

Fix the credentials before the next retry, or the ban comes back.

## Lesson

A working security control can look like an outage. Check the ban list before assuming SSH is broken.
