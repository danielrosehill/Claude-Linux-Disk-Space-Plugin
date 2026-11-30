---
name: reclaim-scan
description: Routine disk-space review on a Linux machine - one read-only scan of caches, docker, Python envs (incl. duplicates), node_modules, idle git clones, big files and system packages, then a ranked list of what can go, removed on the user's say-so. Use on "free up space", "what can I delete", "clean up my disk", "where did my space go", a periodic tidy, or after wiggle-room has bought time.
---

# Reclaim scan

`space-scan` reads only. It writes every candidate with size, idle time, a suggestion
(`remove` / `ask` / `keep`) and the exact `remove_cmd`.

## 1. Scan

```bash
# space-scan is on PATH after the setup skill; else ${CLAUDE_PLUGIN_ROOT}/scripts/space-scan
space-scan --roots ~/repos,~/projects --json /tmp/space-scan.json      # 1-5 min
space-scan --only pyenvs,nodemods --stale-days 60                      # one area
```

Take `--roots` and thresholds from `${XDG_CONFIG_HOME:-~/.config}/linux-disk-space/profile.md` if
it exists. Sections and their deep-dive skills:

| Section | Skill | Typical find |
| --- | --- | --- |
| caches | `caches` | uv/npm/pnpm/HF/gradle/browser caches, Trash, big unknown dirs in `~/.cache`, `~/.local/share`, `~/.config` |
| docker | `docker` | unused images, build cache |
| pyenvs | `dev-envs` | idle venvs, same package set in several envs, conda envs |
| nodemods | `dev-envs` (same rules) | `node_modules` of idle projects |
| repos | `stale-repos` | clean, pushed clones idle 6+ months |
| bigfiles | `big-files` | VM disks, ISOs/AppImages, model weights, archives, media |
| system | `system-packages` | snap revisions, flatpak unused runtimes, old kernels, journal |

## 2. Report

One table, largest first, grouped as:
1. **Remove now**: `suggest=remove` (regenerable; manifest present; pushed and clean). Give the total.
2. **Your call**: `suggest=ask`, with size, idle days and a one-word recommendation.
3. **Kept**: `suggest=keep` and why (dirty repo, unpushed commits, no manifest).

Then act on the answer. Run each approved `remove_cmd`, batched by section, and give before/after `df`.
Items in the profile's protected list never appear in group 1.

## 3. Record

If the profile names a log file, append the date, before/after free space and what went. Add any new
throwaway location you found to the profile's pre-approved list only when the user agrees.
