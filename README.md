# Linux Disk Space (Claude Code plugin)

Two jobs:

1. **Rescue.** The disk is nearly full and the machine is about to lock up. Buy room in seconds from things that
   are safe to lose, *then* work out what filled it.
2. **Reclaim.** The routine sweep: caches, Docker, duplicate and idle Python envs, `node_modules`, stale git
   clones, big files, snap/flatpak/kernels. Read-only scan first, delete on your say-so.

## `needspace`

```bash
needspace            # disk-full SOS for /
needspace /home      # another mount
```

Below 2 GB free it runs `wiggle-room --apply` to the floor immediately, without waiting for any model (Claude
Code needs disk to start). Then it opens `claude` on the `wiggle-room` skill in emergency mode, which keeps
freeing tier-1 items, checks the instant tricks (ext4 root reserve, deleted-but-open files, a runaway writer)
and reports leads.

## Scripts (`scripts/`)

| Script | What it does | Writes? |
| --- | --- | --- |
| `needspace` | SOS launcher, above | via `wiggle-room` |
| `wiggle-room` | Measures a fixed list of throwaway locations (no full-disk scan, ~20 s), frees them largest-first to `--target` GB with `--apply`. Reports root reserve, deleted-open files and leads. `--json` for agents. | only with `--apply` |
| `space-scan` | Read-only scanner, sections `caches docker pyenvs nodemods repos bigfiles system`. Each item has size, idle days, `suggest` (remove/ask/keep) and `remove_cmd`. Python envs are fingerprinted by installed package set to find duplicates. Stdlib only. | `--json` file only |

## Skills

| Skill | Use |
| --- | --- |
| `wiggle-room` | Disk-full emergency |
| `reclaim-scan` | Routine review, runs `space-scan`, ranks, removes approved items |
| `caches` | uv/pip/npm/pnpm/yarn/go/cargo/gradle/Hugging Face/ollama/browser caches |
| `docker` | Images, build cache, logs; never volumes in bulk |
| `dev-envs` | venvs/conda/pyenv, `node_modules`, Rust/Java build dirs: idle, rebuildable, duplicate |
| `disk-usage` | Truthful free space (btrfs/ZFS aware) and hot-spots |
| `find-duplicates` | Duplicate files via rmlint/jdupes, reviewable script |
| `stale-repos` | Clones safe to delete (pushed, clean, no stashes) |
| `big-files` | VM disks, ISOs/AppImages, model weights, archives |
| `system-packages` | snap revisions, flatpak, kernels, journald, /var |
| `setup` | Install the commands to `~/.local/bin`, write the profile |

## Your profile

`~/.config/linux-disk-space/profile.md`: repo roots, extra pre-approved deletions, protected paths, an overflow
location, a log file. Skills read it first; it overrides their defaults. Your own details belong there, not in
the plugin.

## Install

```
/plugin marketplace add danielrosehill/Claude-Code-Plugins
/plugin install linux-disk-space@danielrosehill
```

Then run the `setup` skill.

## Tested

2026-11-30 on Ubuntu 25.10, ext4 on LVM, 466 GB NVMe: `wiggle-room` dry run 18 s. It found 22.5 GB of ext4
root-reserved blocks, which is the largest instant win on a default ext4 install.

## History

2026-11-30: created. Takes over the space half of
[linux-system-optimisation](https://github.com/danielrosehill/Claude-Linux-System-Optimisation-Plugin)
(`disk-usage` and `find-duplicates` moved as-is; `prune-dev-clutter` became `dev-envs`).

MIT licence.
