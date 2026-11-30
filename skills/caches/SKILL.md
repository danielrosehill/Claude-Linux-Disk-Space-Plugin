---
name: caches
description: Clear developer and app caches on Linux safely - uv, pip, npm, pnpm, yarn, go, cargo, gradle, Hugging Face, ollama, torch, playwright, browser caches, Trash, KDE/GNOME thumbnails - using each tool's own clean command where one exists. Use on "clear caches", "npm cache is huge", "hugging face cache", or a caches row from reclaim-scan.
---

# Caches

Prefer the tool's own command; it respects locks and its store layout.

| Cache | Size check | Clear | Notes |
| --- | --- | --- | --- |
| uv | `du -sh ~/.cache/uv` | `uv cache prune` (unused only), `uv cache clean` (all) | Run alone: a concurrent `uv`/`uvx` fails on the lock. Hardlinked into venvs, so `df` gains less than `du` showed. |
| pip | `pip cache info` | `pip cache purge` | |
| npm | `du -sh ~/.npm` | `npm cache clean --force` | |
| pnpm | `pnpm store path` | `pnpm store prune` | Removes only packages no project references. |
| yarn | `yarn cache dir` | `yarn cache clean` | |
| go | `go env GOCACHE GOMODCACHE` | `go clean -cache` / `go clean -modcache` | |
| cargo | `du -sh ~/.cargo/registry` | `cargo cache -a` if installed, else `rm -rf ~/.cargo/registry/{cache,src}` | |
| gradle | `du -sh ~/.gradle/caches` | `rm -rf ~/.gradle/caches` | Next build re-downloads. |
| Hugging Face | `hf cache scan` (or `huggingface-cli scan-cache`) | `hf cache delete` (interactive) or script below | Models are big and slow to re-download: drop only repos not accessed recently. |
| ollama | `ollama list` | `ollama rm <model>` | Ask per model. |
| playwright / puppeteer | `du -sh ~/.cache/ms-playwright` | `rm -rf` the dir | Re-installs on next `playwright install`. |
| Trash | `du -sh ~/.local/share/Trash` | `gio trash --empty` | User data: ask. |
| Browser caches | `~/.cache/{mozilla,google-chrome,chromium}` | close the browser, then `rm -rf` the cache dir | Not the profile in `~/.mozilla` / `~/.config`. |

Hugging Face, drop repos not accessed in N hours:

```bash
uv run -q --no-project --with huggingface_hub python - <<'PY'
import time; from huggingface_hub import scan_cache_dir
c = scan_cache_dir(); cut = time.time() - 48*3600
revs = [rv.commit_hash for r in c.repos if r.last_accessed < cut for rv in r.revisions]
s = c.delete_revisions(*revs); print(s.expected_freed_size_str); s.execute()
PY
```

Unknown big dirs in `~/.cache`, `~/.local/share` or `~/.config` (reported by `space-scan`): name the app
that owns each before suggesting anything. `~/.local/share` and `~/.config` hold app **state**, not
cache; never clear them wholesale.
