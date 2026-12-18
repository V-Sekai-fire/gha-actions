# gha-actions

Mirrors of the marketplace actions V-Sekai-fire workflows pin, one directory per
action at the pinned upstream commit:

| directory | upstream | pinned commit |
|---|---|---|
| `checkout` | actions/checkout | `93cb6efe18208431cddfb8368fd83d5badbf9bfd` (v5.0.1) |
| `cache` | actions/cache | `caa296126883cff596d87d8935842f9db880ef25` (v5.1.0) |
| `upload-artifact` | actions/upload-artifact | `ea165f8d65b6e75b540449e92b4886f43607fa02` (v4.6.2) |
| `install-nix-action` | cachix/install-nix-action | `526118121621777ccd86f79b04685a9319637641` (v31) |
| `cachix-action` | cachix/cachix-action | `38b082610b782e7e93e209c35fd730d399dee866` (v17) |

The org policy requires workflow actions to come from V-Sekai-fire-owned
repositories, so workflows reference `V-Sekai-fire/gha-actions/<name>@<commit>`
and each directory is a byte copy of the upstream tree at its pinned commit.
To update: re-copy the upstream tree at the new commit, commit it here, and
repoint the workflows at the new commit of this repository.
