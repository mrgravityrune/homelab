# HP 1810-24G managed switch

**Status:** Built for a factory reset, a password, and a single uplink onto the home LAN. VLANs, port mirroring, and a lab VLAN are Planned. Firmware update is blocked, and I have accepted that for now.

## Verification

- [ ] The switch is an HP 1810-24G (J9803A)
- [ ] Firmware still shows PL.1.5
- [ ] You set an admin password of at least 8 characters and saved the configuration
- [ ] There is exactly one cable from the switch to the router
- [ ] The management address is a reserved address on `<LAN_SUBNET>`, not the factory address

TODO(Marlo): add a screenshot of the switch's system information page if you want PL.1.5 next to a picture. Do not include the password.

## Hardware

HP 1810-24G, model J9803A. 24 gigabit copper ports and 2 SFP ports. It is web-managed. There is no console port. It can do VLANs, port mirroring, and link aggregation. I have not configured those yet.

## What I did (Nov 6 to 7 2026)

1. Factory reset with the Reset and Clear buttons. I let go of Reset first, and held Clear until the Act, FDx, and Spd lights blinked.
2. Put a temporary static address on the workstation's wired port, in the switch's factory subnet.
3. Opened the vendor default `http://192.168.2.10`. That address is from HP's manual. It is not my home LAN.
4. The switch has no default password. I set one, at least 8 characters. The password is not in this repo.
5. Saved the configuration. A reboot drops unsaved changes on this model.
6. Moved the switch onto the home network, on DHCP or a reserved address in `<LAN_SUBNET>`.
7. Removed the temporary address from the workstation.
8. Connected exactly one uplink to the router. A second uplink would be a loop.

The afternoon I could not open the web page is [incident 05](../troubleshooting/incident-05-hp1810-unreachable.md). Short version: I guessed `192.168.1.1`, then I mistyped a temporary address, and NetworkManager kept putting the bad address back.

## Firmware

The switch reports firmware PL.1.5, from about 2013.

I looked up CVE-2018-7100. It is scored medium, 5.5. It needs a user who is already logged in. When I checked, I did not find public exploit code.

HPE's download portal asked for a corporate email address, which I do not have, so I could not take the vendor update that way. I decided to keep PL.1.5, use a strong password, and manage the switch only from the LAN. If I update it later, the file comes from HPE or from an HPE forum post I can match to a vendor release. I am not taking a random firmware file.

## Planned

- A lab VLAN for `coyote`, so scanning practice does not hit the rest of the house.
- Port mirroring, for packet capture.

Both are unchecked in the [roadmap](10-roadmap.md).

## Related

- [Incident 05](../troubleshooting/incident-05-hp1810-unreachable.md)
- [Network and DNS](02-network-and-dns.md)
