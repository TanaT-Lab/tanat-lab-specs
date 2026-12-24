---
id: 1-8
kind: task
title: org issue templates
repo: tanat-lab-github            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-24
updated: 2026-12-24
---

# 1-8: org issue templates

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

The organization's default issue templates live in this repo, so every
TanaT-Lab repo without its own templates offers them.

## Context

- Issue TanaT-Lab/.github#1. GitHub uses `.github/ISSUE_TEMPLATE/` of the
  organization's `.github` repo as the default for repos that have no
  `ISSUE_TEMPLATE` folder of their own.
- TanaT and tanat-utils carry two templates, byte-identical between them
  and to what `agents-kit init` writes: `request.md` (What / Why / Done
  when) and `idea.md` (label `idea`). They match the agents-kit process
  (`agents-kit issue create --kind request|idea`). Copy them; do not change
  their text.
- Add `config.yml` with `blank_issues_enabled: true` (no restriction for
  now).
- Out of scope: removing the templates from TanaT or tanat-utils; labels.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/tanat-lab-github
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-8, from 1-shared-ci
inputs:
  - /home/omni/TanaT-Lab/TanaT/.github/ISSUE_TEMPLATE/request.md (read only)
  - /home/omni/TanaT-Lab/TanaT/.github/ISSUE_TEMPLATE/idea.md (read only)
scope:
  write:
    - .github/ISSUE_TEMPLATE/**
  read_only:
    - /home/omni/TanaT-Lab/TanaT/**
checks:
  - cmp .github/ISSUE_TEMPLATE/request.md /home/omni/TanaT-Lab/TanaT/.github/ISSUE_TEMPLATE/request.md
  - cmp .github/ISSUE_TEMPLATE/idea.md /home/omni/TanaT-Lab/TanaT/.github/ISSUE_TEMPLATE/idea.md
  - python3 -c "import yaml,sys; yaml.safe_load(open('.github/ISSUE_TEMPLATE/config.yml'))"
```

## Output contract

### Criteria

- WHEN the change is done THEN `.github/ISSUE_TEMPLATE/request.md` and
  `idea.md` are byte-identical to TanaT's copies.
- WHEN `.github/ISSUE_TEMPLATE/config.yml` is read THEN it is valid YAML
  holding only `blank_issues_enabled: true`.
- WHEN the tree is listed THEN nothing else changed.

### Artifacts

- `.github/ISSUE_TEMPLATE/request.md`, `idea.md`, `config.yml`

### Returns

The commit on `task/1-8`, and the Result section with the checks' output.

## Steps (suggested)

1. Copy the two templates, write `config.yml`.
2. Run the checks.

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
