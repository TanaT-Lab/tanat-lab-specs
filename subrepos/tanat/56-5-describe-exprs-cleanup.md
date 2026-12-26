---
id: 56-5
kind: task
title: describe exprs cleanup
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-duration-safe-std                # the concept this task ships into
depends_on: [56-4] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-26
updated: 2026-12-26
---

# 56-5: describe exprs cleanup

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

Describe builds its expressions through the `_exprs_for_describe` classmethod
only: the two one-line `_describe_exprs` wrappers and the unused
`TimeIndexInfo` import in `pool.py` are removed, with no behaviour change.

## Context

- Maintainer review of PR #66 (56-2 + 56-4, concept `56-duration-safe-std`),
  two line comments:
  - `src/tanat/sequence/base/pool.py:46`: "not used". 56-4 added
    `from ...metadata.sequence import TimeIndexInfo` under `if TYPE_CHECKING:`;
    nothing in `pool.py` uses the name.
  - `src/tanat/sequence/base/sequence.py:595`: keep 2 functions or 1?
- The classmethod `_exprs_for_describe(cls, settings, time_index)` stays: the
  pool has no sequence instance and calls it on `self._target_seq_cls`, and
  event / interval / state override it.
- `_describe_exprs(self)` exists twice (`Sequence` in `sequence.py`,
  `SequencePool` in `pool.py`). Each is a one-line forward to the classmethod
  and has one caller, the `_describe_result` of the same class. Nothing else
  in `src/` or `tests/` uses it (checked with `git grep`).
- Motto: simple, concise, a dev is lazy. Behaviour must not change.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-5, from 56-duration-safe-std
inputs:
  - commits 5b0bebd (56-2) and ca701db (56-4) on 56-duration-safe-std
scope:
  write:
    - src/tanat/sequence/base/pool.py       # TYPE_CHECKING import, _describe_exprs, _describe_result only
    - src/tanat/sequence/base/sequence.py   # _describe_exprs, _describe_result only
  read_only:
    - src/**  (everything else)
    - tests/**
checks:
  - pytest -n auto --import-mode=importlib tests/describe tests/criterion   # project venv, polars 1
  - same command in /home/omni/TanaT-Lab/.worktrees/scratch/p2 with PYTHONPATH=src   # polars 2
```

## Output contract

### Criteria

- WHEN `pool.py` is read THEN it no longer imports `TimeIndexInfo`.
- WHEN `git grep _describe_exprs -- src tests` runs THEN it finds nothing.
- WHEN `Sequence._describe_result` and `SequencePool._describe_result` are
  read THEN each calls `_exprs_for_describe(self.settings,
  self.metadata.time_index)` directly (on `type(self)` and on
  `self._target_seq_cls` respectively), with the rest unchanged.
- WHEN the diff is read THEN it touches only the lines above, in those two
  files: no other refactor, no test or snapshot change.
- WHEN `tests/describe` and `tests/criterion` run under polars 1 (project
  venv) and polars 2 (scratch/p2, `PYTHONPATH=src`) THEN both pass with no
  snapshot update; the Result section gives the totals for both.

### Artifacts

- `src/tanat/sequence/base/pool.py`, `src/tanat/sequence/base/sequence.py`

### Returns

One commit on `task/56-5` and the Result section (both totals). If the
Result section cannot be written (write guard), put it in the final message.

## Steps (suggested)

1. Delete the `TimeIndexInfo` line under `TYPE_CHECKING` in `pool.py`.
2. In both files, delete `_describe_exprs` and inline its one-line body in
   `_describe_result`.
3. `git grep _describe_exprs -- src tests` must be empty.
4. Run the two checks (a few minutes each; the full suite is not needed).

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
