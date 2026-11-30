---
name: system-packages
description: Reclaim space from the OS layer on Ubuntu/Debian-style Linux - disabled snap revisions, unused flatpak runtimes, old kernels, apt cache and orphans, journald, coredumps, unused installed apps. Use on "snap is huge", "flatpak runtimes", "old kernels", "/var is full", or system rows from reclaim-scan.
---

# System packages and /var

| Item | Check | Reclaim |
| --- | --- | --- |
| Disabled snap revisions | `snap list --all \| grep disabled` | `sudo snap remove <name> --revision=<rev>`; keep fewer with `sudo snap set system refresh.retain=2` |
| Flatpak | `flatpak list --app --columns=application,size`; `du -sh /var/lib/flatpak ~/.local/share/flatpak` | `flatpak uninstall --unused`; per-app data in `~/.var/app/<id>` (app state: ask) |
| Old kernels | `dpkg -l 'linux-image-*' \| grep ^ii`, `uname -r` | `sudo apt autoremove --purge` (keeps the running one and one fallback) |
| apt | `du -sh /var/cache/apt` | `sudo apt-get clean`; orphans: `sudo apt autoremove` |
| journald | `journalctl --disk-usage` | `sudo journalctl --vacuum-size=200M`; cap it with `SystemMaxUse=500M` in `/etc/systemd/journald.conf` |
| Coredumps / crash | `coredumpctl list`, `/var/crash` | delete files in `/var/lib/systemd/coredump`, `/var/crash` |
| /var/log | `sudo du -sh /var/log/* \| sort -rh \| head` | delete rotated `*.gz`/`*.1`; a single growing log means something is failing: find it |
| libvirt | `virsh list --all`, `/var/lib/libvirt/images` | see `big-files` (vm-disk) |
| Unused apps | `apt-mark showmanual`, `snap list`, `flatpak list` | list big ones with last-used, ask |

On btrfs, deleted data stays held by snapshots until they expire: check `sudo btrfs subvolume list /`
and the snapshot tool (snapper, timeshift) before expecting `df` to move.
