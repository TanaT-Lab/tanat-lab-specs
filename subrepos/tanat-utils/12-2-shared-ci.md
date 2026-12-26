---
id: 12-2
kind: task
title: shared ci
repo: tanat-utils            # the code repo this task targets
issue: 12          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 12-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-26
updated: 2026-12-26
---

# 12-2: shared ci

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

`.github/workflows/ci.yml` only calls the shared TanaT-Lab reusable
workflows pinned `@v1` (lint, test, publish, release), and the CI-only
script `scripts/extract_changelog.sh` is gone.

## Context

- Issue tanat-utils#12 (milestone v0.1.2), sub-issue of TanaT-Lab/.github#1.
  Task 12-1 (same MR, in parallel) makes the code pass the lint job.
- The shared workflows live in TanaT-Lab/.github, tag `v1`. Read its README
  (`gh api "repos/TanaT-Lab/.github/contents/README.md?ref=v1" --jq .content | base64 -d`)
  and the comment block at the top of each workflow you call
  (`.github/workflows/{lint,test,publish,release}.yml`). Start from the
  README's "Example caller" and drop what does not apply.
- Trap: the snippet at the top of `publish.yml` says `needs: [test, coverage]`;
  there is no `coverage` job. Follow the README: `needs: [lint, test]`.
- Do not change TanaT-Lab/.github. If a shared workflow cannot do what is
  needed, stop and write it under CLARIFICATION NEEDED; do not work around it.
- What the current `ci.yml` does, to keep: triggers on pull requests, pushes
  to `main` (the README CI badge reads the default branch) and `v*` tags;
  tests on Python 3.10 and 3.13; coverage of `src/tanat_utils` uploaded to
  Codecov on tags only (README has a codecov badge); on a tag: PyPI publish
  (environment `pypi`, secret `PYPI_API_TOKEN`) after tests, then a GitHub
  release with the CHANGELOG section as notes.
- So the new `ci.yml`, beyond the README example: `push: branches: [main]`
  too; `test` with `cov-source: src/tanat_utils`,
  `codecov: ${{ startsWith(github.ref, 'refs/tags/v') }}` and
  `secrets: CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}` (as in test.yml's
  snippet); no `docs` job (this package has no docs). Keep the defaults
  everywhere else (Python versions, extras `test`, pytest args).
- `test.yml` runs `pytest -n auto`: pytest-xdist must be in the `test` extra
  of `pyproject.toml`.
- Scripts: delete `scripts/extract_changelog.sh` (the release workflow
  brings its own). Keep `scripts/gtag.sh` (the human tags by hand),
  `scripts/test.sh` and `scripts/install_in_venv.sh` (local use).
- `.github/ISSUE_TEMPLATE/` is untracked in the main checkout and must stay
  untracked: never add it.
- Add a `## [v0.1.2] - December 2026` section at the top of `CHANGELOG.md`
  (same style as v0.1.1) saying, under `### Changed`, that CI now calls the
  shared TanaT-Lab workflows (lint with ruff, tests, publish, release), and
  that `scripts/extract_changelog.sh` was removed (refs #12).
- Motto: do not reinvent the wheel, simple and lazy.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-utils
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/12-2, from 12-shared-ci
inputs:
  - TanaT-Lab/.github at tag v1 (README.md, .github/workflows/*.yml), read with gh api
scope:
  write:
    - .github/workflows/ci.yml
    - scripts/extract_changelog.sh
    - pyproject.toml
    - CHANGELOG.md
  read_only:
    - src/**
    - tests/**
    - scripts/**
    - README.md
checks:
  - python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))"
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `ci.yml` is read THEN it has jobs `lint`, `test`, `publish`,
  `release`, each a `uses: TanaT-Lab/.github/.github/workflows/<name>.yml@v1`
  with no `steps:` of its own, and top-level `permissions: contents: read`.
- WHEN `ci.yml` is read THEN it triggers on `pull_request`, `push` to `main`
  and `push` of tags `v*`.
- WHEN `ci.yml` is read THEN `publish` has
  `if: startsWith(github.ref, 'refs/tags/v')`, `needs: [lint, test]` and
  passes `PYPI_API_TOKEN`; `release` has the same `if`, `needs: [publish]`
  and `permissions: contents: write`.
- WHEN `ci.yml` is read THEN `test` passes `cov-source: src/tanat_utils`,
  codecov on tags only and `CODECOV_TOKEN`, and nothing else.
- WHEN every `with:` key in `ci.yml` is compared with the called workflow's
  `workflow_call.inputs` at `v1` THEN each key exists there (no typo, no
  unknown input); same for `secrets:`. The Result lists the check.
- WHEN the tree is listed THEN `scripts/extract_changelog.sh` is gone, and
  `grep -rn extract_changelog` outside `.git` and CHANGELOG finds nothing.
- WHEN `pyproject.toml` is read THEN the `test` extra holds `pytest-xdist`.
- WHEN `CHANGELOG.md` is read THEN it starts with a `v0.1.2` section as
  described in Context.
- WHEN `git status` is read in the worktree THEN no `.github/ISSUE_TEMPLATE/`
  file is tracked or added.
- WHEN `bash scripts/test.sh` runs THEN it passes.

### Artifacts

- `.github/workflows/ci.yml`, `pyproject.toml`, `CHANGELOG.md`,
  deletion of `scripts/extract_changelog.sh`

### Returns

The commit on `task/12-2`, and the Result section with the new `ci.yml` and
the input/secret check against the v1 workflows.

## Steps (suggested)

1. Read the shared README and the four workflows at `v1`.
2. Write `ci.yml` from the README example plus the changes in Context.
3. Check each `with:` / `secrets:` key against `workflow_call` at `v1`.
4. Add `pytest-xdist` to the `test` extra; delete the script; CHANGELOG.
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
