---
id: 65-2
kind: task
title: shared ci workflows
repo: TanaT            # the code repo this task targets
issue: 65          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 65-shared-ci                # the concept this task ships into
depends_on: [65-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-29
updated: 2026-12-29
---

# 65-2: shared ci workflows

## Goal

`.github/workflows/ci.yml` only calls the shared TanaT-Lab reusable workflows pinned at `@v1` (lint, test, publish, release, docs), with the same triggers and gates as today, and `scripts/extract_changelog.sh` is gone.

## Context

- Issue #65, after 65-1 (the code passes the shared ruff config).
- Shared workflows: `TanaT-Lab/.github`, tag `v1` (`v1.0.1`). Their inputs, secrets and permissions are in that repo's README and in the comment block at the top of each workflow. Follow the README; its example is a starting point, not a copy target (TanaT has a `docs` branch and a matrix of its own).
- tanat-utils already calls them: `TanaT-Lab/tanat-utils` main `.github/workflows/ci.yml` (PR #14).
- Current TanaT `ci.yml` behaviour to keep:
  - Triggers: `push` on branches `main`, `test-ci`, `docs` and tags `v*`; `pull_request` on `main`. Top-level `permissions: contents: read`.
  - Tests do not run on the `docs` branch (`if: github.ref != 'refs/heads/docs'`); lint follows the same rule.
  - On a `v*` tag: tests, coverage upload to Codecov, PyPI publish (environment `pypi`, secret `PYPI_API_TOKEN`) after tests, GitHub release from the CHANGELOG section after publish, docs deployed to GitHub Pages after tests.
  - Docs also deploy on a push to the `docs` branch, without tests (maintainer decision 2026-12-29: the branch is used to fix a doc problem quickly). Keep today's condition: `always() && ((github.ref == 'refs/heads/docs' && needs.test.result == 'skipped') || (startsWith(github.ref, 'refs/tags/v') && needs.test.result == 'success'))`.
- Python matrix (maintainer decisions 2026-12-29): each repo sets its own min and max explicitly; min = `requires-python` (3.11). The lead-dev's spike on main `1f9018f` passed the full suite under Python 3.14.11 (4718 passed, 39 skipped). So `python-versions: '["3.11", "3.14"]'`, with a one-line comment saying min = `requires-python`, max = latest stable Python.
- Coverage: `cov-source: src/tanat`; `codecov` true on `v*` tags only; `codecov-python` must be a matrix entry (the shared default `3.13` is not in TanaT's matrix): use `"3.14"`; pass `CODECOV_TOKEN` as tanat-utils does.
- Docs: `scripts/build_documentation.sh -n` installs `.[sql,tutorials,doc]` itself and writes `public/`: `extras: ""`, `build-command: bash scripts/build_documentation.sh -n`, `output-dir: public`, `deploy: true`.
- `scripts/extract_changelog.sh` now lives in `TanaT-Lab/.github` (`release.yml` uses it): delete TanaT's copy. Keep `scripts/test.sh`, `scripts/gtag.sh`, `scripts/build_documentation.sh` (local tools).
- Out of scope: the shared workflows themselves, `ruff.toml`, CHANGELOG (written in a later task).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/65-2, from 65-shared-ci
inputs:
  - 65-1 shipped into 65-shared-ci
  - TanaT-Lab/.github v1: README.md and .github/workflows/*.yml (read with gh api or raw.githubusercontent.com)
  - TanaT-Lab/tanat-utils main: .github/workflows/ci.yml
scope:
  write:
    - .github/workflows/ci.yml
    - scripts/extract_changelog.sh    # deleted
  read_only:
    - src/**
    - tests/**
    - scripts/** (other files)
    - pyproject.toml
checks:
  - python -c "import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))"
  - each `with:` key exists in the called workflow's `workflow_call.inputs`, each `secrets:` key in its `workflow_call.secrets` (checked against the v1 files)
  - git grep -n extract_changelog -- ':!CHANGELOG.md'   # no hit
```

## Output contract

### Criteria

- WHEN `ci.yml` is read THEN every job is a `uses: TanaT-Lab/.github/.github/workflows/<name>.yml@v1` call (lint, test, publish, release, docs), with no `run:` step.
- WHEN `ci.yml` is read THEN the triggers, the top-level permissions, the `docs`-branch rules and the tag gates are the ones listed in Context (publish needs lint and test; release needs publish and grants `contents: write`; docs grants `contents: read`, `pages: write`, `id-token: write`).
- WHEN the test job is read THEN `python-versions: '["3.11", "3.14"]'` with its comment, `cov-source: src/tanat`, Codecov on tags only from the `3.14` entry.
- WHEN each `with:` / `secrets:` key is compared with the v1 workflow it calls THEN it exists there.
- WHEN the repo is searched THEN `scripts/extract_changelog.sh` is gone and nothing outside CHANGELOG.md names it.
- WHEN the concept PR runs CI THEN `lint` and `test (3.11)`, `test (3.14)` are green (checked by the lead-dev on the PR).

### Artifacts

- `.github/workflows/ci.yml`; deletion of `scripts/extract_changelog.sh`

### Returns

One commit on `task/65-2` via `agents-kit commit --role implementer --task 65-2 ...`, and in the final message the input/secret check per job.

## Steps (suggested)

1. Read the v1 README and workflow headers, and tanat-utils' `ci.yml`.
2. Rewrite `ci.yml` with the five calls; delete `scripts/extract_changelog.sh`.
3. Run the checks; commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
