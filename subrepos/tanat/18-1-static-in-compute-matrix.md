---
id: 18-1
kind: task
title: static in compute matrix
repo: TanaT            # the code repo this task targets
issue: 18          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 18-static-metric                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-24
updated: 2026-12-24
---

# 18-1: static in compute matrix

## Goal

`AggregationTrajectoryMetric.compute_matrix` includes the static metric (with `static_metric_weight`) in the aggregation, so that `compute_matrix(pool)[i, j] == metric(traj_i, traj_j)` for every pair, in memory and with `store_path`.

## Context

- Issue #18, defect 1 (the repro in the issue shows it). `_compute_matrix_impl` (`src/tanat/metric/trajectory/type/aggregation/metric.py`, ~L373-446) stacks only the per-alias matrices; `__call__` (~L215) appends the static distance and its weight. `_compute_cross_matrix_impl` already has a "step 2" for the static metric: mirror it.
- **Alignment**: `StaticMetric.compute_cross_matrix` (`src/tanat/metric/static/metric.py`, read-only) fills rows in the order of `pool.static_data(fmt="polars")` rows, not in the order of `pool.unique_ids`, and its shape is `len(pool)` while static data may lack some ids. Add one private helper in the aggregation metric, `_compute_static_matrix(pool_rows, pool_cols) -> np.ndarray`, that returns an `(N, M)` float32 matrix whose rows follow `pool_rows.unique_ids` and columns `pool_cols.unique_ids`, matching what `__call__` gives for each pair (check what `__call__` returns for an id with no static row, and do the same). 18-2 reuses this helper for the cross path: do not change `_compute_cross_matrix_impl` in this task.
- Maintainer decision (2026-12-24): `StaticMetric`'s design is not reworked in this sprint; only the aggregation metric changes. The cache key (defect 3) is out of scope.
- Test conventions: `testing.md` in the specs repo. Build the static fixture like the issue's repro: a `StaticMetric(lambda x, y: ...)` on a static column, weight 1.0, with static data whose row order differs from `unique_ids`.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: `compute_cross_matrix` (18-2), `to_config` / cache key, `StaticMetric`, docs, CHANGELOG.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 18-1>
branch: task/18-1, from 18-static-metric
inputs:
  - src/tanat/metric/trajectory/type/aggregation/metric.py
  - tests/metric/trajectory/test_aggregation.py
scope:
  write: [src/tanat/metric/trajectory/type/aggregation/metric.py, tests/metric/trajectory/test_aggregation.py, tests/metric/trajectory/__snapshots__/test_aggregation.ambr]
  read_only: [src/ (other files), tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests   # all pass, existing snapshots unchanged
```

## Output contract

### Criteria

- WHEN an `AggregationTrajectoryMetric` with a `static_metric` computes `compute_matrix(pool)` in memory THEN every cell `[i, j]` equals `metric(traj_i, traj_j)` (same NaN positions, `np.allclose` on the rest)
- WHEN the same metric computes `compute_matrix(pool, store_path=...)` THEN the stored matrix equals the in-memory one
- WHEN the static data rows are not in `unique_ids` order THEN the criteria above still hold (the test uses such data)
- WHEN the metric has no `static_metric` THEN results are unchanged (existing tests and snapshots pass untouched)
- WHEN `git diff 18-static-metric` is read THEN only files in `scope.write` change, and `_compute_cross_matrix_impl` is untouched

### Artifacts

- `src/tanat/metric/trajectory/type/aggregation/metric.py`
- `tests/metric/trajectory/test_aggregation.py`

### Returns

One commit on `task/18-1` via `agents-kit commit --role implementer --task 18-1 ...`.

## Steps (suggested)

1. Write the failing consistency test (matrix vs scalar calls, with static metric).
2. Add `_compute_static_matrix`, append its result and weight to the stack in `_compute_matrix_impl` before aggregation, update the docstring steps.
3. Run the checks, commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
