---
id: 1-6
kind: task
title: release workflow
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [1-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-6: release workflow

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

A reusable release workflow that creates the GitHub release of a tag with
the notes of its CHANGELOG section, with a dry run that only shows the notes.

## Context

- Issue TanaT-Lab/.github#1; follow the conventions in `main.md` (this
  folder), in particular `ci-ref` and `$RUNNER_TEMP/tanat-ci`.
- Today the release job runs `scripts/extract_changelog.sh` of the package
  repo and passes the notes to `softprops/action-gh-release@v2`
  (`generate_release_notes: false`). The shared workflow uses this repo's
  copy (task 1-1): `bash "$RUNNER_TEMP/tanat-ci/scripts/extract_changelog.sh"
  <changelog> <version>`.
- A tag on tanat-utils must give release notes taken from its CHANGELOG
  section (Done-when of #1).
- The job needs `contents: write`; the caller must grant it, even for a dry
  run.
- Out of scope: the tag itself (a human tags), the CHANGELOG content.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-6, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.github/workflows/ci.yml (read only, job release)
  - scripts/extract_changelog.sh (task 1-1, read only)
scope:
  write:
    - .github/workflows/release.yml
  read_only:
    - scripts/**
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - uvx --from actionlint-py actionlint .github/workflows/release.yml
```

## Output contract

### Criteria

- WHEN the inputs are read THEN they are `working-directory` (default `.`),
  `changelog` (default `CHANGELOG.md`, relative to `working-directory`),
  `version` (default empty: the caller's `github.ref_name`), `ci-ref`
  (default `v1`), `dry-run` (boolean, default `false`).
- WHEN called THEN one job (`permissions: contents: write`) checks out the
  caller, fetches this repo at `ci-ref` into `$RUNNER_TEMP/tanat-ci`, runs
  the script with the changelog and the version, and writes the notes to a
  file (no `$GITHUB_OUTPUT` heredoc: the notes may contain any text).
- WHEN `dry-run` is true THEN the notes are appended to
  `$GITHUB_STEP_SUMMARY` under a `Release notes for <version>` heading, and
  no release is created.
- WHEN `dry-run` is false THEN `softprops/action-gh-release@v2` creates the
  release with `tag_name: <version>`, `body_path: <notes file>`,
  `generate_release_notes: false`.
- WHEN the version or the changelog path contains spaces or shell
  characters THEN they reach the script quoted (passed through `env:`, not
  pasted into the script).
- WHEN actionlint runs THEN it reports nothing.
- WHEN the header comment is read THEN it lists the inputs, says the caller
  must grant `contents: write`, and shows a caller snippet.

### Artifacts

- `.github/workflows/release.yml`

### Returns

The commit on `task/1-6`, and the Result section with actionlint's output.

## Steps (suggested)

1. Write the workflow.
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
