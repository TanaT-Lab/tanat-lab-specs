---
id: 38-1
kind: task
title: pin tanat utils
repo: TanaT            # the code repo this task targets
issue: 38          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 38-pin-tanat-utils                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-24
updated: 2026-12-24
---

# 38-1: pin tanat utils

## Goal

Add the upper bound `<0.2` to the `tanat-utils` dependency in `pyproject.toml`, so that tanat 0.10.6 stays installable once tanat-utils 0.2 (API break) is released.

## Context

- Issue #38. Today `pyproject.toml` declares `"tanat-utils>=0.1.0"` with no upper bound.
- Same pattern as 34-1, which pinned `polars>=1.17,<2`.
- Lead A's #35 (require polars 2) also edits `pyproject.toml` and starts only after this task is merged: keep the diff to this single line.
- The CHANGELOG entry for 0.10.6 is written in a separate release task: do not edit `CHANGELOG.md`.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: any other dependency, any other file.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 38-1>
branch: task/38-1, from 38-pin-tanat-utils
inputs:
  - pyproject.toml
scope:
  write: [pyproject.toml]
  read_only: [src/, tests/, CHANGELOG.md]
checks:
  - uv pip install -e ".[test]"   # resolves, installs tanat-utils 0.1.x
  - pytest -n auto --import-mode=importlib tests   # all pass
```

## Output contract

### Criteria

- WHEN `pyproject.toml` is read THEN `[project].dependencies` contains `"tanat-utils>=0.1,<0.2"` and no other `tanat-utils` entry
- WHEN `git diff 38-pin-tanat-utils` is read THEN only the `tanat-utils` line of `pyproject.toml` changes
- WHEN the package is installed in a fresh env THEN the resolved `tanat-utils` version is `>=0.1,<0.2`, and the test suite passes

### Artifacts

- `pyproject.toml`

### Returns

One commit on `task/38-1` via `agents-kit commit --role implementer --task 38-1 ...`.

## Steps (suggested)

1. Replace `"tanat-utils>=0.1.0",` with `"tanat-utils>=0.1,<0.2",`.
2. Reinstall in a fresh env, run the checks, then commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
