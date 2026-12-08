# Incident 10: tailscaled crash loop, no backend

**Status:** Resolved by a reboot on Dec 7 2026. `sshd` was enabled after that reboot.
**Date:** Dec 7 2026
**Where:** `coyote`, EndeavourOS (Arch-based), kernel 6.18 LTS after the reboot.

## Symptom

`tailscale up` returned `503 Service Unavailable: no backend`. `tailscaled` crash-looped. Each attempt came up with a new PID.

## Diagnosis

The service kept dying and starting again. I rebooted the laptop. After the reboot, `tailscaled` stayed up. SSH still did not answer.

## Root cause

The likely cause is a pending kernel update on Arch, where the running kernel's modules no longer matched. I am calling that a likely cause. I do not have a saved module-mismatch line from that afternoon.

## Fix

A reboot stopped the crash loop.

SSH was still closed, so I enabled `sshd`. Both `sshd` and `tailscaled` were active after that.

The node also re-registered under a new MagicDNS name and left a stale entry. I am not publishing either name, or any address.

## Lesson

On this Arch-based system, a kernel update that has not been booted can take a service down when its modules no longer match the running kernel. After the reboot, check that SSH is actually enabled. A Tailscale node can come back under a new name and leave the old one behind.
