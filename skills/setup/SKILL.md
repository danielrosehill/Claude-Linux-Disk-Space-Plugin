---
name: setup
description: Install the needspace / wiggle-room / space-scan commands into ~/.local/bin and write the user's disk-space profile (repo roots, pre-approved deletions, protected paths, overflow location, log file). Use on "set up linux-disk-space", "install needspace", or the first time another skill finds no profile.
---

# Setup

## 1. Commands

```bash
mkdir -p ~/.local/bin
for c in needspace wiggle-room space-scan; do ln -sf "${CLAUDE_PLUGIN_ROOT}/scripts/$c" ~/.local/bin/$c; done
command -v needspace
```

The plugin path changes when the plugin updates. If `needspace` later fails with "No such file",
re-run this step. (A copy instead of a symlink avoids that but goes stale.)

`needspace` is the SOS entry point: it frees caches to a 2 GB floor without waiting (Claude Code needs
disk to start), then opens `claude` on the `wiggle-room` skill in emergency mode. Settings:
`NEEDSPACE_FLOOR_GB` (default 2), `NEEDSPACE_CLAUDE_ARGS` (e.g. `--permission-mode acceptEdits`).

## 2. Profile

Ask, then write `${XDG_CONFIG_HOME:-~/.config}/linux-disk-space/profile.md`:

```markdown
# linux-disk-space profile
roots: ~/repos, ~/projects            # where clones and envs live
stale_days: 90
## Pre-approved (do without asking, in addition to wiggle-room tier 1)
- docker image prune -af              # images re-pull
## Protected (never suggest removing)
- ~/VMs/work.qcow2
## Overflow
- /mnt/nas/overflow                   # a different filesystem for big moves
## Log
- ~/notes/disk-cleanup-log.md
```

Every skill reads this file first and it overrides their defaults.
