---
id: 1-3
kind: task
title: lint workflow
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-3: lint workflow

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

A reusable lint workflow that runs `ruff format --check` and `ruff check`
with a shared, small ruff configuration.

## Context

- Issue TanaT-Lab/.github#1; follow the conventions in `main.md` (this
  folder): `working-directory`, `ci-ref`, `$RUNNER_TEMP/tanat-ci`, header
  comment.
- Today no lint runs in CI: black only runs through pre-commit, and the
  pylint config (`max-line-length = 100`) is used nowhere. `ruff format`
  replaces black; black's line length is the default 88 in TanaT. The rule
  set starts small (ruff's defaults, pyflakes-level) and is widened later.
- Ruff cannot read a config from another repo, so the workflow fetches this
  repo's `ruff.toml` (at `ci-ref`) and passes it with `--config`, unless the
  caller has its own ruff config.
- Out of scope: reformatting TanaT or tanat-utils, pre-commit changes.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-3, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.pre-commit-config.yaml (read only)
  - /home/omni/TanaT-Lab/TanaT/pyproject.toml (read only)
scope:
  write:
    - ruff.toml
    - .github/workflows/lint.yml
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - uvx --from actionlint-py actionlint .github/workflows/lint.yml
  - uvx ruff check --config ruff.toml --show-settings . > /dev/null
```

## Output contract

### Criteria

- WHEN `ruff.toml` is read THEN it sets `line-length = 88`,
  `target-version = "py310"`, `[lint] select = ["E4", "E7", "E9", "F"]`,
  default `[format]` settings, and a comment saying the rule set is widened
  later; nothing else.
- WHEN a caller runs `lint.yml` THEN one job checks out the caller (no
  `fetch-depth` needed), checks out `TanaT-Lab/.github` at `ci-ref` and moves
  it to `$RUNNER_TEMP/tanat-ci`, installs ruff at the version of the
  `ruff-version` input (default: a pinned recent version, e.g. `0.17.8`), and
  runs, in `working-directory`, `ruff format --check --diff .` then
  `ruff check --output-format=github .`.
- WHEN `ruff format --check` fails THEN `ruff check` still runs (both
  results are shown), and the job fails.
- WHEN `working-directory` holds `ruff.toml`, `.ruff.toml`, or a
  `pyproject.toml` with a `[tool.ruff` table THEN ruff uses that config;
  otherwise it gets `--config "$RUNNER_TEMP/tanat-ci/ruff.toml"`. The step
  log says which one is used.
- WHEN actionlint runs on `lint.yml` THEN it reports nothing.
- WHEN the header comment is read THEN it lists the inputs (`working-directory`,
  `ci-ref`, `ruff-version`) and a caller snippet.

### Artifacts

- `ruff.toml`
- `.github/workflows/lint.yml`

### Returns

The commit on `task/1-3`, and the Result section with the checks' output.

## Steps (suggested)

1. Write `ruff.toml`.
2. Write `lint.yml` (the config choice in a small shell step that sets an
   output or env var).
3. Run actionlint.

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
