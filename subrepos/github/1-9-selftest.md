---
id: 1-9
kind: task
title: selftest
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [1-1, 1-2, 1-3, 1-4, 1-5, 1-6, 1-7] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-9: selftest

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

A `selftest.yml` workflow that runs every reusable workflow of this repo on
the fixture package at each PR, and a root `README.md` that tells a package
repo how to call them.

## Context

- Issue TanaT-Lab/.github#1; conventions in `main.md` (this folder). The
  human chose this test approach: self-test on a fixture package, PyPI and
  release in dry run only; no TestPyPI, no sandbox repo.
- Inputs: the fixture package (1-2, `tests/fixture-package/`), the changelog
  test (1-1, `tests/extract_changelog/run.sh`), and the workflows `lint.yml`
  (1-3), `test.yml` (1-4), `publish.yml` (1-5), `release.yml` (1-6),
  `docs.yml` (1-7). Read their inputs from their header comments.
- A local reusable workflow is called as `uses: ./.github/workflows/<x>.yml`:
  it runs the version of the same commit, so the PR tests its own changes.
  For files fetched by `ci-ref`, pass the commit under test:
  `${{ github.event.pull_request.head.sha || github.sha }}`.
- A called job that declares permissions needs the caller to grant them:
  `contents: write` for the release call, `pages: write` and
  `id-token: write` for the docs call, even in dry run.
- The real run of this workflow is the concept's PR on GitHub; locally only
  actionlint can check it.
- Out of scope: changing the reusable workflows (report a defect in the
  Result instead); the `@v1` tag.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-9, from 1-shared-ci
inputs:
  - .github/workflows/{lint,test,publish,release,docs}.yml (read only)
  - tests/fixture-package/ and tests/extract_changelog/ (read only)
  - profile/README.md (read only, the org profile; do not touch)
  - /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/github/main.md (read only; Interfaces > Versions: the version rule and release commands)
scope:
  write:
    - .github/workflows/selftest.yml
    - README.md
  read_only:
    - .github/workflows/lint.yml
    - .github/workflows/test.yml
    - .github/workflows/publish.yml
    - .github/workflows/release.yml
    - .github/workflows/docs.yml
    - tests/**
    - scripts/**
    - ruff.toml
    - profile/**
checks:
  - uvx --from actionlint-py actionlint
  - bash tests/extract_changelog/run.sh
```

## Output contract

### Criteria

- WHEN a PR to `main` is opened or updated, a commit is pushed to `main`, or
  the workflow is started by hand THEN `selftest.yml` runs
  (`pull_request`, `push: branches: [main]`, `workflow_dispatch`), with
  `permissions: contents: read` at the top.
- WHEN it runs THEN it has one job per reusable workflow, each calling
  `./.github/workflows/<x>.yml` with
  `working-directory: tests/fixture-package`:
  - lint, with `ci-ref` set to the commit under test;
  - test, default matrix, `codecov: false`;
  - publish, `dry-run: true`, no secret;
  - release, `dry-run: true`, `version: v0.1.0`, `ci-ref` set to the commit
    under test, `contents: write` granted;
  - docs, `build-command: sphinx-build -b html docs public`,
    `deploy: false`, `pages: write` and `id-token: write` granted.
- WHEN it runs THEN a plain job runs `bash tests/extract_changelog/run.sh`.
- WHEN `actionlint` runs on the whole repo THEN it reports nothing.
- WHEN `README.md` is read THEN it says, in English, what this repo holds,
  then for each reusable workflow: what it does, its inputs and secrets,
  the permissions the caller grants; then one complete example `ci.yml` of a
  package repo (tests and lint on PRs; publish, release and docs on `v*`
  tags, publish after tests) pinned to `@v1`; then how the self-test works
  and the version rule of `main.md` (Interfaces > Versions): immutable
  `v1.x.y`, moving `v1` set by a human only, breaking change `v2`, with the
  release commands as given there.
- WHEN the tree is listed THEN only `selftest.yml` and `README.md` changed.

### Artifacts

- `.github/workflows/selftest.yml`
- `README.md`

### Returns

The commit on `task/1-9`, and the Result section with the checks' output
and any defect found in the reusable workflows.

## Steps (suggested)

1. Read each workflow's header comment.
2. Write `selftest.yml`, run actionlint.
3. Write `README.md` from the header comments.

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
