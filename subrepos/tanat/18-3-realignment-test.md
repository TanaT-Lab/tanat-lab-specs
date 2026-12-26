---
id: 18-3
kind: task
title: realignment test
repo: TanaT            # the code repo this task targets
issue: 18          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 18-static-metric                # the concept this task ships into
depends_on: [18-2] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-26
updated: 2026-12-26
---

# 18-3: realignment test

## Goal

The tests of `_compute_static_matrix` really feed static rows out of `unique_ids` order, so a regression in the realignment (`_static_positions`) makes them fail.

## Context

- Issue #18, follow-up to 18-1 and 18-2 (same concept `18-static-metric`, PR #70). Both reviewers reported the same non-blocking point; the maintainer asked to fix it before merge.
- The `static_pool` fixture (`TestStaticMetricMatrix`) and the cross fixture (`TestStaticMetricCrossMatrix`) in `tests/metric/trajectory/test_aggregation.py` claim to store static rows "in reverse of `unique_ids` order". They do not: `StaticStoreMixin.add_static` left-joins the input on the main index, and `get_static_data` (`src/tanat/store/base/static.py`) prepends the main-index id column. `pool.static_data(fmt="polars")` therefore always comes back in index order, and `_static_positions` is the identity in every test.
- Way to really exercise it: in the test, replace `static_data` on the pool instance (`monkeypatch.setattr(pool, "static_data", ...)`) with a function returning the real static frame with its rows shuffled or reversed. `AggregationTrajectoryMetric.__call__` reads each trajectory's own static data, so the scalar reference stays correct.
- Prove the test bites: with `_static_positions` temporarily returning the identity (`src = dst = arange`), the new tests must fail; put the observed failure in *Outcome*. Do not commit that change.
- No source change: `src/` is read-only. If the realignment turns out to be wrong, stop and fill *CLARIFICATION NEEDED*.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`). The machine is heavily loaded: run `tests/metric/trajectory` first, then the full suite once.
- Out of scope: `src/`, other test files, snapshots.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 18-3>
branch: task/18-3, from 18-static-metric
inputs:
  - tests/metric/trajectory/test_aggregation.py
scope:
  write: [tests/metric/trajectory/test_aggregation.py]
  read_only: [src/, tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests/metric/trajectory   # all pass
  - pytest -n auto --import-mode=importlib tests                     # all pass
```

## Output contract

### Criteria

- WHEN the static-matrix tests run THEN at least one test for `compute_matrix` and one for `compute_cross_matrix` (with different row and column ids) get static rows whose order differs from `unique_ids`, and assert equality with the scalar calls
- WHEN `_static_positions` is replaced by the identity mapping THEN those tests fail (reported in *Outcome*, not committed)
- WHEN the fixtures' docstrings and names are read THEN none claims an order the store does not keep
- WHEN `git diff 18-static-metric` is read THEN only `tests/metric/trajectory/test_aggregation.py` changes

### Artifacts

- `tests/metric/trajectory/test_aggregation.py`

### Returns

One commit on `task/18-3` via `agents-kit commit --role implementer --task 18-3 ...`.

## Steps (suggested)

1. Fix the two fixtures' docstrings (no false order claim).
2. Add the shuffled-`static_data` tests for the square and cross paths.
3. Check that they fail with an identity `_static_positions`, revert, run the checks, commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
