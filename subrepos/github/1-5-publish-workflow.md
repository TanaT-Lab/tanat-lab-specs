---
id: 1-5
kind: task
title: publish workflow
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-5: publish workflow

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

A reusable publish workflow that builds and checks the package, then
uploads it to PyPI, with a dry run that stops before the upload.

## Context

- Issue TanaT-Lab/.github#1; follow the conventions in `main.md` (this
  folder).
- Today TanaT and tanat-utils build with `python -m build`, then
  `twine upload dist/*` with `TWINE_USERNAME=__token__` and the
  `PYPI_API_TOKEN` secret, in the `pypi` environment (approval gate). Keep
  the token: PyPI trusted publishing does not support reusable workflows
  well, and changing the secrets is not part of #1.
- Versions come from git tags (hatch-vcs): the checkout needs
  `fetch-depth: 0`.
- The self-test runs it with `dry-run: true` and no secret.
- Out of scope: TestPyPI; the order of jobs in the callers (tests before
  publish is the caller's `needs:`).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-5, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.github/workflows/ci.yml (read only, job publish)
scope:
  write:
    - .github/workflows/publish.yml
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - uvx --from actionlint-py actionlint .github/workflows/publish.yml
```

## Output contract

### Criteria

- WHEN the inputs are read THEN they are `working-directory` (default `.`),
  `python-version` (default `"3.13"`), `dry-run` (boolean, default `false`),
  `environment` (default `pypi`); secret `PYPI_API_TOKEN`, not required.
- WHEN called THEN a `build` job checks out with `fetch-depth: 0`, runs
  `python -m build` and `twine check --strict dist/*` in
  `working-directory`, lists the built files in `$GITHUB_STEP_SUMMARY`, and
  uploads `dist/` as an artifact (name `dist`).
- WHEN `dry-run` is false THEN an `upload` job (`needs: build`,
  `environment: ${{ inputs.environment }}`) downloads the artifact and runs
  `twine upload dist/*` with `TWINE_USERNAME=__token__` and the secret.
  WHEN the secret is empty THEN that job fails with a clear message before
  calling twine.
- WHEN `dry-run` is true THEN the `upload` job is skipped and no secret is
  needed.
- WHEN actionlint runs THEN it reports nothing.
- WHEN the header comment is read THEN it lists the inputs and the secret and
  shows a caller snippet (tag push only, `secrets: PYPI_API_TOKEN: ...`).

### Artifacts

- `.github/workflows/publish.yml`

### Returns

The commit on `task/1-5`, and the Result section with actionlint's output.

## Steps (suggested)

1. Write the two jobs.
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
