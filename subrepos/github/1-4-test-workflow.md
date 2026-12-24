---
id: 1-4
kind: task
title: test workflow
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-4: test workflow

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

A reusable test workflow: a Python version matrix running pytest with
pytest-xdist and coverage, with an optional Codecov upload.

## Context

- Issue TanaT-Lab/.github#1; follow the conventions in `main.md` (this
  folder).
- Today TanaT and tanat-utils run `bash scripts/test.sh` on Python 3.10 and
  3.13 (`fail-fast: false`); that script makes a venv and runs
  `pytest -vv -n auto --import-mode=importlib --cov=. --cov-report=xml
  --cov-report=term tests/`. On a tag, a separate job reruns it on 3.13 and
  uploads `coverage.xml` with `codecov/codecov-action@v4`
  (`fail_ci_if_error: false`). The shared workflow installs the package
  itself and calls pytest directly.
- Out of scope: `scripts/test.sh` in the package repos.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-4, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.github/workflows/ci.yml (read only)
  - /home/omni/TanaT-Lab/TanaT/scripts/test.sh (read only)
scope:
  write:
    - .github/workflows/test.yml
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - uvx --from actionlint-py actionlint .github/workflows/test.yml
```

## Output contract

### Criteria

- WHEN the inputs are read THEN they are: `working-directory` (default `.`),
  `python-versions` (string holding a JSON list, default
  `'["3.10", "3.13"]'`), `extras` (default `test`), `test-path` (default
  `tests`), `pytest-args` (default `-n auto --import-mode=importlib`),
  `cov-source` (default `.`), `codecov` (boolean, default `false`),
  `codecov-python` (default `"3.13"`); optional secret `CODECOV_TOKEN`.
- WHEN called THEN a matrix job over `fromJSON(inputs.python-versions)`
  (`fail-fast: false`) checks out the caller with `fetch-depth: 0`, sets up
  that Python with pip cache, installs `".[<extras>]"`, and runs
  `pytest -vv <pytest-args> --cov=<cov-source> --cov-report=xml
  --cov-report=term <test-path>` in `working-directory`.
- WHEN `codecov` is true THEN only the matrix entry equal to
  `codecov-python` uploads `<working-directory>/coverage.xml` with
  `codecov/codecov-action@v4`, `fail_ci_if_error: false`, the token passed
  when set. WHEN `codecov` is false THEN no upload step runs.
- WHEN `extras` is empty THEN the package is installed with no extra.
- WHEN actionlint runs THEN it reports nothing.
- WHEN the header comment is read THEN it lists the inputs and the secret,
  and shows a caller snippet that sets `codecov` on tags only.

### Artifacts

- `.github/workflows/test.yml`

### Returns

The commit on `task/1-4`, and the Result section with actionlint's output.

## Steps (suggested)

1. Write the workflow from TanaT's `test` and `coverage` jobs.
2. Run actionlint.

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
