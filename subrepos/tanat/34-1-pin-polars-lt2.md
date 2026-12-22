---
id: 34-1
kind: task
title: pin polars lt2
repo: TanaT            # the code repo this task targets
issue: 34          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 34-pin-polars-lt2                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-22
updated: 2026-12-22
---

# 34-1: pin polars lt2

## Goal

Pin the `polars` dependency of TanaT to `>=1.17,<2` in `pyproject.toml`, with a CHANGELOG entry, so that `pip install tanat` never installs polars 2.

## Context

- Issue #34 (milestone v0.10.5), roadmap task T-02 (`tanat 0.10.5` hotfix).
- Today `pyproject.toml` lists `"polars"` without any bound. Polars 2 breaks TanaT: ~117 tests fail, and some results are silently wrong (lazy left joins no longer keep the left order).
- Lower bound 1.17: `maintain_order="left"` on joins, used by external PR #31, needs polars >= 1.17.
- This task is a hotfix only. Out of scope: any polars 2 compatibility work (issue #56, release 0.10.6), including the remaining left joins (e.g. `zeroing/base.py:183`); they are correct under polars 1. Another session works on #56 in parallel: do not touch `src/`.
- The final 0.10.5 release entry is a later task (34-2); here the entry goes under an `[Unreleased]` heading.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 34-1>
branch: task/34-1, from 34-pin-polars-lt2
inputs:
  - pyproject.toml
  - CHANGELOG.md
scope:
  write: [pyproject.toml, CHANGELOG.md]
  read_only: [src/, tests/, scripts/, .github/]
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `pyproject.toml` is read THEN the `polars` dependency reads exactly `"polars>=1.17,<2"` and no other dependency changed.
- WHEN the package is installed in a fresh venv (`pip install .`) THEN the installed polars version is >= 1.17 and < 2 (`python -c "import polars; print(polars.__version__)"`).
- WHEN `pip install . "polars>=2"` is attempted THEN pip refuses with a dependency conflict.
- WHEN `CHANGELOG.md` is read THEN a new `## [Unreleased]` section sits above `[v0.10.4]`, with a `### Dependences` (same heading style as v0.10.3) bullet saying polars is pinned to `>=1.17,<2` because polars 2 breaks TanaT (failing tests and silently wrong join ordering).
- WHEN `bash scripts/test.sh` runs under polars 1.x THEN all tests pass; any failing test is reported by name in the Result, never skipped, xfailed or edited.

### Artifacts

- `pyproject.toml`, `CHANGELOG.md` (only these two files).

### Returns

One commit on task/34-1 (`agents-kit commit --role implementer --task 34-1 ...`), and the Result section below filled in: installed polars version, test summary line (passed/failed counts), the names of any failing tests.

## Steps (suggested)

1. In `pyproject.toml`, replace `"polars",` with `"polars>=1.17,<2",`.
2. Add the `[Unreleased]` CHANGELOG entry.
3. Recreate the venv if one exists (`rm -rf venv`), run `bash scripts/test.sh`, note the polars version installed.
4. Check the `pip install . "polars>=2"` conflict in a scratch venv.
5. Commit, fill in Result.

## Attempts

- 2026-12-22 #1: launched

## Result

> Filled in by the executor, **always**, even on failure.

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
