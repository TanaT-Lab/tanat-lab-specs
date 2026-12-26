---
id: 56-6
kind: task
title: date pools fixture
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-duration-safe-std                # the concept this task ships into
depends_on: [56-5] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-26
updated: 2026-12-26
---

# 56-6: date pools fixture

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

A shared session fixture `sequence_pools_date` gives the three sequence pools
on a `pl.Date` time index, and the describe Date test uses it instead of
building its pools by hand.

## Context

- Maintainer review of PR #66 (concept `56-duration-safe-std`): "why don't
  the tests reuse the existing fixtures?". The test added by 56-4,
  `test_date_index_std_is_duration` in `tests/describe/test_sequence.py`,
  builds its own frame and has an `if/elif` over the three pool builders.
- No fixture has a `Date` time index today. `tests/conftest.py` has two
  variants, each a session-scoped dict `{"interval", "event", "state"}`:
  `sequence_pools_dt` (data `datetime/`) and `sequence_pools_ts`
  (timestep). The new fixture follows the same naming and shape:
  `sequence_pools_date`. The maintainer wants it reusable for later tests.
- Maintainer decision: do **not** add a `date` param to `pools_dict` /
  `stores_dict` (it would rerun much of `tests/` and add snapshots).
- Build it the cheapest way: from `datetime/sequence_main.parquet`
  (`data_dir` fixture), with `start` and `end` cast to `pl.Date`, through
  `add_dataframe`, a few features at most, no static sources. Event uses
  `start` as time column, interval `start`/`end`, state `start`.
  If the cast makes rows collide (same id and same day) and a builder
  rejects it, keep the fix minimal and report it in the Result.
- A pool fixture is session-scoped and must not be mutated: the test only
  calls `describe(fmt="polars")` (no `add_to_static`).
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-6, from 56-duration-safe-std
inputs:
  - commits 5b0bebd, ca701db, 031be66 on 56-duration-safe-std
  - tests/conftest.py (sequence_pools_dt / sequence_pools_ts, data_dir)
scope:
  write:
    - tests/conftest.py                   # add sequence_pools_date (+ its stores if needed) next to the dt/ts ones
    - tests/describe/test_sequence.py     # test_date_index_std_is_duration only, and its now-unused imports
  read_only:
    - src/**
    - tests/** (everything else, snapshots included)
checks:
  - pytest -n auto --import-mode=importlib tests/describe tests/criterion   # project venv, polars 1
  - same command in /home/omni/TanaT-Lab/.worktrees/scratch/p2 with PYTHONPATH=src   # polars 2
```

## Output contract

### Criteria

- WHEN `tests/conftest.py` is read THEN a session-scoped fixture
  `sequence_pools_date` returns `{"interval", "event", "state"}` pools whose
  time index is `pl.Date`, built from the existing `datetime/` data, with a
  docstring in the style of `sequence_pools_dt`.
- WHEN `pools_dict` and `stores_dict` are read THEN their params are still
  `["dt", "ts"]`.
- WHEN `test_date_index_std_is_duration` is read THEN it is parametrized over
  `pool_type`, takes `sequence_pools_date`, builds no frame or pool itself
  (no `if/elif`), and keeps its two asserts (std column dtype is
  `pl.Duration("us")`, no null).
- WHEN the diff is read THEN it touches only those two files; no snapshot
  is added or changed.
- WHEN the two checks run (polars 1 project venv, polars 2 scratch/p2 with
  `PYTHONPATH=src`) THEN both pass; the Result gives both totals.

### Artifacts

- `tests/conftest.py`, `tests/describe/test_sequence.py`

### Returns

One commit on `task/56-6` and the Result section (both totals). If the
Result section cannot be written (write guard), put it in the final message.

## Steps (suggested)

1. In `tests/conftest.py`, next to `sequence_pools_ts`, add
   `sequence_pools_date` (session scope).
2. Rewrite `test_date_index_std_is_duration` on top of it; drop the pool
   imports it no longer needs.
3. Run the two checks (a few minutes each; not the full suite).

## Attempts

> Filled in by the lead-dev, one line per (re)launch: date, outcome,
> correction given. A relaunch only says "read the task"; the spec stays the
> whole contract.

- <YYYY-MM-DD> #1: <outcome> / <correction for next attempt>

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
