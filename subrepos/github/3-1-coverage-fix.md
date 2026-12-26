---
id: 3-1
kind: task
title: coverage fix
repo: tanat-lab-github            # the code repo this task targets
issue: 3          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 3-v1-0-1                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-26
updated: 2026-12-26
---

# 3-1: coverage fix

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

The test workflow measures coverage of `src/` layout packages, and the
self-test fails when coverage drops to 0 %.

## Context

- Issue TanaT-Lab/.github#3 (v1.0.1, no interface change); conventions in
  `main.md` (this folder).
- Bug: `test.yml` installs the package non-editable
  (`python -m pip install "$SPEC"`), so in a `src/` layout the tests import
  from site-packages and `--cov="$COV_SOURCE"` measures nothing ("No data was
  collected", 0 % on Codecov). Seen on tanat-utils v0.1.2.
- Fix decided by the human: `python -m pip install -e "$SPEC"`.
- The fixture (`tests/fixture-package`) is already `src/` layout. The
  self-test guards the fix with the existing `pytest-args` input: pytest-cov's
  `--cov-fail-under` fails the run under a threshold.
- `PYTEST_ARGS` is split by the shell on purpose: several options are fine.
- Also fix the caller snippet in the header of `publish.yml`: it says
  `needs: [test, coverage]`, there is no `coverage` job; the README uses
  `needs: [lint, test]`.
- Out of scope: new inputs, README changes, the fixture's `[tool.ruff]`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/3-1, from 3-v1-0-1
inputs:
  - .github/workflows/test.yml
  - .github/workflows/selftest.yml
  - .github/workflows/publish.yml
scope:
  write:
    - .github/workflows/test.yml
    - .github/workflows/selftest.yml
    - .github/workflows/publish.yml
  read_only:
    - tests/fixture-package/**
    - README.md
checks:
  - uvx --from actionlint-py actionlint .github/workflows/test.yml .github/workflows/selftest.yml .github/workflows/publish.yml
  - cd tests/fixture-package && python -m venv /tmp/fx && /tmp/fx/bin/pip install -q -e ".[test]" && /tmp/fx/bin/pytest -n auto --import-mode=importlib --cov=src/tanat_ci_fixture --cov-fail-under=50 tests
```

## Output contract

### Criteria

- WHEN `test.yml` installs the package THEN it runs
  `python -m pip install -e "$SPEC"` (the `SPEC` logic and every input are
  unchanged).
- WHEN the self-test's `test` job calls `test.yml` THEN it passes
  `cov-source: src/tanat_ci_fixture` and
  `pytest-args: "-n auto --import-mode=importlib --cov-fail-under=50"`, with a
  one-line comment saying it guards against 0 % coverage (issue #3).
- WHEN the fixture's tests run with an editable install THEN coverage is
  above 50 % and the run passes; WHEN they run with a non-editable install
  THEN the run fails on the threshold (state both results in the Result).
- WHEN the header of `publish.yml` is read THEN the caller snippet says
  `needs: [lint, test]`, as the README does.
- WHEN actionlint runs on the three files THEN it reports nothing.

### Artifacts

- `.github/workflows/test.yml`, `.github/workflows/selftest.yml`,
  `.github/workflows/publish.yml`

### Returns

The commit on `task/3-1`, and the Result section with actionlint's output and
the coverage totals of both local runs (editable and non-editable).

## Steps (suggested)

1. Change the install line in `test.yml`.
2. Add the two `with:` entries to the self-test `test` job.
3. Fix the `publish.yml` snippet.
4. Run the checks, then the non-editable run to see it fail.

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
