---
id: 12-1
kind: task
title: ruff reformat
repo: tanat-utils            # the code repo this task targets
issue: 12          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 12-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-26
updated: 2026-12-26
---

# 12-1: ruff reformat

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

The code passes the shared lint job (`ruff format --check` and `ruff check`,
ruff 0.17.8, shared `ruff.toml`), with the one-time reformat in its own
commit listed in `.git-blame-ignore-revs`.

## Context

- Issue tanat-utils#12 (milestone v0.1.2), sub-issue of TanaT-Lab/.github#1.
  Task 12-2 (same MR, in parallel) rewrites `ci.yml` to call the shared
  `lint.yml`; this task makes the code pass it.
- The shared `lint.yml@v1` runs ruff 0.17.8. The repo has no ruff config of
  its own, so the shared `ruff.toml` applies. Its content (do not add a ruff
  config to this repo):
  ```toml
  line-length = 88
  target-version = "py310"
  [format]
  [lint]
  select = ["E4", "E7", "E9", "F"]
  ```
  These are ruff's defaults (target-version is inferred from
  `requires-python = ">=3.10"`), so a plain `ruff format` / `ruff check`
  without `--config` gives the same result as CI.
- Measured on `main` (58e7b55): `ruff format --check` reports 1 file
  (`src/tanat_utils/registrable/mixin.py`, one signature joined on one line);
  `ruff check` reports 3 errors, 2 of them unused imports (`pytest` in a
  test file). Fix the lint errors by hand or with `ruff check --fix`; no
  `--unsafe-fixes` without reading the change; no `# noqa` unless the import
  is a deliberate re-export (then say so in the Result).
- `.pre-commit-config.yaml` runs black 24.4.2. black and `ruff format` can
  disagree; contributors must run the formatter CI checks. Replace black
  with the `astral-sh/ruff-pre-commit` hooks `ruff-format` and `ruff`
  (`ruff-check` id if that version names it so), rev `v0.17.8`.
- `.git-blame-ignore-revs` must hold the **full** SHA of the reformat commit.
  The concept MR is merged with a merge commit, so the SHA stays valid.
- Motto: simple and lazy; no extra rules, no new config.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-utils
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/12-1, from 12-shared-ci
inputs:
  - ruff 0.17.8 (e.g. `uvx ruff@0.17.8`)
scope:
  write:
    - src/**
    - tests/**
    - .git-blame-ignore-revs
    - .pre-commit-config.yaml
  read_only:
    - pyproject.toml
    - .github/**
    - scripts/**
checks:
  - uvx ruff@0.17.8 format --check .
  - uvx ruff@0.17.8 check .
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `uvx ruff@0.17.8 format --check .` and `uvx ruff@0.17.8 check .` run
  at the root THEN both exit 0.
- WHEN the task's commits are listed THEN there are exactly two, in order:
  (1) `style: ruff format` containing only the output of `ruff format .`,
  no other change; (2) a commit with the lint fixes, the new
  `.git-blame-ignore-revs` and the pre-commit change.
- WHEN `.git-blame-ignore-revs` is read THEN it lists the full 40-char SHA
  of commit (1) with a `#` comment line above it saying what it is, and
  `git blame --ignore-revs-file .git-blame-ignore-revs` on the reformatted
  file runs without error.
- WHEN `.pre-commit-config.yaml` is read THEN black is gone and the
  ruff-pre-commit hooks (format and check) at `v0.17.8` replace it.
- WHEN the diff is read THEN no ruff config was added (no `ruff.toml`, no
  `[tool.ruff]` in `pyproject.toml`) and no behaviour change in `src/`.
- WHEN `bash scripts/test.sh` runs THEN it passes.

### Artifacts

- reformatted `src/` / `tests/` files, `.git-blame-ignore-revs`,
  `.pre-commit-config.yaml`

### Returns

The two commits on `task/12-1`, and the Result section with the output of
the three checks.

## Steps (suggested)

1. `uvx ruff@0.17.8 format .`; commit alone as `style: ruff format`.
2. `uvx ruff@0.17.8 check .`; fix the 3 errors (read each).
3. Write `.git-blame-ignore-revs` with the full SHA of step 1
   (`git rev-parse HEAD` right after it).
4. Swap black for ruff-pre-commit in `.pre-commit-config.yaml`.
5. Run the checks; commit.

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
