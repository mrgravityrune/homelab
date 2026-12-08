# Media server (`jackal`)

**Status:** the services named below are Built, except the backup details (unconfirmed) and the restore test (Planned).

## Verification

- [ ] Compose project lives in `~/mediaserver` and `.env` is not in git
- [ ] `/data` is the 2 TB USB disk
- [ ] Navidrome's music mount is read-only
- [ ] Plex is a system service, and Plex remote access is off
- [ ] Homepage and Watchtower are running
- [ ] A nightly job copies configs to `/data/backups`

On Dec 7 2026, `docker compose ps` and `docker ps -a` showed every container running. None were exited or restarting. I am not publishing a count or a full list.

I copy configs to `/data/backups` nightly. I do not have the script text written down.

## Layout

Ubuntu, Docker Engine, and Docker Compose. The project directory is `~/mediaserver`. Secrets sit in `.env`, which `.gitignore` excludes. The USB data disk is mounted at `/data`.

An illustrative subset of the compose file, with placeholders, is [examples/compose.example.yml](../examples/compose.example.yml). Placeholder variable names are in [examples/env.example](../examples/env.example).

I use SSH for almost everything. Cinnamon is installed, and remote desktop is on, for the few tasks that are easier in a GUI.

The RTX 2060 Super is in the workstation, not in this machine.

## Services I will name

I am listing roles, not a full compose file.

| Service | Role | Status |
|---|---|---|
| AdGuard Home | Backup DNS. Container, `network_mode: host`, so it can listen on port 53. | Built |
| Homepage | Dashboard in the browser. | Built |
| Navidrome | Music streaming for a personal library. The music directory is mounted read-only (`:ro`) so the app cannot change files. | Built |
| Plex | Media server for a personal library. This is a normal systemd service, not a container. Remote access in Plex stays off. | Built |
| Watchtower | Pulls updated images for the Compose project. | Built |
| Samba | File share of the data disk. Write-up: [files and SSH](05-file-sharing-and-ssh.md). | Built |

Ports that Compose publishes are bound to `<MEDIA_SERVER_IP>` on purpose. Docker adds its own firewall rules and bypasses ufw. Binding to the LAN address, or to `127.0.0.1`, keeps the port off other interfaces. I check with `ss -tlnp`. See [hardening](08-security-hardening.md).

## Backups

**Status:** Built (details unconfirmed).

What I intend the nightly job to cover: the compose project, `.env`, the `config/` folders, and the Plex database. Copies go to `/data/backups`.

**Restore test: Planned.** I have not restored from those copies, so I do not know yet if the backups are good.

## Related

- [Rebuild plan](09-rebuild-plan.md) (Planned)
- [AdGuard notes](../examples/adguard-dns-notes.md)
