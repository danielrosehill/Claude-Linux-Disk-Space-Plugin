---
name: stale-repos
description: Find git clones on a Linux machine that have sat untouched for months and are safe to delete because everything is pushed - checks dirty files, unpushed commits, stashes and remote presence; removes the build/env dirs of the ones kept. Use on "old repos", "repos I haven't opened in ages", "clean up my projects folder", or repos rows from reclaim-scan.
---

# Stale repos

```bash
space-scan --only repos --roots ~/repos --stale-days 180 --json /tmp/repos.json
```

A clone is **safe to delete** only if all hold (the scanner sets `suggest=remove` only then):
- it has a remote (`origin`),
- `git status --porcelain` is empty (incl. untracked files),
- no commits on any local branch missing from the remotes (`git log --branches --not --remotes`),
- no stashes,
- idle (newest of last commit and last file change) ≥ the threshold.

Before deleting, run `git fetch` once to be sure the remote still exists (a deleted GitHub repo would
make the clone the only copy). Ignored files (`.env`, local data, model outputs) are not in
`git status`: check `git status --ignored --porcelain | grep -v -E 'node_modules|\.venv|__pycache__|dist|build'`
and ask if anything is listed.

Not safe (`keep`): dirty, unpushed or stashed work. Offer to commit/push or to `git bundle create
~/repo-archive/<name>.bundle --all` and delete the clone.

Middle option for clones the user wants to keep: delete only their rebuildable dirs (`node_modules`,
`.venv`, `target`, `build`, `dist`, `.next`, `.nuxt`); the `dev-envs` skill covers those.
