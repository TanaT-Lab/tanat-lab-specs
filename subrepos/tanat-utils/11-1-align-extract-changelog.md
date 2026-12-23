---
id: 11-1
kind: task
title: align extract changelog
repo: tanat-utils            # the code repo this task targets
issue: 11          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 11-align-extract-changelog                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-23
updated: 2026-12-23
---

# 11-1: align extract changelog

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

`scripts/extract_changelog.sh` of tanat-utils is byte-identical to TanaT's
fixed copy, so the v0.1.1 release notes hold only the v0.1.1 section.

## Context

- Issue tanat-utils#11 (milestone v0.1.1). The fix comes from
  TanaT-Lab/TanaT#58, PR TanaT-Lab/TanaT#59.
- Today's tanat-utils script ends a section only on a header without `v`
  (`/^## \[?[0-9]+\.[0-9]+/`). The CHANGELOG uses `## [v0.1.1] - December
  2026` then `## [v0.1.0] - June 2026`, so the notes of v0.1.1 would run on
  into the v0.1.0 section. It also builds the header regex from the version
  unescaped (`.` matches any character).
- TanaT's copy (on TanaT `main`, `/home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh`)
  compares the version token exactly (optional `[` and `v` stripped on both
  sides) and stops at the next `##` header of any kind. Its usage is
  `extract_changelog.sh [CHANGELOG] [VERSION]`, version falling back to
  `GITHUB_REF_NAME`, then `git describe`.
- The only caller in tanat-utils: `.github/workflows/ci.yml`, release job,
  `NOTES=$(bash scripts/extract_changelog.sh)` (no arguments, on a tag push).
  The old script read `CHANGELOG_FILE` from the environment; check nothing
  sets it.
- `scripts/gtag.sh` and `scripts/install_in_venv.sh` are already identical to
  TanaT's: nothing to do there.
- Out of scope: `ci.yml` (the shared CI, TanaT-Lab/.github#1 and
  tanat-utils#12, will keep one copy of the script), the CHANGELOG content,
  the tag itself (the human tags).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-utils
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/11-1, from 11-align-extract-changelog
inputs:
  - /home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh (read only, the reference copy)
  - CHANGELOG.md (sections v0.1.1 and v0.1.0)
scope:
  write:
    - scripts/extract_changelog.sh
  read_only:
    - .github/workflows/ci.yml
    - CHANGELOG.md
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - bash scripts/test.sh
  - bash scripts/extract_changelog.sh CHANGELOG.md v0.1.1
  - bash scripts/extract_changelog.sh CHANGELOG.md v0.1.0
```

## Output contract

### Criteria

- WHEN the change is done THEN `cmp scripts/extract_changelog.sh
  /home/omni/TanaT-Lab/TanaT/scripts/extract_changelog.sh` reports no
  difference (file mode executable as in TanaT if it is there).
- WHEN `GITHUB_REF_NAME=v0.1.1 bash scripts/extract_changelog.sh` runs with
  no arguments, as the release job does THEN it prints the v0.1.1 section
  body only (the `### Fixed` and `### Added` items), not the v0.1.0 section,
  and exits 0.
- WHEN it runs for `v0.1.0` THEN it prints only the v0.1.0 section.
- WHEN it runs for a version absent from the CHANGELOG (e.g. `v9.9.9`) THEN
  it fails or prints nothing exactly as TanaT's copy does.
- WHEN `.github/workflows/ci.yml` and the repo are searched THEN nothing else
  relies on the old interface (`CHANGELOG_FILE`); the Result section says so.
- WHEN `bash scripts/test.sh` runs THEN it passes (unchanged).

### Artifacts

- `scripts/extract_changelog.sh` (copied from TanaT)

### Returns

The commit on `task/11-1`, and the Result section with the output of the
three manual runs (v0.1.1, v0.1.0, v9.9.9).

## Steps (suggested)

1. Copy TanaT's script over tanat-utils'.
2. Run it for v0.1.1, v0.1.0 (with and without the `CHANGELOG.md`
   argument, and with `GITHUB_REF_NAME`), and v9.9.9.
3. `grep -rn "CHANGELOG_FILE\|extract_changelog" .` to check the callers.
4. `bash scripts/test.sh`.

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
