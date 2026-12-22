---
id: 58-1
kind: task
title: changelog v prefix
repo: TanaT            # the code repo this task targets
issue: 58          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 58-changelog-v-prefix                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-22
updated: 2026-12-22
---

# 58-1: changelog v prefix

## Goal

Make `scripts/extract_changelog.sh` find CHANGELOG sections whose header carries a `v` prefix (`## [v0.10.4] - July 2026`), so GitHub release notes are no longer empty.

## Context

- Issue #58 (milestone v0.10.5), roadmap task T-02c.
- The release job in `.github/workflows/ci.yml` runs `bash scripts/extract_changelog.sh` and uses its output as the GitHub release body.
- The awk header pattern `/^## \[?[0-9]/` never matches `## [v0.10.4]` (nor `## [Unreleased]`), so the section is never found and the script falls back to `Release <version>`. Release v0.10.4 shows only "Release v0.10.4".
- Note the argument order: `$1` is the CHANGELOG path, `$2` the version (the header comment says otherwise; fix the comment too).
- Header formats to support: `## [v0.10.4] - July 2026`, `## v0.10.1`, `## [0.10.1]`. An `## [Unreleased]` header must also end the previous section / not leak into another version's notes.
- Out of scope: CHANGELOG.md content, ci.yml, anything under `src/` or `tests/` (another session works on #56 there).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 58-1>
branch: task/58-1, from 58-changelog-v-prefix
inputs:
  - scripts/extract_changelog.sh
  - CHANGELOG.md
scope:
  write: [scripts/extract_changelog.sh]
  read_only: [CHANGELOG.md, .github/workflows/ci.yml]
checks:
  - bash scripts/extract_changelog.sh CHANGELOG.md v0.10.4
  - bash scripts/extract_changelog.sh CHANGELOG.md v0.10.3
  - bash scripts/extract_changelog.sh CHANGELOG.md v9.9.9
```

Do not run the full test suite (`scripts/test.sh`, ~1 h): this task touches no Python code.

## Output contract

### Criteria

- WHEN `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.4` runs THEN it prints the body of the v0.10.4 section (from `**Metrics enhancement**` to the last bullet), without the `## [v0.10.4]` header and without any line of v0.10.3.
- WHEN it runs for `v0.10.3` THEN it prints only the v0.10.3 body, ending before `## [v0.10.2]`.
- WHEN it runs for a version absent from CHANGELOG.md (e.g. `v9.9.9`) THEN it prints `Release v9.9.9`.
- WHEN CHANGELOG.md has an `## [Unreleased]` section above the requested version THEN its lines are not printed; WHEN the requested version is directly above another header of any kind THEN printing stops at that header.
- WHEN the version is `v0.10.1` THEN `v0.10.10`-style headers do not match it by prefix (match the exact `[tag]` or ` tag` followed by space or end of line).
- WHEN the diff is read THEN only `scripts/extract_changelog.sh` changed.

### Artifacts

- `scripts/extract_changelog.sh`

### Returns

One commit on task/58-1 (`agents-kit commit --role implementer --task 58-1 ...`) and the Result section filled in, with the output of the three check commands.

## Steps (suggested)

1. Change the header detection so any `## ` line ends a found section, and the version match accepts an optional `v` and brackets.
2. Fix the usage comment (argument order).
3. Run the three checks, plus one with a temporary CHANGELOG copy in the scratch dir that has `## [Unreleased]` on top.
4. Commit, fill in Result.

## Attempts

## Result

> Filled in by the executor, **always**, even on failure.

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
