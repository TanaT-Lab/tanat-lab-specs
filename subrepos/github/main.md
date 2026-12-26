---
subrepo: github
parent: TanaT Lab        # ../../main.md
status: active           # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-12-23
updated: 2026-12-26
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
- **Versions:** tags are set by a human, never by an agent. Each release has
  an immutable tag `v1.x.y` and the moving tag `v1`, which always points to
  the latest `v1.x.y`. Callers pin `@v1`. A breaking change (an input, a
  secret or a behaviour) starts `v2`. Release commands (here for `v1.0.1`):

  ```bash
  git tag v1.0.1 && git tag -f v1 v1.0.1 && git push origin v1.0.1 && git push -f origin v1
  ```

  The first release, at the end of TanaT-Lab/.github#1, is `v1.0.0` and `v1`.

## Decisions

- 2026-12: one shared CI, pinned to `@v1` (TanaT-Lab/.github#1); releases
  are `v1.x.y` (immutable) plus the moving tag `v1`; a breaking change is `v2`.
- 2026-12: the reusable workflows are tested by `selftest.yml` on a fixture
  package in this repo (`tests/fixture-package/`); PyPI and the GitHub
  release are tested in dry run only. No TestPyPI, no sandbox repo for now.
- 2026-12: lint with ruff (`ruff format` replaces black); the rule set starts
  small (pyflakes-level) and is widened later.

## Workflow conventions

Every reusable workflow of TanaT-Lab/.github#1 follows these rules; task specs
refer to them as "the conventions".

- **File:** `.github/workflows/<name>.yml`, triggered by `on: workflow_call`
  only. It starts with a comment block: what it does, each input, and a
  caller snippet (`uses: TanaT-Lab/.github/.github/workflows/<name>.yml@v1`).
- **`working-directory`** input (string, default `.`): the package root in the
  caller repo. Every `run` step runs there (`defaults.run.working-directory`),
  and every path input is relative to it.
- **`python-version`** input (string, default `"3.13"`) for single-version
  jobs.
- **`ci-ref`** input (string, default `v1`), only in workflows that need a
  file of this repo (a script, the ruff config): they check out
  `TanaT-Lab/.github` at `ci-ref` into `.tanat-ci/` and move it at once to
  `$RUNNER_TEMP/tanat-ci`, so it never lands in the caller's tree (a build or
  a lint would pick it up). The self-test passes the commit under test.
- **Install:** `python -m pip install --upgrade pip`, then
  `pip install ".[<extras>]"` in `working-directory`; the test workflow
  installs editable (`pip install -e`), so coverage measures `src/` layouts
  (issue #3). No venv, and no call to
  the caller's `scripts/*.sh` unless the caller passes it as a command input.
- **Checkout** with `fetch-depth: 0` wherever the package is built or
  installed: versions come from git tags (hatch-vcs).
- **Actions** pinned to their major tag, as today (`actions/checkout@v4`,
  `actions/setup-python@v5`, ...).
- **Permissions:** `permissions: contents: read` at the top; a job that needs
  more declares it, and the caller must grant it (GitHub refuses the call
  otherwise, even when that job is skipped).
- **Dry run:** a workflow with an outside effect (PyPI upload, GitHub release,
  Pages deploy) has a boolean input that skips that effect and does
  everything before it. The self-test always uses it.
- **Checks** (local, before shipping): `uvx --from actionlint-py actionlint
  <workflow>` passes; shell scripts pass `uvx --from shellcheck-py shellcheck`.
  The real run is the self-test on the concept's PR (task 1-9).

## Code location

- **Remote:** [TanaT-Lab/.github](https://github.com/TanaT-Lab/.github)
- **Local path:** `../tanat-lab-github` (its `.agents-kit.yaml` points here)
- **Default branch:** `main`

## Referenced specs

- `README.md` - task board
- `N-M-<slug>.md` - one task spec (`agents-kit new task <slug> --issue N`)
- `../../main.md` - the global (ecosystem) spec
