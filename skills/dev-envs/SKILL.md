---
name: dev-envs
description: Find and remove big, idle or duplicate Python environments (venvs, .venv, conda envs, pyenv versions), node_modules and build output (Rust target/, Gradle/Maven build/target, dist, .next) on Linux - by size, project idle time, whether a manifest can rebuild them, and identical package sets across envs. Use on "too many venvs", "duplicate python environments", "node_modules everywhere", or pyenvs/nodemods rows from reclaim-scan.
---

# Dev environments: Python envs, node_modules, build output

```bash
space-scan --only pyenvs,nodemods --roots ~/repos,~/projects --json /tmp/envs.json
```

Each env row has `packages`, `fingerprint` (hash of its installed dist-info names and versions),
`duplicate_of` (other envs with the identical set), `has_manifest`, `project_idle_days` and
`python_last_used_days` (atime of `bin/python*`; on `noatime`/`relatime` mounts treat it as a lower bound).

Decide per env:

| Situation | Action |
| --- | --- |
| Manifest beside it (`pyproject.toml`, `uv.lock`, `requirements*.txt`, `package.json`) and project idle ≥ 90 days | remove; rebuild later with `uv sync` / `uv pip install -r` / `npm ci` |
| No manifest | **ask**, and offer `uv pip freeze > requirements.txt` (or `pip freeze`) into the project first so it becomes rebuildable |
| Duplicates (same fingerprint) | keep the one in the most recently used project; the others are rebuildable copies |
| Shared env in `~/.venvs`, `~/.virtualenvs`, conda `envs/` | ask: often used by scripts outside any repo; `grep -r <env path> ~/.local/bin ~/.config/systemd ~/.bashrc` first |
| Several projects with the same heavy stack (torch, CUDA) | suggest one shared env or `uv`'s hardlinked cache instead of N copies |
| pyenv versions | `pyenv versions`; remove ones no `.python-version` file references |

Conda: `conda env list`, `conda remove -n <env> --all`, then `conda clean -a` for the package cache.

Build output (not in `space-scan` yet; find by project marker, report, delete idle ones):

```bash
find ~/repos -name Cargo.toml -execdir sh -c '[ -d target ] && du -sh "$PWD/target"' \; 2>/dev/null | sort -rh | head
find ~/repos \( -name build.gradle -o -name build.gradle.kts -o -name pom.xml \) -execdir sh -c 'for d in build target; do [ -d $d ] && du -sh "$PWD/$d"; done' \; 2>/dev/null | sort -rh | head
```

`cargo clean` / `./gradlew clean` / `mvn clean`, or `rm -rf` the dir. Generic `build`/`dist`/`out`: report only.

Delete with the row's `remove_cmd`. Never delete an env a running process uses:
`lsof +D <env>/bin 2>/dev/null | head -1` should print nothing.
