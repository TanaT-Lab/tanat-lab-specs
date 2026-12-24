---
id: 1-1
kind: task
title: extract changelog
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-1: extract changelog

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

`scripts/extract_changelog.sh` exists in this repo, copied byte for byte from
TanaT's fixed version, with a shell test that pins its behaviour.

## Context

- Issue TanaT-Lab/.github#1; conventions in `main.md` (this folder).
- The reference copy is TanaT `main`
  (`/home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh`, last changed by
  commit `aeda96e`, TanaT#58 / PR TanaT#59). It compares the version token
  exactly (optional `[` and `v` stripped on both sides) and ends the section
  at the next `## ` header of any kind. Usage:
  `extract_changelog.sh [CHANGELOG] [VERSION]`, VERSION falling back to
  `GITHUB_REF_NAME`, then `git describe`. No section: it prints
  `Release <VERSION>`.
- tanat-utils' old copy failed on `## [v0.1.1]` followed by `## [v0.1.0]`:
  the v0.1.1 notes ran on into v0.1.0. The test must cover that case.
- The release workflow (task 1-6) calls this script; the self-test (task 1-9)
  runs the test below in CI.
- Out of scope: any change to the script's behaviour; TanaT's and
  tanat-utils' copies (removed when they adopt the shared CI, TanaT#65 and
  tanat-utils#12).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-1, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh (read only, the reference copy)
scope:
  write:
    - scripts/extract_changelog.sh
    - tests/extract_changelog/**
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - bash tests/extract_changelog/run.sh
  - uvx --from shellcheck-py shellcheck scripts/extract_changelog.sh tests/extract_changelog/run.sh
  - cmp scripts/extract_changelog.sh /home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh
```

## Output contract

### Criteria

- WHEN the change is done THEN `cmp` of `scripts/extract_changelog.sh` with
  TanaT's copy reports no difference, and the file is executable.
- WHEN `bash tests/extract_changelog/run.sh` runs from the repo root THEN it
  runs every case below against small CHANGELOG fixtures in
  `tests/extract_changelog/`, prints one `ok`/`FAIL` line per case, and exits
  non-zero if any case fails:
  - `## [v0.1.1] - December 2026` then `## [v0.1.0] - June 2026`: v0.1.1
    prints only its own section (the tanat-utils bug);
  - `v0.10.1` does not match `## [v0.10.10]`;
  - headers `## v0.10.1` and `## [0.10.1]` match, with the version given as
    `v0.10.1` and as `0.10.1`;
  - an `## [Unreleased]` section before the version is not printed;
  - the last section of the file prints to its end;
  - a version absent from the file prints `Release <version>`;
  - with no VERSION argument, `GITHUB_REF_NAME` is used;
  - leading and trailing blank lines of the section are trimmed.
- WHEN the test is run from another directory THEN it still passes (it finds
  the script and fixtures from its own location).
- WHEN shellcheck runs on both scripts THEN it reports nothing.
- WHEN the script is changed so the tanat-utils case runs on into v0.1.0
  THEN the test fails (check it once by hand, then restore; say so in the
  Result).

### Artifacts

- `scripts/extract_changelog.sh`
- `tests/extract_changelog/run.sh` and its fixture CHANGELOGs

### Returns

The commit on `task/1-1`, and the Result section with the output of
`run.sh`.

## Steps (suggested)

1. Copy TanaT's script, keep its mode.
2. Write the fixtures and `run.sh` (compare the output with the expected text
   with `diff`, so a failure shows the difference).
3. Break the script on purpose once, see the test fail, restore it.
4. Run the checks.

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
