---
id: 56-1
kind: task
title: left join utility
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-left-join-utility                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-22
updated: 2026-12-22
---

# 56-1: left join utility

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

Every left join in `src/tanat` goes through one `left_join()` utility that
always passes `maintain_order="left"`, and a test forbids any other
`.join(..., how="left")`.

## Context

- Issue #56, point **(e)** only. Under polars 2, a *lazy* left join no longer
  keeps the left row order (an eager one still does). TanaT often uses a join
  result by position, which gives wrong results with no error. Example:
  `src/tanat/zeroing/base.py:183` builds the T0 table with a lazy left join;
  this makes `TestT0PropagationPersist` (tests/conversion/test_state.py,
  test_event.py, test_interval.py) fail under polars 2.
- PR #31 (merged into `main` before this task starts) added
  `maintain_order="left"` by hand on 5 joins and pinned `polars>=1.17`
  (the first version with `maintain_order` on `join`). It also added
  `tests/test_row_order.py`. Those 5 joins must also move to the utility.
- Out of scope (later tasks of #56): (a) `std` on duration in `describe()`,
  (b) chi2 / aggregation `ShapeError`, (c) describe snapshots, (d) `unique()`
  order (#26). Do not touch them, even if you see them fail under polars 2.
- Starting list of left joins (line numbers on `main` before #31; re-check
  with a search, the AST test is the authority):
  - `zeroing/base.py:183`, `zeroing/type/direct.py:96`
  - `sequence/base/pool.py` (~1082, ~1604, ~1615, ~1875: the chained
    `.join(bins_df, how="cross").join(df, ..., how="left")`)
  - `sequence/base/view_mixin.py:677`
  - `trajectory/pool.py` (~886, ~1877)
  - `visualization/sequence/base/builder.py:~336`,
    `visualization/sequence/base/utils.py:317`
  - `criterion/type/pattern.py:~345`, `criterion/type/rank.py:268` (#31)
  - `metric/sequence/type/chi2/metric.py:96`
  - `store/base/static.py:134`, `store/sequence/store.py:554`,
    `store/sequence/builder/base.py` (~424, ~456, ~611),
    `store/trajectory/builder.py` (~495, ~514) — partly #31
- Polars 1 behaviour must not change: eager joins already kept left order,
  and lazy ones did in practice; `maintain_order="left"` only makes it a
  guarantee.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-1, from 56-left-join-utility
inputs:
  - main with PR #31 merged
  - the left joins listed in Context
scope:
  write:
    - src/tanat/core/join.py            # new: the utility
    - src/tanat/**/*.py                 # only to replace left joins by left_join()
    - tests/test_left_join.py           # new: utility test + AST guard
    - tests/test_row_order.py           # only if an import or comment must follow the move
  read_only:
    - pyproject.toml
    - tests/** (other than the files above)
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `tanat.core.join.left_join(left, right, on=..., ...)` is called with
  two `pl.LazyFrame` THEN it returns a `pl.LazyFrame` equal to
  `left.join(right, ..., how="left", maintain_order="left")`.
- WHEN it is called with two `pl.DataFrame` THEN it returns a `pl.DataFrame`
  with the same guarantee.
- WHEN the caller passes `how` or `maintain_order` THEN `left_join` raises
  `TypeError` (the utility owns both arguments); every other keyword
  (`on`, `left_on`, `right_on`, `suffix`, `coalesce`, `validate`, …) is
  forwarded unchanged.
- WHEN `tests/test_left_join.py` runs THEN a test checks, in lazy and eager
  mode, that the result keeps the left order on a frame whose left keys are
  not sorted and whose right side is in a different order (with enough rows
  that an unordered hash join would show it, e.g. a few thousand), including
  left keys missing from the right (null-filled rows stay in place).
- WHEN `tests/test_left_join.py` runs THEN a test parses every
  `src/tanat/**/*.py` with `ast` and fails, naming file and line, on any call
  `<expr>.join(...)` with keyword `how="left"` outside
  `src/tanat/core/join.py`.
- WHEN the AST guard runs on the finished branch THEN it finds no offender,
  and `grep -rn 'how="left"' src/` only matches `src/tanat/core/join.py`.
- WHEN a former left join is rewritten THEN its other arguments (`on`,
  `left_on`/`right_on`, `suffix`, `coalesce`, …) are kept, and the
  hand-written `maintain_order="left"` of #31 is removed (the utility sets
  it); comments explaining why order matters may stay.
- WHEN `bash scripts/test.sh` runs under the repo's polars 1 venv THEN the
  suite result is the same as on the concept branch before the task (no new
  failure, no snapshot change).
- WHEN the implementer runs, in a separate local venv with polars 2.x
  (`pip install -e . "polars>=2"`, not committed), the
  `TestT0PropagationPersist` classes of tests/conversion/ THEN the Result
  section reports pass/fail per class and the polars version; other polars 2
  failures unrelated to joins are listed, not fixed.

### Artifacts

- `src/tanat/core/join.py` with `left_join()` (typed for `DataFrame` and
  `LazyFrame`, short docstring saying why it exists)
- the rewritten call sites in `src/tanat/`
- `tests/test_left_join.py`

### Returns

The commit(s) on `task/56-1`, and the Result section filled in, with the
polars 2 `TestT0PropagationPersist` report.

## Steps (suggested)

1. Write `src/tanat/core/join.py`: `left_join(left, right, **kwargs)`,
   refuse `how` / `maintain_order`, call
   `left.join(right, how="left", maintain_order="left", **kwargs)`.
2. Write `tests/test_left_join.py` (order test, lazy + eager; AST guard).
   Run it: the guard lists every offender.
3. Replace each offender with `left_join(...)`; for a chained call such as
   `a.join(b, how="cross").join(c, ..., how="left")`, wrap the left side:
   `left_join(a.join(b, how="cross"), c, ...)`.
4. `bash scripts/test.sh` (polars 1): same result as before.
5. Polars 2 venv outside the repo tree (or a gitignored path): run
   `pytest --import-mode=importlib tests/conversion -k TestT0PropagationPersist`
   and `tests/test_left_join.py`; report in Result.

## Attempts

> Filled in by the lead-dev, one line per (re)launch: date, outcome,
> correction given. A relaunch only says "read the task"; the spec stays the
> whole contract.

## Result

> Filled in by the executor, **always**, even on failure. The task's state is
> read by `agents-kit status`; there is no `status` to set in this file. Do
> not delete the contract above.

### Outcome

(Filled in by the lead-dev from the implementer's and reviewer's reports, 2026-12-23.)
`left_join()` added in `src/tanat/core/join.py` and used at every left join in
`src/tanat/` (the 5 joins of #31 included, their hand-written `maintain_order`
removed). `tests/test_left_join.py`: lazy and eager order tests, keyword tests,
AST guard. Shipped in PR #62 (commit b338c27), reviewer verdict: approve.
Polars 1: CI green on the full suite. Polars 2.2.0 (local venv):
`TestT0PropagationPersist` 6/6 pass (6/6 fail before). Full suite under polars
2.2.0 on main 99e6f24: 85 failed, 4572 passed, all `std` on `Duration` (see 56-2).

### Artifacts produced

- `src/tanat/core/join.py`, `tests/test_left_join.py`, rewritten call sites in `src/tanat/`

### Opinion / concerns

Two chained call sites use `.pipe(left_join, ...)` (reviewer: fine, plain call
reads better). The order test was not checked to fail without `maintain_order`.

### CLARIFICATION NEEDED

None.
