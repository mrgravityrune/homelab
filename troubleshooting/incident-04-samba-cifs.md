# Incident 04: Samba mount from Fedora refused

**Status:** Built for the diagnosis. The final mount is not confirmed.
**Date:** Oct 28 2026
**Where:** Fedora workstation `control`, mounting the share from `jackal`.

## Symptom

- `mount error(13): Permission denied`
- Share path not found
- A duplicate line in `/etc/fstab`
- `command not found: and`

## Diagnosis

I read the CIFS logon-failure line in `dmesg`. I counted how many times the fstab line had been added. I also noticed the prompt was the server's shell, after `ssh`, and not the workstation's shell.

## Root cause

Three small mistakes stacked:

1. The Samba password is separate from the Linux login password.
2. The mount line had been appended to `/etc/fstab` twice.
3. The workstation uses fish, which wants `; and` or separate commands. The server uses zsh. Some commands ran on the wrong machine.

## Fix

On the server, create the Samba user and password:

```bash
sudo smbpasswd -a <USER>
```

Put the login in a root-only credential file and `chmod 600` it. The file is not committed. See [examples/fstab-cifs.example](../examples/fstab-cifs.example).

Delete the duplicate fstab line. Leave the SSH session before testing the mount on the workstation:

```bash
exit
sudo systemctl daemon-reload && sudo mount -a
```

TODO(Marlo): confirm it mounted. No note I can re-read shows a successful mount after these fixes.

## Lesson

SMB has its own password database. Check which machine your prompt is on. Test with `mount -a` before rebooting.

## Same-day side note

The NTFS "can't open blockdev" errors for the two data drives happened because the desktop had already mounted them. They mount at the fstab paths after a reboot.

If Windows is hibernated or Fast Startup is on, mount that NTFS volume read-only, and shut Windows down fully (Shift + Shut Down) before writing from Linux.
