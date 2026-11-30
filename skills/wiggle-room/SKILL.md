---
name: wiggle-room
description: Disk-full emergency. Buy free space in seconds on a Linux filesystem that is nearly full (under ~2-5 GB or ~95%, "No space left on device", writes or git failing), before the system locks up, then find out what filled it. Acts first on pre-cleared regenerable caches, asks later. Use on "needspace", "disk is full", "out of space", "buy me some room", "emergency, free space now", or when a tool error shows ENOSPC.
---

# Wiggle room: disk-full SOS

Goal: get the filesystem from "about to lock up" to "safe to work" **fast**, then hand over to
`reclaim-scan`. Speed beats thoroughness here. A full disk kills the desktop session, package
managers, databases and Claude Code itself, and recovering from that is slow.

Rules for this skill:
- **No full-disk scans before step 2.** No `du /`, no `ncdu`, no `find /`. Only fixed, known paths, each with a timeout.
- **Tier 1 runs without asking** (it is caches, logs and dumps only). Anything else is reported, not touched.
- Read the user's profile first if it exists: `${XDG_CONFIG_HOME:-~/.config}/linux-disk-space/profile.md`
  (extra pre-approved actions, protected paths, an overflow location). The profile overrides this file.

## 1. Buy time (first minute)

```bash
S=${CLAUDE_PLUGIN_ROOT:-$(dirname "$(readlink -f "$(command -v wiggle-room)")")/..}/scripts   # or the dir needspace named
df -h / ; df -i /                       # inodes at 100% also gives ENOSPC
$S/wiggle-room --apply --target 10      # tier 1 largest-first until 10 GB free (~20 s to measure)
```

`wiggle-room` frees, largest first: apt cache, journal >200 MB, rotated logs, crash dumps, thumbnails,
npm/uv/pip/pnpm/yarn/go/gradle/cargo/playwright/electron caches, Claude Code session scratch idle
>60 min, docker build cache, disabled snap revisions. Run it on another mount with `--mount /home`.

If tier 1 is not enough, these are still instant and lose nothing:

| Trick | Command | Notes |
| --- | --- | --- |
| ext4 root reserve | `sudo tune2fs -m 1 <dev>` | Default 5% is reserved for root (23 GB on a 466 GB disk). Frees ~4% instantly. **Restore** with `-m 5` once space is recovered; say so in the report. |
| Deleted-but-open files | `sudo lsof -nP +aL1 /` | Space held by a process still writing a deleted file (often a log). Restart the holder, or `: > /proc/<pid>/fd/<n>` for a log. Ignore `/memfd:` rows (RAM, not disk). |
| Runaway writer | `sudo iotop -oPa` or compare `du -sx` of `/var/log`, `/tmp`, `~/.cache` 30 s apart | Stop the process filling the disk before cleaning, or the space vanishes again. |
| Overflow elsewhere | `mv` a big known file to another disk, NAS or network tmp | Only to a different filesystem; a `mv` within one filesystem frees nothing. |

Say what you freed (before/after `df`) in one line, then continue.

## 2. Find what filled it

Now measure, a directory at a time, with timeouts, in the background if slow:

```bash
sudo du -xh --max-depth=1 / 2>/dev/null | sort -rh | head -15
du -xh --max-depth=1 ~ 2>/dev/null | sort -rh | head -15
find / -xdev -type f -mmin -60 -size +100M -printf '%s\t%p\n' 2>/dev/null | sort -rn | head   # grew in the last hour
```

The "leads" list from `wiggle-room` (Trash, Downloads, docker, VM images, model caches, app data) is the
next tier: list each with size and last-used date, recommend, delete only on the user's yes.

## 3. Hand over

Once there are 10+ GB free, run the `reclaim-scan` skill for the routine sweep. Report: before/after,
what was deleted, anything left changed (a lowered root reserve), and what filled the disk.

## Never

- Delete user files (Documents, Downloads, Trash, photos, repos, VMs, docker volumes) under emergency mode.
- `rm -rf` a whole `~/.cache`: some apps keep state there. Use the named caches.
- `docker system prune --volumes`.
