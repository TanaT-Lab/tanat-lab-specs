---
id: 56-2
kind: task
title: duration safe std
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-duration-safe-std                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-23
updated: 2026-12-23
---

# 56-2: duration safe std

> One task = one goal. This file is the **exchange contract** between the
> lead-dev (writer) and the implementer (reader/executor). Do not mix
> several goals in one task. The `mr` is the concept this task ships into:
> one MR tells one story, readable in one sitting. `depends_on` lists the
> tasks that must already be shipped into that concept.
>
> A task's state is `agents-kit status`, never a field here: a dropped task
> gets a `dropped: <YYYY-MM-DD> <reason>` line. Dates are YYYY-MM-DD; `model`
> comes from the crew config.

## Goal

Every standard deviation in `src/tanat` goes through one `std()` utility that
also works on `Duration` columns under polars 2, and a test rule forbids any
other `.std()` call.

## Context

- Issue #56, point **(a)**. Under polars 2.2, `.std()` on a `Duration`
  raises `InvalidOperationError: std operation not supported for dtype
  duration[μs]`. Polars 1 returned a `Duration`.
- Full suite under polars 2.2.0 on main `99e6f24` (after 56-1 / PR #62):
  **85 failed, 4572 passed, all with this one error**. 78 in
  `tests/describe/` (datetime variants only: timestep columns are integers),
  and 7 in `tests/criterion/` (`test_filter_does_not_mutate_original` ×6,
  `test_filter_duration_within_is_stricter`), which call `pool.describe()`.
  The describe snapshots of #56 (c) are in these 78.
- The only `.std()` calls in `src/` today: `src/tanat/sequence/base/_describe.py`
  `_duration_stats_exprs` (`(end - start).std()`, state / interval) and
  `_gap_std_expr` (`time.diff().std()`, event). They are built from settings
  (column names), before any frame is seen; they run through
  `pool.apply(..., by_id=True)` (`sequence/base/pool.py` ~L971, a lazy
  `group_by().agg()`).
- Checked by the lead-dev on a toy frame: `expr.to_physical().std()` then
  `.cast(pl.Int64).cast(pl.Duration(unit))` gives, under polars 2.2, the
  **same value to the microsecond** as polars 1's `Duration.std()`, null for a
  single-row group included.
- The repo is pinned `polars>=1.17,<2` (#57) and CI runs polars 1 only. #35
  will move to polars 2 only after #56. So: polars 1 results must not change
  (CI, snapshots), and polars 2 is verified locally by the implementer.
- 56-1 introduced the pattern to follow: `src/tanat/core/join.py`
  (`left_join()`) and its AST guard in `tests/test_left_join.py`.
- Must stay lazy: no `collect()` of data to pick the dtype; a
  `collect_schema()` or the settings are fine.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-2, from 56-duration-safe-std
inputs:
  - main with PR #62 (56-1) and #64 (parallel test suite)
  - src/tanat/sequence/base/_describe.py and its callers
scope:
  write:
    - src/tanat/core/stats.py           # new: the std() utility
    - src/tanat/sequence/**/*.py        # only to route std through the utility
    - tests/test_polars_rules.py        # new: all AST rules (join moved here + std)
    - tests/test_left_join.py           # only to move its AST guard out
    - tests/test_stats.py               # new: utility test
  read_only:
    - pyproject.toml
    - tests/describe/** (snapshots must not change)
    - tests/** (other than the files above)
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `std(expr, dtype)` from `tanat.core.stats` is used on a `Duration`
  column (any time unit) THEN it returns a `Duration` of the same unit whose
  value equals polars 1's `expr.std()` (integer microseconds / unit
  truncation as polars 1), with null for groups of fewer than 2 values.
- WHEN it is used on a numeric column THEN it is exactly `expr.std()`.
- WHEN it is used THEN the expression stays lazy (no data collected).
- WHEN `tests/test_stats.py` runs THEN it checks the Duration case (several
  units, a one-row group, nulls) against known values, and the numeric case,
  in a `group_by().agg()` on a `LazyFrame`.
- WHEN `tests/test_polars_rules.py` runs THEN it holds the AST rules of the
  repo in one place, one rule per pitfall, sharing one `src/` walker: the
  left-join rule moved from `tests/test_left_join.py` (unchanged behaviour),
  and a new rule that fails, naming file and line, on any `.std(` call in
  `src/tanat/**/*.py` outside `src/tanat/core/stats.py`. Adding a rule takes
  a few lines (a predicate + an allowed file).
- WHEN `describe()` is called on datetime interval / state / event pools
  under polars 1 THEN the output is unchanged: `tests/describe` snapshots are
  not updated.
- WHEN the implementer runs, in a separate venv with polars 2.x
  (e.g. the existing `/home/omni/TanaT-Lab/.worktrees/scratch/p2`, with
  `PYTHONPATH=src`), the full suite THEN the Result section reports the
  totals; the 85 failures above are gone, and any other failure is listed,
  not fixed.

### Artifacts

- `src/tanat/core/stats.py`, `tests/test_stats.py`, `tests/test_polars_rules.py`
- the rewritten std calls in `src/tanat/sequence/`

### Returns

The commit(s) on `task/56-2` and the Result section filled in (polars 1 and
polars 2 totals).

## Steps (suggested)

1. `core/stats.py`: `std(expr, dtype)`. For `pl.Duration`:
   `expr.to_physical().std().cast(pl.Int64).cast(dtype)`; else `expr.std()`.
2. Get the dtype at the call sites lazily: from the settings (datetime vs
   timestep pool, time unit) or from the frame's `collect_schema()`; a
   `datetime` diff or `end - start` is a `Duration` of the column's unit.
3. `tests/test_polars_rules.py`: move the join guard, add the std rule.
4. `bash scripts/test.sh` (polars 1): no change, no snapshot update.
5. Full suite in the polars 2 venv: `pytest -n auto --import-mode=importlib tests/`.

## Attempts

> Filled in by the lead-dev, one line per (re)launch: date, outcome,
> correction given. A relaunch only says "read the task"; the spec stays the
> whole contract.

## Result

> Filled in by the executor, **always**, even on failure. The task's state is
> read by `agents-kit status`; there is no `status` to set in this file. Do
> not delete the contract above.

### Outcome

<what was actually done>

### Artifacts produced

- <path to produced artifacts>

### Opinion / concerns

<honest senior-coder assessment, if any>

### CLARIFICATION NEEDED

<only if blocked: the precise question that must be answered>
