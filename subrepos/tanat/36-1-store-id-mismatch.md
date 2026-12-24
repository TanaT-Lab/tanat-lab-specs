---
id: 36-1
kind: task
title: store id mismatch
repo: TanaT            # the code repo this task targets
issue: 36          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 36-store-id-mismatch                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-24
updated: 2026-12-24
---

# 36-1: store id mismatch

## Goal

`open_or_create_matrix` raises an explicit `ValueError` instead of silently wiping a stored matrix whose ids or shape differ from the current pool, when `resume=True`.

## Context

- Issue #36 (from #23): `compute_matrix(pool)` then `compute_matrix(pool.subset(...))` with the same `store_path` silently overwrites the first matrix.
- All disk-backed paths go through `open_or_create_matrix` in `src/tanat/metric/_storage.py` (called by `metric/sequence/base.py` and `metric/trajectory/base.py`). Today `_parse_and_validate_metadata` returns `(None, None)` on any mismatch, and the caller wipes.
- Decision of the maintainer (2026-12-24):
  - ids or shape differ from `metadata.json` AND `storage.resume` is `True` → `ValueError`.
  - `resume=False` → wipe and recompute as today (explicit request to overwrite).
  - only `metric_config` differs (same ids, same shape) → wipe and recompute as today (cache invalidation; #18 relies on it).
  - missing, unreadable or corrupted files → fresh matrix as today.
- The error message names the store path and says how to proceed: use another `store_path`, or pass `resume=False` to overwrite.
- `tests/metric/test_storage.py::test_ids_mismatch_wipes` encodes the old behaviour: turn it into the `ValueError` test and add the shape and `resume=False` cases.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: the metric classes, `compute_metric_config`, docs, CHANGELOG.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 36-1>
branch: task/36-1, from 36-store-id-mismatch
inputs:
  - src/tanat/metric/_storage.py
  - tests/metric/test_storage.py
scope:
  write: [src/tanat/metric/_storage.py, tests/metric/test_storage.py, tests/metric/__snapshots__/test_storage.ambr]
  read_only: [src/, tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests   # all pass
```

## Output contract

### Criteria

- WHEN a matrix is stored for ids `[a, b, c]` and `open_or_create_matrix` is called on the same path with ids `[a, b]` and `resume=True` THEN it raises `ValueError`, the message contains the store path, and `matrix.dat`, `metadata.json`, `progress.json` are left unchanged on disk
- WHEN the same ids are given in another order with `resume=True` THEN it raises `ValueError` (ids are order-sensitive)
- WHEN the ids differ and `resume=False` THEN a fresh matrix is created for the new ids, as before
- WHEN only `metric_config` differs THEN the matrix is wiped and recreated with no error, as before
- WHEN a metadata file is missing or not valid JSON THEN a fresh matrix is created with no error, as before
- WHEN `TrajectoryMetric.compute_matrix(pool, store_path=p)` then `compute_matrix(pool.subset(...), store_path=p)` run THEN the second call raises `ValueError` (end-to-end test, also for a sequence metric)
- WHEN `git diff 36-store-id-mismatch` is read THEN only the files in `scope.write` change

### Artifacts

- `src/tanat/metric/_storage.py`
- `tests/metric/test_storage.py`

### Returns

One commit on `task/36-1` via `agents-kit commit --role implementer --task 36-1 ...`.

## Steps (suggested)

1. Make the metadata check distinguish "ids/shape mismatch" from other failures (e.g. return a reason, or check ids/shape in `open_or_create_matrix` before wiping).
2. Raise `ValueError` before any wipe when ids/shape differ and `storage.resume` is `True`; document it in the `Raises:` section of the docstring.
3. Update `test_ids_mismatch_wipes`, add the cases above, run the checks, commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
