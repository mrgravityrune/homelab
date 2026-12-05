# Incident 05: HP 1810 web page unreachable

**Status:** Built
**Date:** Nov 6 to 7 2026
**Where:** HP 1810-24G (J9803A) and the wired port on workstation `control`.

## Symptom

The browser opened a different device's login page. Devices behind the switch looked missing in the ISP's app. Later, adding a temporary address returned `Network is unreachable`.

## Diagnosis

The address I tried first, `192.168.1.1`, was a guess, and some other device answered it. I checked the home router's address. It is on a different subnet, which I am not publishing. I looked up HP's manual. Then I checked the NIC (`ip -br addr`) and used `ping`.

## Root cause

1. Wrong factory-default address. HP's manual says `192.168.2.10`, not `192.168.1.1`.
2. A typo put the temporary address on the wrong network: `198.168.2.12` instead of `192.168.2.12`. There was no route to the switch.
3. Stacked NetworkManager connections kept putting the wrong address back.

`192.168.2.10` is the vendor default. `192.168.2.12/24` was a temporary address on that same factory subnet so the workstation could talk to a factory-reset switch. Neither address is my home LAN (`<LAN_SUBNET>`).

## Fix

Follow HP's guide. Clear the stacked addresses, add the temporary one, and ping the factory address:

```bash
sudo ip addr flush dev <wired-nic>
sudo ip addr add 192.168.2.12/24 dev <wired-nic>
ping 192.168.2.10
```

Then log in at `http://192.168.2.10`, set a password (at least 8 characters; there is no default password), and save the configuration. Move the switch to the home network with a single uplink to the router. Remove the temporary address from the workstation.

The setup steps are in [the switch page](../docs/07-managed-switch-hp1810.md).

## Lesson

Check factory defaults in the vendor's documentation instead of guessing. Run `ip -br addr` before debugging the browser. `ip addr flush` clears stacked addresses. Use one uplink, or the switch and the router form a loop.

TODO(Marlo): add a screenshot of the system page showing PL.1.5, with no password in the frame.
