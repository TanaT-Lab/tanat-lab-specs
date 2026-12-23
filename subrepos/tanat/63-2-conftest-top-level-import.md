---
id: 63-2
kind: task
title: conftest top level import
repo: TanaT            # the code repo this task targets
issue: 63          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 63-faster-test-suite                # the concept this task ships into
depends_on: [63-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-23
updated: 2026-12-23
---

# 63-2: conftest top level import

## Goal

Move the function-local import in `_build_entity_metric` (`tests/metric/conftest.py`) to the module's top-level imports.

## Context

- Follow-up to 63-1, same MR (PR #64, concept `63-faster-test-suite`), requested by the maintainer in review.
- `_build_entity_metric` starts with `from tanat.metric.entity import L2EntityMetric, HammingEntityMetric`. The import predates 63-1 (it was in the `entity_metric` fixture); 63-1 only moved it into the helper.
- There is no reason for it to be local: the module already imports `tanat.metric.entity.base` at the top, which runs `src/tanat/metric/entity/__init__.py`, and that file already imports every entity metric type. No circular import, no lazy-loading gain.
- No behaviour change: same tests, same ids, same snapshots.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: any other file, any other change in `conftest.py`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 63-2>
branch: task/63-2, from 63-faster-test-suite
inputs:
  - tests/metric/conftest.py
scope:
  write: [tests/metric/conftest.py]
  read_only: [src/, tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests/metric   # all pass, no snapshot change
```

## Output contract

### Criteria

- WHEN `tests/metric/conftest.py` is read THEN `HammingEntityMetric` and `L2EntityMetric` are imported once, in the top-level import block (next to the other `tanat.metric.entity` import), and no `import` statement remains inside any function of the file
- WHEN `git diff 63-faster-test-suite` is read THEN only `tests/metric/conftest.py` changes, and only the import lines
- WHEN `pytest -n auto --import-mode=importlib tests/metric` runs THEN it passes with the same number of tests as before the change and no snapshot is written or reported unused

### Artifacts

- `tests/metric/conftest.py`

### Returns

One commit on `task/63-2` via `agents-kit commit --role implementer --task 63-2 ...`.

## Steps (suggested)

1. Add `from tanat.metric.entity import HammingEntityMetric, L2EntityMetric` to the top-level imports.
2. Delete the import line inside `_build_entity_metric`.
3. Run the check, then commit.

## Attempts

- 2026-12-23 #1: launched

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
