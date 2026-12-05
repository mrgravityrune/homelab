# Staged repositories

These two trees are not part of the home lab. They are here because this environment could not create new GitHub repositories under `mrgravityrune`.

| Folder | Intended public repo |
|---|---|
| `security-lab/` | <https://github.com/mrgravityrune/security-lab> |
| `profile-README/README.md` | <https://github.com/mrgravityrune/mrgravityrune> (the profile repo, README only) |

Both should be public. Create each empty repo (no generated README), then push the folder as that repo's `main` branch. After they exist, point the homelab links at them and delete `_staging/` from homelab.

Links inside `security-lab/` and the profile README already use `https://github.com/mrgravityrune/...` paths on `main`. Those homelab links work after the homelab pull request is merged.

TODO(Marlo): create the two public repos, push these trees, then delete `_staging/` from homelab.
