---
subrepo: github
parent: TanaT Lab        # ../../main.md
status: active           # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-12-23
updated: 2026-12-23
tags: [ci, github-actions, org-defaults]
---

# github - sub-repo spec

## Purpose / role in the ecosystem

The organization's `.github` repo: the profile page, the default community
files (issue templates) and the shared CI of the TanaT-Lab Python packages.

## Goal

One copy of the CI logic for every TanaT-Lab Python package: a fix lands once
and every package gets it through a pinned tag.

## Scope

- **In scope:**
  - `profile/README.md`: the organization's public profile.
  - Reusable workflows (`on: workflow_call`) under `.github/workflows/`:
    tests (Python matrix, pytest-xdist, coverage), lint (ruff), publish to
    PyPI, GitHub release, docs.
  - The CI-only scripts, in one copy (e.g. `extract_changelog.sh`).
  - The shared ruff configuration (`ruff format --check`, `ruff check` with a
    small rule set to start).
  - The organization's default issue templates.
  - A self-test of the reusable workflows, on a fixture package in this repo.
- **Out of scope:**
  - Adopting the shared workflows in a package repo (tracked in that repo,
    e.g. TanaT#65, tanat-utils#12).
  - Reformatting a package repo with ruff.
  - Local dev scripts (`test.sh`, `install_in_venv.sh`, ...), which stay in
    each package repo for now.

## Interfaces with other sub-repos

- **Consumed by** `tanat` and `tanat-utils` (then the other packages), whose
  `ci.yml` calls `TanaT-Lab/.github/.github/workflows/<name>.yml@v1`.
- The workflow inputs and secrets are a public contract: a breaking change
  needs a new major tag (`@v2`).
- Tags (`v1`, ...) are set by a human, never by an agent.

## Decisions

- 2026-12: one shared CI, pinned to `@v1` (TanaT-Lab/.github#1).
- 2026-12: lint with ruff (`ruff format` replaces black); the rule set starts
  small (pyflakes-level) and is widened later.

## Code location

- **Remote:** [TanaT-Lab/.github](https://github.com/TanaT-Lab/.github)
- **Local path:** `../tanat-lab-github` (its `.agents-kit.yaml` points here)
- **Default branch:** `main`

## Referenced specs

- `README.md` - task board
- `N-M-<slug>.md` - one task spec (`agents-kit new task <slug> --issue N`)
- `../../main.md` - the global (ecosystem) spec
