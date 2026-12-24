---
id: 1-7
kind: task
title: docs workflow
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-7: docs workflow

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

A reusable docs workflow that builds the documentation with a caller-given
command and, unless it is a dry run, deploys it to GitHub Pages.

## Context

- Issue TanaT-Lab/.github#1; follow the conventions in `main.md` (this
  folder).
- Today TanaT's `docs` job runs `bash scripts/build_documentation.sh -n`
  (it installs `.[sql,tutorials,doc]` itself and writes `public/`), then
  `actions/upload-pages-artifact@v3` (`path: public`) and
  `actions/deploy-pages@v4` in the `github-pages` environment, with
  `pages: write` and `id-token: write`. Build steps differ per package, so
  the build is a command input.
- The self-test builds the fixture's docs with
  `sphinx-build -b html docs public` and `deploy: false`.
- Out of scope: which branch or tag triggers the docs (the caller decides).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-7, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.github/workflows/ci.yml (read only, job docs)
  - /home/omni/TanaT-Lab/TanaT/scripts/build_documentation.sh (read only)
scope:
  write:
    - .github/workflows/docs.yml
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - uvx --from actionlint-py actionlint .github/workflows/docs.yml
```

## Output contract

### Criteria

- WHEN the inputs are read THEN they are `working-directory` (default `.`),
  `python-version` (default `"3.13"`), `extras` (default `doc`; empty: the
  workflow installs nothing), `build-command` (required), `output-dir`
  (default `public`, relative to `working-directory`), `deploy` (boolean,
  default `false`).
- WHEN called THEN a `build` job checks out with `fetch-depth: 0`, sets up
  Python, installs `".[<extras>]"` when `extras` is set, runs
  `build-command` in `working-directory`, fails if `output-dir` has no
  `index.html`, and uploads `output-dir` with
  `actions/upload-pages-artifact@v3`.
- WHEN `deploy` is true THEN a `deploy` job (`needs: build`,
  `permissions: pages: write, id-token: write`, environment `github-pages`
  with the page URL) runs `actions/deploy-pages@v4`. WHEN `deploy` is false
  THEN it is skipped.
- WHEN `build-command` is used THEN it is passed through `env:` and run with
  `bash -c`, not pasted into the script.
- WHEN actionlint runs THEN it reports nothing.
- WHEN the header comment is read THEN it lists the inputs, the permissions
  the caller must grant, and a caller snippet with TanaT's build command.

### Artifacts

- `.github/workflows/docs.yml`

### Returns

The commit on `task/1-7`, and the Result section with actionlint's output.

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
