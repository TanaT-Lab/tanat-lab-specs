---
id: 56-4
kind: task
title: std dtype from metadata
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-duration-safe-std                # the concept this task ships into
depends_on: [56-2] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 56-4: std dtype from metadata

> **Résumé mainteneur.**
> Problème : 56-2 déduit le dtype de `std` d'un schéma (`_dtype_of` + `collect_schema()`) et ajoute une règle AST inutile.
> Solution : le dtype vient de `metadata.time_index` (`Duration(unit or "us")` si datetime). On retire le schéma et `tests/test_polars_rules.py`, on remet `tests/test_left_join.py` comme sur main et on ajoute un test describe sur un index `Date`.
> À vérifier : aucun `collect_schema()`/`_dtype_of` dans describe, snapshots polars 1 inchangés, totaux polars 2 dans Result.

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

Describe's `std` calls take their dtype from `metadata.time_index` instead of
a collected schema, and the AST rule file added by 56-2 is dropped.

## Context

- Maintainer review of PR #66 (task 56-2, concept `56-duration-safe-std`).
  Motto: simple, concise, reuse the existing code.
- `src/tanat/core/stats.py` (`std(expr, dtype)`) and `tests/test_stats.py`
  stay **exactly** as they are.
- `TimeIndexInfo` (`src/tanat/metadata/sequence.py`) already has
  `is_datetime: bool` and `unit: str | None`. A `Date` index has
  `unit=None`. Under polars 2.1/2.2, `Date - Date` and `Date.diff()` are
  `Duration("us")`. So the dtype is `pl.Duration(unit or "us")` when
  `is_datetime`. Otherwise pass any non-Duration dtype (e.g. `pl.Float64`)
  so `std` returns plain `expr.std()`.
- No AST rule: a raw `.std()` on a Duration fails loudly under polars 2 and
  the describe tests catch it. 56-2 moved the raw-left-join ban out of
  `tests/test_left_join.py` and into `tests/test_polars_rules.py`. The
  version on main still has it, so restoring the file from main brings the
  ban back.
- No describe test covers a `Date` time index today; the maintainer wants one.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-4, from 56-duration-safe-std
inputs:
  - the 56-2 commit 5b0bebd on 56-duration-safe-std
  - TimeIndexInfo in src/tanat/metadata/sequence.py
scope:
  write:
    - src/tanat/sequence/base/_describe.py
    - src/tanat/sequence/base/pool.py          # _describe_exprs only
    - src/tanat/sequence/base/sequence.py      # _describe_exprs / _exprs_for_describe only
    - src/tanat/sequence/type/event/sequence.py
    - src/tanat/sequence/type/interval/sequence.py
    - src/tanat/sequence/type/state/sequence.py
    - tests/test_polars_rules.py               # delete
    - tests/test_left_join.py                  # restore from main, byte for byte
    - tests/describe/test_sequence.py          # one Date test
    - tests/describe/__snapshots__/**          # only the new Date test's snapshot, if any
  read_only:
    - src/tanat/core/stats.py
    - tests/test_stats.py
    - src/tanat/metadata/**
    - tests/conftest.py
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `_describe_exprs` runs (in `sequence/base/pool.py` and
  `sequence/base/sequence.py`) THEN it passes `self.metadata.time_index` to
  `_exprs_for_describe`, and describe calls no `collect_schema()`.
- WHEN `_exprs_for_describe` / `_duration_stats_exprs` / `_gap_std_expr`
  build a std THEN they call `std(expr, dtype)` with
  `dtype = pl.Duration(time_index.unit or "us")` if `time_index.is_datetime`,
  else a non-Duration dtype. One small helper in `_describe.py` makes that
  choice; the call sites do not repeat it.
- WHEN `_describe.py` is read THEN `_dtype_of` is gone and it imports
  `from ...core.stats import std` (relative, like `criterion/type/pattern.py`).
- WHEN the branch is diffed against main THEN `tests/test_polars_rules.py`
  does not exist and `tests/test_left_join.py` is identical to main. When it
  is diffed against 56-2, `core/stats.py` and `tests/test_stats.py` are
  unchanged.
- WHEN `describe()` runs on a pool with a `Date` time index THEN a new test in
  `tests/describe/test_sequence.py` covers it. The test passes under polars 1
  and polars 2, and asserts that the std column (`gap_std` or
  `duration_std`) has a `Duration` dtype.
- WHEN `bash scripts/test.sh` runs under polars 1 THEN it passes with **no**
  change to existing describe snapshots.
- WHEN the full suite runs in the polars 2 venv
  (`/home/omni/TanaT-Lab/.worktrees/scratch/p2/bin/python -m pytest`) THEN
  the Result section reports its totals (passed / failed) and lists any
  failure that is not a known, unrelated polars 2 issue.

### Artifacts

- the edited describe code (6 `src/` files above)
- `tests/test_polars_rules.py` deleted, `tests/test_left_join.py` restored
- the `Date` describe test

### Returns

The commit(s) on `task/56-4`, and the Result section with the polars 1 and
polars 2 totals.

## Steps (suggested)

1. `git checkout main -- tests/test_left_join.py`; `git rm tests/test_polars_rules.py`.
2. In `_describe.py`: drop `_dtype_of`, switch to the relative import, and
   add one helper `time_index -> dtype`. `_duration_stats_exprs` and
   `_gap_std_expr` take `time_index` instead of `schema`.
3. Replace `schema` by `time_index` in the three `_exprs_for_describe`, the
   abstract signature, and both `_describe_exprs`.
4. Add the `Date` describe test. Build a small pool in the test, with the
   smallest data that gives at least two gaps / durations per sequence.
5. Polars 1 suite, then the polars 2 venv suite.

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
