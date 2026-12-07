# Staged repositories

These two trees are not part of the home lab. They are here because this environment cannot push to the public repositories Marlo created.

| Folder | Public repo | Push from this environment |
|---|---|---|
| `security-lab/` | <https://github.com/mrgravityrune/security-lab> | Denied. The repo is public and empty. |
| `profile-README/README.md` | <https://github.com/mrgravityrune/mrgravityrune> | Denied. The repo is public and empty. |

GitHub rejected both pushes as `cursor[bot]` (`403`, permission denied). The folders are the initial commits that should land on `main` once someone with write access to those repos pushes them. After that, point the homelab links at the public URLs and delete `_staging/`.

The profile README already links to `https://github.com/mrgravityrune/security-lab`. That link stays empty until the security-lab tree is pushed.
