---
id: 35-2
kind: task
title: drop python 3 10
repo: TanaT            # the code repo this task targets
issue: 35          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 35-require-polars-2                # the concept this task ships into
depends_on: [35-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-29
updated: 2026-12-29
---

# 35-2: drop python 3 10

## Goal

TanaT 0.10.6 requires Python 3.11+ and polars 2.1+, and CI tests Python 3.11 and 3.13, so that no supported install resolves the buggy polars 2.0.0.

## Context

- Issue #35, follow-up to 35-1 (same concept `35-require-polars-2`, PR #72, not merged).
- PR #72 CI: `test (3.10)` fails with 41 failures in `tests/metric/sequence/test_chi2.py` and `tests/metric/trajectory/test_aggregation.py` (`polars.exceptions.ShapeError: zip node received non-equal length inputs`). `test (3.13)` passes.
- Cause: polars 2.1.0 and 2.2.0 declare `requires_python >=3.11`, so on Python 3.10 pip resolves polars 2.0.0, which has the bug. Reproduced by the lead-dev on Python 3.12: with polars 2.0.0 the same 41 tests fail; with polars 2.1.0 all 246 tests of those two files pass. It is a polars 2.0.0 bug, not a Python 3.10 one.
- Python 3.10 reached end of life in October 2026 (PEP 619).
- Maintainer decision (2026-12-29): drop Python 3.10 in 0.10.6; Python 3.11 minimum, polars 2.1 minimum; CI matrix 3.11 and 3.13. Users on Python 3.10 stay on tanat 0.10.5.
- References found with `git grep` (outside CHANGELOG, snapshots, notebooks): `pyproject.toml` `requires-python = ">=3.10"`, the polars line `"polars>=2,<3"` (35-1), and `.github/workflows/ci.yml` `python-version: ['3.10', '3.13']`. README and docs name no Python version.
- This task changes `ci.yml` only for the matrix line; the rest of the CI is replaced later by #65.
- 35-1 opened `## [v0.10.6] - Unreleased` in `CHANGELOG.md` with a `### Dependences` entry for polars 2. This task updates that entry (polars 2.1) and adds one entry for Python 3.11.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/35-2, from 35-require-polars-2
inputs:
  - 35-1 shipped into 35-require-polars-2 (commit 2bb84af)
scope:
  write:
    - pyproject.toml              # only the requires-python line and the polars line
    - .github/workflows/ci.yml    # only the test matrix python-version line
    - CHANGELOG.md                # only the v0.10.6 Dependences entries
  read_only:
    - src/**
    - tests/**
    - scripts/**
checks:
  - bash scripts/test.sh    # in a fresh venv: rm -rf venv first; run it in the background and wait for it
```

## Output contract

### Criteria

- WHEN `pyproject.toml` is read THEN `requires-python = ">=3.11"`, the polars dependency is exactly `"polars>=2.1,<3"`, and no other line changed.
- WHEN `.github/workflows/ci.yml` is read THEN the `test` job matrix is `python-version: ['3.11', '3.13']` and no other line changed.
- WHEN `CHANGELOG.md` is read THEN the `## [v0.10.6] - Unreleased` → `### Dependences` section says polars 2.1 is required (`polars>=2.1,<3`), polars 1 is no longer supported, and Python 3.11 is required (Python 3.10 is end of life); users who need polars 1 or Python 3.10 stay on tanat 0.10.5 (#35).
- WHEN `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.6` runs THEN it prints the new section only; with `v0.10.5` it prints the 0.10.5 notes unchanged.
- WHEN `./venv` is removed and `bash scripts/test.sh` runs THEN the venv gets polars ≥ 2.1 and the full suite passes with no snapshot update.
- WHEN the diff of `task/35-2` against `35-require-polars-2` is read THEN it touches `pyproject.toml`, `.github/workflows/ci.yml` and `CHANGELOG.md` only.

### Artifacts

- `pyproject.toml`, `.github/workflows/ci.yml`, `CHANGELOG.md`

### Returns

One commit on `task/35-2` via `agents-kit commit --role implementer --task 35-2 ...`, and in the final message: the polars version in the fresh venv, the suite totals, and the changelog extraction output.

## Steps (suggested)

1. Edit the two `pyproject.toml` lines and the `ci.yml` matrix line.
2. Update the `### Dependences` entries of the v0.10.6 changelog section.
3. `rm -rf venv && bash scripts/test.sh` in the background; wait for it; run the changelog extractions.
4. Commit through agents-kit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
