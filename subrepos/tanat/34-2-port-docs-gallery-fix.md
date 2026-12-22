---
id: 34-2
kind: task
title: port docs gallery fix
repo: TanaT            # the code repo this task targets
issue: 34          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 34-port-docs-gallery-fix                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-22
updated: 2026-12-22
---

# 34-2: port docs gallery fix

## Goal

Bring the example-gallery layout fix that only exists on the `docs` branch (commit `deba869`) into `main`, so the documentation published from the v0.10.5 tag keeps a correct gallery layout.

## Context

- Issue #34 (release 0.10.5 preparation).
- The `docs` branch has one commit not on `main`: `deba869` "fix example gallery layout" (Thomas Guyet, 2026-09-09). It touches only `doc/source/user-guide/examples/index.rst`: it removes a stray `.. raw:: html` / `</div>` block after the multi-sequence metrics gallery.
- The CI `docs` job (`.github/workflows/ci.yml`) builds and deploys the docs from every `v*` tag. Tagging 0.10.5 from `main` without this fix would publish the broken gallery layout again.
- `main` has not changed `doc/` since the merge base of `main` and `docs` (`6b879e2`), so the commit applies cleanly.
- Do not touch the `docs` branch itself (no push, no force-push), and nothing outside `doc/source/user-guide/examples/index.rst`. Another session works on #56 in `src/` and `tests/`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 34-2>
branch: task/34-2, from 34-port-docs-gallery-fix
inputs:
  - origin/docs commit deba869 (git show deba869)
  - doc/source/user-guide/examples/index.rst
scope:
  write: [doc/source/user-guide/examples/index.rst]
  read_only: [doc/, .github/workflows/ci.yml]
checks:
  - git diff origin/docs -- doc/source/user-guide/examples/index.rst   # must be empty
```

Do not run the full test suite (`scripts/test.sh`, ~1 h): this task touches no Python code. Building the docs locally is optional.

## Output contract

### Criteria

- WHEN `git diff origin/docs -- doc/source/user-guide/examples/index.rst` runs on task/34-2 THEN it prints nothing (the file is identical to the docs branch).
- WHEN the task diff against its base is read THEN only `doc/source/user-guide/examples/index.rst` changed, and the change equals `git show deba869`.
- WHEN the commit message is read THEN it says the fix is ported from the `docs` branch and contains `(cherry picked from commit deba869bfe00a826d526237594834b9552a58a64)`.

### Artifacts

- `doc/source/user-guide/examples/index.rst`

### Returns

One commit on task/34-2 made with `agents-kit commit --role implementer --task 34-2 ...` (apply the change with `git cherry-pick -n deba869` or by hand, then commit through agents-kit), and the Result section filled in with the output of the check.

## Steps (suggested)

1. `git fetch origin docs`, `git show deba869`.
2. `git cherry-pick -n deba869` (no commit), check that only the one file is staged.
3. Commit with `agents-kit commit`, message e.g. "docs: fix example gallery layout (port from docs branch)" plus the cherry-pick line.
4. Run the check, fill in Result.

## Attempts

## Result

> Filled in by the executor, **always**, even on failure.

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
