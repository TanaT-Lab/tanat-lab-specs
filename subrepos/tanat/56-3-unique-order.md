---
id: 56-3
kind: task
title: unique order
repo: TanaT            # the code repo this task targets
issue: 56          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 56-unique-order                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-23
updated: 2026-12-26
---

# 56-3: unique order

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

Every `.unique()` in `src/tanat` states its order (kept, sorted, or
explicitly irrelevant), so no result depends on polars' unspecified order.

## Context

- Issue #56, point **(d)**, and issue #26 (`timeline()`: legend and draw
  order change between runs, `visualization/sequence/type/timeline/builder.py`
  `_render_intervals` / `_render_events`, `data["__LABEL__"].unique().to_list()`).
- Polars `unique()` never guaranteed order (default `maintain_order=False`),
  under polars 1 either; polars 2's parallel engine makes reordering more
  likely. It does not fail tests today: it makes outputs non-deterministic.
- About 25 `.unique(` calls in `src/` (`grep -rn "\.unique(" src/`): many are
  already sorted right after (`.unique().sort(...)`, `sorted(... .unique() ...)`)
  or only feed a set / membership / a dict; the others need a decision.
- No AST rule (maintainer decision 2026-12-26, same as 56-4, which deleted
  `tests/test_polars_rules.py`): do not recreate that file or add any
  source-scanning test. The per-site table in the Result is the check.
- Builds on main `ce74be1` (concept `56-duration-safe-std`: 56-2, 56-4,
  56-5, 56-6, squash-merged by hand; PR #66). That concept is another MR,
  so it is not a `depends_on` here: `56-unique-order` branches from main,
  which already has it.
- Cost: `maintain_order=True` has a price; use it only where first-appearance
  order is the wanted order. Prefer a sort where a stable order is enough, and
  `maintain_order=False` written out where order is irrelevant.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/56-3, from 56-unique-order
inputs:
  - main at or after ce74be1 (PR #66 content)
  - the .unique( calls in src/tanat
scope:
  write:
    - src/tanat/**/*.py                 # only the .unique( call sites
    - tests/visualization/**            # a determinism test for #26, snapshots only if justified
  read_only:
    - pyproject.toml
    - tests/** (other than the files above)
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `grep -rn "\.unique(" src/tanat` runs on the finished branch THEN
  every hit either has an explicit `maintain_order=` keyword, or is directly
  followed by `.sort(`, or is an argument of `sorted(`; each hit appears in
  the Result's per-site table.
- WHEN the diff is read THEN no file under `tests/` scans the source code
  (no AST or grep rule), and `tests/test_polars_rules.py` does not exist.
- WHEN a call site's result order reaches a user-visible output (legend,
  draw order, rows, ids order, a returned list) THEN its order is
  deterministic (sorted, or `maintain_order=True` where first-appearance
  order is the meaning); WHEN the order is irrelevant (set, membership,
  dict build, count) THEN `maintain_order=False` is written out.
- WHEN `timeline()` is built twice on the same data THEN the legend labels
  and the draw order are identical, in the same order as the colour map
  (sorted labels) — a test covers it (closes #26).
- WHEN `bash scripts/test.sh` runs under polars 1 THEN it passes; any
  snapshot update is limited to outputs whose order was not deterministic
  before, and each one is listed and justified in the Result section.
- WHEN the implementer runs the full suite in the polars 2 venv THEN the
  Result section reports the totals.

### Artifacts

- the updated `.unique(` call sites in `src/tanat/`
- the #26 determinism test under `tests/visualization/`

### Returns

The commit(s) on `task/56-3`, and the Result section with the per-site
decision table (file:line, choice, why) and the polars 1 / 2 totals.

## Steps (suggested)

1. `grep -rn "\.unique(" src/tanat`: list the sites.
2. Decide each site (sort / keep order / irrelevant), smallest change.
3. #26: timeline labels from the sorted list already used by the colour map.
4. Polars 1 suite, then the polars 2 venv suite.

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
