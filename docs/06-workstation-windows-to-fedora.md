# Workstation: Windows, then Fedora

**Status:** Built. The machine is `control`.

## Verification

- [ ] The disk-space numbers match what you remember (13.8 GB free of 465 GB)
- [ ] Controlled Folder Access stayed on
- [ ] Fedora Workstation is the daily OS as of Oct 28 2026
- [ ] The old Windows disks are mounted by label with `nofail`
- [ ] Hostname is `control` on the OS and on Tailscale
- [ ] DNS is the two AdGuard servers

TODO(Marlo): add the RPM Fusion commands you actually ran, if you want them in this file. I am not reconstructing them from memory.

## Part A. Windows 11 Pro

This is the same PC, before Oct 28 2026.

The C: drive was about 97% full: 13.8 GB free of 465 GB. I cleared temp files, caches, crash dumps, old installers, extracted archives, and empty folders. Where an application was storing a lot of data, I moved that data with the application's own folder setting onto another drive. I did not delete files out of program folders to make space.

Windows Defender Controlled Folder Access stayed on. My rule was to allow an app, not to turn the feature off.

I left hibernation enabled, and I left one application's temp folder alone on purpose.

After taking a backup, I sorted Start-menu and Desktop shortcuts into folders by purpose.

I also set up a living-room PC for a family member who is not technical, including Steam Input so a controller worked. I am not listing software or games.

Wake-on-LAN on this Windows install is in [files and SSH](05-file-sharing-and-ssh.md). Remote Desktop from my phone used Tailscale, not a port forward. The ssh-agent service was set to Automatic.

## Part B. Fedora on Oct 28 2026

I wanted Linux as the daily OS, and this PC is also the machine I work from. I did not build a second computer.

What I did:

- Installed Fedora Workstation on the main drive.
- Installed the NVIDIA driver through RPM Fusion.
- Enabled Flatpak, including unfiltered Flathub.
- Left the old Windows drives in the machine and mounted them by label with `nofail`, so a missing disk does not stop boot.
- Set the hostname to `control`, and set the Tailscale hostname to the same name.
- Pointed DNS at the two AdGuard servers (`hyena`, then `jackal`).
- Copied the SSH key from the old drive into `~/.ssh`. The key is not in this repo.
- Left the firewall on firewalld, which is Fedora's default.

The shell on this Fedora install is fish. `jackal` uses zsh. Mixing those up caused a bad afternoon. See [incident 04](../troubleshooting/incident-04-samba-cifs.md).

### A precaution I was given the same day

If Windows was hibernated, or Fast Startup is on, mount its NTFS volume read-only. Shut Windows down fully (Shift + Shut Down) before writing to that volume from Linux. I am recording that as a precaution from the migration day, not as a crash I am claiming happened.

Two data drives also reported that the block device could not be opened, because the desktop had already mounted them. After a reboot they mount at the paths in `fstab`. That note sits inside incident 04.

## What I am leaving out of this page

I am not publishing the list of installed programs. I am not writing about desktop themes.

## Related

- [Hosts](01-overview-and-hosts.md)
- [Network and DNS](02-network-and-dns.md)
