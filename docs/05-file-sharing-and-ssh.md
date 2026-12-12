# File sharing and SSH

## Verification

- [x] Samba on `jackal` uses its own password, created with `smbpasswd`
- [x] The Windows map of that share worked
- [ ] The Fedora CIFS mount still needs a successful `mount` after the fixes in incident 04
- [x] `jackal` refuses SSH passwords and fail2ban is running
- [x] `ssh jackal` from the workstation uses a config alias
- [x] Wake-on-LAN worked on the Windows install

## Samba

**Status:** Built on the server and on Windows. The Fedora mount is unconfirmed.

`jackal` shares the data disk. I created a Samba password, separate from the Linux login:

```bash
sudo smbpasswd -a <USER>
```

On Windows I mapped the share as a network drive.

On Fedora I added a CIFS line to `/etc/fstab`. The shape of that line is [examples/fstab-cifs.example](../examples/fstab-cifs.example). The first attempt failed on credentials, a duplicate fstab line, and a command that ran in the wrong shell. See [incident 04](../troubleshooting/incident-04-samba-cifs.md). The notes stop before a successful `mount` output.

The credential file is mode `600` and is not committed. `.gitignore` ignores `*.cred`.

## SSH

**Status:** Built.

I use an ed25519 key. The public key is in `authorized_keys` on `jackal`. Password authentication is off. `PermitRootLogin` is part of the rebuild plan, not something I am claiming from a saved config line here. fail2ban watches sshd. See [incident 03](../troubleshooting/incident-03-fail2ban-ssh.md) for a day the ban looked like an outage.

On Oct 28 I copied the key files onto the Fedora install, from the old drive into `~/.ssh`.

The workstation has an alias so I can type `ssh jackal`:

```
Host jackal
    HostName <MEDIA_SERVER_IP>
    User <USER>
    IdentityFile ~/.ssh/id_ed25519
```

On the Windows install, before the migration, I set the OpenSSH key service to start automatically. SFTP and RDP bookmarks pointed at the server over Tailscale.

Key-only login is on `jackal`. I generated the key with `ssh-keygen -t ed25519`.

## Wake-on-LAN

**Status:** Built on the Windows workstation. Using `hyena` as the always-on wake machine is Planned.

On the Windows install I turned Fast Startup off and enabled wake on magic packet in the NIC power settings. In the BIOS I use "Wake on PCI-E/LAN".

I have not made `hyena` the always-on machine that sends the wake and kicks off a backup. **Status: Planned.**

## Related

- [Incident 04](../troubleshooting/incident-04-samba-cifs.md)
- [Hardening](08-security-hardening.md)
