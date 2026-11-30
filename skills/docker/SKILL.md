---
name: docker
description: Reclaim disk from Docker or Podman on a Linux workstation - unused images, build cache, stopped containers, oversized container logs - without touching volumes. Use on "docker is eating my disk", "prune docker", or a docker row from reclaim-scan.
---

# Docker / Podman

```bash
docker system df -v | head -40          # what is reclaimable, per image/volume
docker ps -a --format '{{.Names}}\t{{.Status}}\t{{.Size}}'
sudo du -sh /var/lib/docker/{overlay2,containers,volumes,buildkit} 2>/dev/null
```

| Action | Command | Ask? |
| --- | --- | --- |
| Build cache | `docker builder prune -af` | no |
| Dangling images | `docker image prune -f` | no |
| All unused images | `docker image prune -af` | yes, unless the profile pre-approves (images re-pull/rebuild) |
| Stopped containers | `docker container prune -f` | yes: a stopped container may hold state |
| Huge container logs | `sudo truncate -s 0 /var/lib/docker/containers/<id>/<id>-json.log` | no; then set `log-opts max-size` in `/etc/docker/daemon.json` |
| Volumes | `docker volume rm <name>` | **always, one by one**. Never `docker system prune --volumes`. |

Podman: same verbs (`podman system df`, `podman image prune -a`); rootless storage is in
`~/.local/share/containers`. Leave distrobox/toolbox containers alone unless the user names them.

Docker Desktop keeps everything in one VM disk (`~/.docker/desktop/vms/*/data/Docker.raw`); pruning
frees space inside it, and the file only shrinks after "Clean / Purge data" or a disk-size reset.
