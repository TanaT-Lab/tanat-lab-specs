---
id: 34-3
kind: task
title: changelog 0 10 5
repo: TanaT            # the code repo this task targets
issue: 34          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 34-changelog-0-10-5                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-22
updated: 2026-12-22
---

# 34-3: changelog 0.10.5

## Goal

Turn the `## [Unreleased]` section of `CHANGELOG.md` into the `## [v0.10.5] - December 2026` release entry, so the v0.10.5 tag publishes complete release notes.

## Context

- Issue #34, release `tanat 0.10.5` (hotfix). Everything that goes into 0.10.5 is merged on `main`:
  - #57: `polars>=1.17,<2` pinned (polars 2 breaks TanaT: failing tests and silently wrong join ordering).
  - #31: joins whose result is used by position keep the left row order; fixes #15 (static features landing on the wrong ids).
  - #27: criterion subclasses are registered by name (`Criterion.list_registered()` lists them); fixes #21.
  - #59: `scripts/extract_changelog.sh` now finds `## [vX.Y.Z]` headers, so GitHub release notes are no longer empty (#58).
  - #60: example gallery layout fix ported from the `docs` branch.
- 0.10.6 will require polars 2 and drop polars 1 (issue #35); users who must stay on polars 1 stay on 0.10.5.
- The release job publishes the output of `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.5` as the GitHub release body.
- Keep the entry simple and concise: no contributor names, no thanks line. A test speed-up task may add one more bullet to this entry later.
- Existing entries' style: `## [vX.Y.Z] - Month YYYY`, a bold one-line tagline, then `### Added` / `### Fixed` / `### Dependences` sections with `- ` bullets.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 34-3>
branch: task/34-3, from 34-changelog-0-10-5
inputs:
  - CHANGELOG.md
scope:
  write: [CHANGELOG.md]
  read_only: [scripts/extract_changelog.sh]
checks:
  - bash scripts/extract_changelog.sh CHANGELOG.md v0.10.5
```

Do not run the full test suite (`scripts/test.sh`, ~1 h): this task touches no Python code.

## Output contract

### Criteria

- WHEN `CHANGELOG.md` is read THEN `## [Unreleased]` is gone and `## [v0.10.5] - December 2026` sits above `## [v0.10.4]`, followed by the bold tagline `**Hotfix: polars pinned <2**`.
- WHEN the v0.10.5 entry is read THEN it is short and plain (one line per bullet, no contributor names or thanks), with, in this order:
  - `### Dependences`: `- Pin polars>=1.17,<2: polars 2 breaks TanaT (failing tests, wrong join ordering)`.
  - `### Fixed`: `- Static features land on the right ids (#15)`, `- Criterion subclasses are registered by name (#21)`, `- GitHub release notes are extracted from CHANGELOG.md again (#58)`, `- Documentation: example gallery layout`.
  - `### Upcoming`: `- 0.10.6 will require polars 2; stay on 0.10.5 if you need polars 1`.
- WHEN `bash scripts/extract_changelog.sh CHANGELOG.md v0.10.5` runs THEN it prints the whole v0.10.5 entry body (tagline to Upcoming bullet) and nothing from v0.10.4.
- WHEN the diff is read THEN only `CHANGELOG.md` changed, and no older entry was modified.

### Artifacts

- `CHANGELOG.md`

### Returns

One commit on task/34-3 (`agents-kit commit --role implementer --task 34-3 ...`) and the Result section filled in with the check output.

## Steps (suggested)

1. Replace the `[Unreleased]` section with the v0.10.5 entry described above.
2. Run the check.
3. Commit, fill in Result.

## Attempts

## Result

> Filled in by the executor, **always**, even on failure.

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
