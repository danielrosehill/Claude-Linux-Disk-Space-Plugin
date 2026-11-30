# Claude-Linux-Disk-Space-Plugin

Claude Code plugin `linux-disk-space`. Public and generic: no personal paths or hostnames in code or skills;
user specifics live in `~/.config/linux-disk-space/profile.md`.

- Release tier: **small** (`v1.0`, `v1.1`, ...).
- `scripts/` must stay dependency-free (bash + python3 stdlib) so they work on a broken, full machine.
- `wiggle-room` tier 1 must only contain regenerable caches, logs and dumps. Anything that can be user data
  goes in the leads list, never tier 1.
- Lesson (2026-11-30): `lsof +L1` without a filesystem argument counts `/memfd:` (RAM) as disk; it showed
  15 GB "held" on a machine with 8 MB. Always use `lsof +aL1 <mount>`.
