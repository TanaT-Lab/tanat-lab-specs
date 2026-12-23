---
id: 35-1
kind: task
title: require polars 2
repo: TanaT            # the code repo this task targets
issue: 35          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 35-require-polars-2                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-23
updated: 2026-12-23
---

# 35-1: require polars 2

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

TanaT requires polars 2 only (`polars>=2,<3`), so `pip install tanat` installs
polars 2 and CI runs on polars 2 only, with a changelog note for polars 1 users.

## Context

- Issue #35. Decision: no polars 1/2 matrix, no double support (few users, no
  backward compatibility policy). Users who need polars 1 stay on tanat 0.10.5.
- 0.10.5 (#34, #57) pinned `polars>=1.17,<2` in `pyproject.toml` (the only
  polars version reference in the repo, checked with `grep -rn polars` over
  `*.toml *.yml *.yaml *.sh *.txt *.cfg`).
- CI (`.github/workflows/ci.yml`) has no polars reference: it runs
  `bash scripts/test.sh`, which creates `./venv` with
  `pip install -U -e .[test]`. Changing the pin in `pyproject.toml` is
  therefore what moves CI to polars 2 only; `ci.yml` is not touched (#65
  replaces the CI later, and `.github` is out of scope).
- This task starts only once #56 (56-2, 56-3: polars 2 compatibility) is
  merged into main, and once #38 (tanat-utils pin, another lead) is merged,
  since both edit `pyproject.toml`.
- The 0.10.5 changelog already announces it under "Upcoming". The full 0.10.6
  changelog is written in a later task; this task only opens the 0.10.6
  section with its dependency note.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/35-1, from 35-require-polars-2
inputs:
  - main with #56 (56-2, 56-3) and #38 merged
scope:
  write:
    - pyproject.toml        # only the polars dependency line
    - CHANGELOG.md          # only the new 0.10.6 section header and its Dependences entry
  read_only:
    - src/**
    - tests/**
    - scripts/**
    - .github/**
checks:
  - bash scripts/test.sh    # in a fresh venv: rm -rf venv first
```

## Output contract

### Criteria

- WHEN `pyproject.toml` is read THEN the polars dependency is exactly
  `"polars>=2,<3"` and no other dependency line changed.
- WHEN `./venv` is removed and `bash scripts/test.sh` runs THEN the venv gets
  polars 2.x (`python -c "import polars; print(polars.__version__)"` in it
  prints 2.x) and the full suite passes with no snapshot update.
- WHEN `CHANGELOG.md` is read THEN a new top section
  `## [v0.10.6] - Unreleased` sits above `## [v0.10.5]`, with a
  `### Dependences` entry saying that polars 2 is required
  (`polars>=2,<3`), that polars 1 is no longer supported, and that users who
  need polars 1 should stay on tanat 0.10.5 (#35).
- WHEN `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.5` runs THEN it
  prints the 0.10.5 notes only; with `v0.10.6` it prints the new section only.
- WHEN the diff is read THEN it touches `pyproject.toml` and `CHANGELOG.md`
  only.

### Artifacts

- `pyproject.toml`, `CHANGELOG.md`

### Returns

The commit on `task/35-1` and the Result section filled in (polars version in
the fresh venv, suite totals).

## Steps (suggested)

1. `pyproject.toml`: `"polars>=1.17,<2"` -> `"polars>=2,<3"`.
2. `CHANGELOG.md`: add the `## [v0.10.6] - Unreleased` section with the
   Dependences entry, same style as 0.10.5.
3. `rm -rf venv && bash scripts/test.sh` (about 25 min: run it in the
   background); report the polars version and totals.
4. `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.5`, then `v0.10.6`.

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
