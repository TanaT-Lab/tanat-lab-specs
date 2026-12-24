---
id: 1-2
kind: task
title: fixture package
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-2: fixture package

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

A small Python package under `tests/fixture-package/` that every reusable
workflow can run on: tests, lint, build, release notes and docs.

## Context

- Issue TanaT-Lab/.github#1; conventions in `main.md` (this folder).
- The self-test (task 1-9) calls each reusable workflow with
  `working-directory: tests/fixture-package`. The fixture must look like a
  TanaT-Lab package (src layout, `test` and `doc` extras, a CHANGELOG in
  TanaT's format) but stay tiny: CI time and no outside dependency beyond
  pytest, pytest-xdist, pytest-cov and sphinx.
- It is never published: name it `tanat-ci-fixture`, static version `0.1.0`
  (no hatch-vcs, so it builds without tags).
- It must pass the shared ruff config of task 1-3 (default ruff rules
  `E4, E7, E9, F`, line length 88, black-compatible format).
- Out of scope: the workflows themselves.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-2, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/pyproject.toml (read only, for the layout and extras)
  - /home/omni/TanaT-Lab/TanaT/CHANGELOG.md (read only, for the header format)
scope:
  write:
    - tests/fixture-package/**
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - cd tests/fixture-package && python3 -m venv /tmp/fx && /tmp/fx/bin/pip install -q ".[test,doc]" && /tmp/fx/bin/pytest -n auto --import-mode=importlib --cov=. --cov-report=xml tests
  - cd tests/fixture-package && /tmp/fx/bin/sphinx-build -b html docs public
  - cd tests/fixture-package && uvx --from build pyproject-build && uvx twine check dist/*
  - cd tests/fixture-package && uvx ruff format --check . && uvx ruff check --select E4,E7,E9,F .
```

## Output contract

### Criteria

- WHEN the package is installed with `.[test]` and pytest runs with
  `-n auto --import-mode=importlib --cov=. --cov-report=xml` on `tests/`
  THEN two or three tests pass and `coverage.xml` is written.
- WHEN it is installed with `.[doc]` and `sphinx-build -b html docs public`
  runs THEN `public/index.html` exists and the build has no warning.
- WHEN it is built (`python -m build`) THEN an sdist and a wheel named
  `tanat_ci_fixture-0.1.0*` are produced and `twine check` passes.
- WHEN `ruff format --check` and `ruff check --select E4,E7,E9,F` run THEN
  both pass.
- WHEN `CHANGELOG.md` is read THEN it has, in TanaT's format, an
  `## [Unreleased]` section, then `## [v0.1.0] - December 2026` with at least
  one `### Added` item, then `## [v0.0.1] - June 2026`: the release dry run
  for `v0.1.0` must show only the v0.1.0 items.
- WHEN the tree is listed THEN it holds only: `pyproject.toml`, `README.md`
  (one paragraph: a CI fixture, never published), `CHANGELOG.md`,
  `src/tanat_ci_fixture/__init__.py` (one or two small functions),
  `tests/test_*.py`, `docs/conf.py`, `docs/index.rst`, and a `.gitignore` for
  build outputs (`dist/`, `public/`, `coverage.xml`, `.coverage`).

### Artifacts

- `tests/fixture-package/**`

### Returns

The commit on `task/1-2`, and the Result section with the output of the four
checks.

## Steps (suggested)

1. `pyproject.toml` with hatchling, `requires-python = ">=3.10"`, extras
   `test` and `doc`.
2. The module, its tests, the docs, the CHANGELOG, the README.
3. Run the checks; nothing generated is committed.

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
