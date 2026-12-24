---
id: 18-2
kind: task
title: static in cross matrix
repo: TanaT            # the code repo this task targets
issue: 18          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 18-static-metric                # the concept this task ships into
depends_on: [18-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-24
updated: 2026-12-24
---

# 18-2: static in cross matrix

## Goal

`AggregationTrajectoryMetric.compute_cross_matrix` uses the static metric's cross matrix aligned on both pools' ids, instead of calling `StaticMetric.compute_matrix` with two pools (which raises `TypeError`).

## Context

- Issue #18, defect 2. `_compute_cross_matrix_impl` (`src/tanat/metric/trajectory/type/aggregation/metric.py`, ~L354-358) calls `self._static_metric.compute_matrix(pool_rows, pool_cols)`; `StaticMetric.compute_matrix` takes one pool.
- 18-1 (shipped first into the same concept) added `_compute_static_matrix(pool_rows, pool_cols)`, aligned on `pool_rows.unique_ids` × `pool_cols.unique_ids`: use it here.
- Maintainer decision (2026-12-24): `StaticMetric` is not reworked in this sprint; the cache key (defect 3) is out of scope.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: `StaticMetric`, `to_config`, docs, CHANGELOG.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 18-2>
branch: task/18-2, from 18-static-metric
inputs:
  - src/tanat/metric/trajectory/type/aggregation/metric.py
  - tests/metric/trajectory/test_aggregation.py
scope:
  write: [src/tanat/metric/trajectory/type/aggregation/metric.py, tests/metric/trajectory/test_aggregation.py, tests/metric/trajectory/__snapshots__/test_aggregation.ambr]
  read_only: [src/ (other files), tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests   # all pass
```

## Output contract

### Criteria

- WHEN an `AggregationTrajectoryMetric` with a `static_metric` computes `compute_cross_matrix(pool_a, pool_b)` THEN it raises no error and every cell `[i, j]` equals `metric(pool_a[id_i], pool_b[id_j])`
- WHEN `compute_cross_matrix(pool, pool)` is computed THEN it equals `compute_matrix(pool)`
- WHEN `pool_a` and `pool_b` hold different ids (e.g. two subsets of one pool, static rows in another order) THEN the criteria above still hold
- WHEN the metric has no `static_metric` THEN results are unchanged
- WHEN `git diff 18-static-metric` is read THEN only files in `scope.write` change

### Artifacts

- `src/tanat/metric/trajectory/type/aggregation/metric.py`
- `tests/metric/trajectory/test_aggregation.py`

### Returns

One commit on `task/18-2` via `agents-kit commit --role implementer --task 18-2 ...`.

## Steps (suggested)

1. Write the failing tests (cross matrix vs scalar calls, cross(pool, pool) vs matrix).
2. Replace the call with `self._compute_static_matrix(pool_rows, pool_cols)`.
3. Run the checks, commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
