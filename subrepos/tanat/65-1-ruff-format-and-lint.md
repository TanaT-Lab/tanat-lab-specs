---
id: 65-1
kind: task
title: ruff format and lint
repo: TanaT            # the code repo this task targets
issue: 65          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 65-shared-ci                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5 (fallback opencode-native / deepseek-v4-flash-0731)
created: 2026-12-29
updated: 2026-12-29
---

# 65-1: ruff format and lint

## Goal

TanaT passes `ruff format --check` and `ruff check` with the shared TanaT-Lab ruff configuration, with the one-time reformat isolated in its own commit and ignored by `git blame`.

## Context

- Issue #65 (adopt the shared CI of TanaT-Lab/.github#1). This task prepares the code for the shared `lint.yml`; 65-2 switches `ci.yml`.
- Same approach as tanat-utils (PR #14, task 12-1): one commit `style: ruff format`, then one commit that fixes the lint errors, adds the reformat commit to `.git-blame-ignore-revs` and switches pre-commit from black to ruff-format. tanat-utils' files to copy the shape from: `.git-blame-ignore-revs` and `.pre-commit-config.yaml` on `TanaT-Lab/tanat-utils` main.
- The PR of this concept is merged with a merge commit, not squashed (maintainer decision, 2026-12-29), so the reformat commit hash stays valid on main.
- TanaT has no ruff config of its own, so the shared `lint.yml` uses the shared `ruff.toml` (`TanaT-Lab/.github` tag `v1`: line-length 88, `select = ["E4", "E7", "E9", "F"]`, ruff 0.17.8). Do not add a ruff config to TanaT: it would replace the shared one entirely.
- Get the shared config outside the repo, e.g. `curl -fsSL https://raw.githubusercontent.com/TanaT-Lab/.github/v1/ruff.toml -o <scratch>/ruff.toml`, and run `uvx ruff@0.17.8 format --config <scratch>/ruff.toml .` / `uvx ruff@0.17.8 check --config <scratch>/ruff.toml .`.
- Measured by the lead-dev on main `1f9018f`: 20 files to reformat; 31 lint errors (F401 ×19, E402 ×6, F841 ×6).
- **Do not run `ruff check --fix`**: several F401 are not dead imports (registration side effects, public re-exports). Fix each site as listed below.
- Maintainer decisions (2026-12-29), per site, following the conventions already in the code:

| Site | Rule | Fix |
|---|---|---|
| `src/tanat/metric/__init__.py` (`L2EntityMetric`, `L2Settings`, `CombinedEntityMetric`, `CombinedEntityMetricSettings`) | F401 | public re-exports forgotten in `__all__`: add them to `__all__`, in the "Entity Metrics" group |
| `src/tanat/__init__.py` (`build_events`, `build_intervals`, `build_states`, `build_trajectories`) | F401 | add an `__all__` listing the package's public API: `build_events`, `build_intervals`, `build_states`, `build_trajectories`, `get_workspace`, `set_workspace`, `SequencePool`, `TrajectoryPool`, `Workspace`, `StoreFactory` |
| `src/tanat/{dataset/access,store/sequence/builder,store/source,visualization/sequence}/__init__.py` (`from . import type as _register_subtypes  # pylint: disable=unused-import`) | F401 | registration side effect: replace the pylint comment by `# noqa: F401`; keep the explanatory comment above the import |
| `src/tanat/cast/__init__.py` (`maybe_downgrade_enum_strict`) | F401 | internal helper, not public: remove it from `cast/__init__.py`; `sequence/base/pool.py` and `trajectory/pool.py` import it from `.cast.base` directly (`...cast.base` / `..cast.base`) |
| `src/tanat/trajectory/pool.py:37` (`from ..core import registry as _registry`) | F401 | unused (the package `__init__` already imports the registry): remove |
| `src/tanat/metric/sequence/type/softdtw/kernels.py:89` (`INF`) | F841 | unused local: remove the line |
| `tests/**` (4 F401, 5 F841) | F401, F841 | dead imports: remove; unused variables: drop the assignment but keep the call if it has an effect (e.g. it must not raise) |
| `doc/source/user-guide/examples/metric_static/static.py` (`matplotlib.pyplot`) | F401 | dead import: remove |
| `doc/source/user-guide/**` gallery scripts (5 E402) | E402 | imports after a `# %%` cell are intended in sphinx-gallery scripts: `# noqa: E402` on those lines |
| `scripts/generate_llms_txt.py:27` | E402 | import after `sys.path.insert`, intended: `# noqa: E402` |

- `[tool.pylint]` in `pyproject.toml` and the other `# pylint:` comments are out of scope (no behaviour change; cleaned later if wanted).
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.6` if needed) and keep `.venv/` out of git (`.git/info/exclude`). The full suite takes about 25 min: run it in the background and wait for it. No `pkill`.
- Test conventions: `testing.md`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/65-1, from 65-shared-ci
inputs:
  - main 1f9018f (polars 2.1, Python 3.11)
  - TanaT-Lab/.github v1 ruff.toml (fetched outside the repo)
  - TanaT-Lab/tanat-utils main: .git-blame-ignore-revs, .pre-commit-config.yaml (shape to copy)
scope:
  write:
    - src/**                    # commit 1: format only; commit 2: the lint sites of the table
    - tests/**
    - doc/**
    - scripts/*.py
    - .git-blame-ignore-revs    # new
    - .pre-commit-config.yaml
  read_only:
    - pyproject.toml
    - .github/**
checks:
  - uvx ruff@0.17.8 format --check --config <scratch>/ruff.toml .
  - uvx ruff@0.17.8 check --config <scratch>/ruff.toml .
  - pytest -n auto --import-mode=importlib tests   # all pass, no snapshot update
```

## Output contract

### Criteria

- WHEN the branch history is read THEN it has exactly two commits: first `style: ruff format` (only the changes made by `ruff format`), then the lint commit.
- WHEN `git diff --stat` of the first commit is read THEN it equals what `ruff format` produces on the base (about 20 files), with no other change.
- WHEN `ruff format --check` and `ruff check` run with the shared config (ruff 0.17.8) THEN both pass.
- WHEN each site of the table is read THEN it is fixed as the table says; no `noqa` other than those listed; no ruff config added to TanaT.
- WHEN `from tanat import *` and `from tanat.metric import *` run THEN `build_events` … `StoreFactory`, and `L2EntityMetric`, `CombinedEntityMetric` are available.
- WHEN `.git-blame-ignore-revs` is read THEN it holds the full hash of the `style: ruff format` commit, with a comment line like tanat-utils'.
- WHEN `.pre-commit-config.yaml` is read THEN black is replaced by `ruff-pre-commit` `v0.17.8` hook `ruff-format`, as in tanat-utils.
- WHEN the test suite runs THEN everything passes with no snapshot update.

### Artifacts

- the reformatted and fixed files, `.git-blame-ignore-revs`, `.pre-commit-config.yaml`

### Returns

Two commits on `task/65-1` via `agents-kit commit --role implementer --task 65-1 ...`, and in the final message: the reformatted file count, the ruff outputs, the suite totals.

## Steps (suggested)

1. Fetch the shared `ruff.toml`; run `ruff format`; commit `style: ruff format`.
2. Fix the table's sites by hand; add `.git-blame-ignore-revs` (hash of commit 1) and switch `.pre-commit-config.yaml`; run both ruff checks; commit.
3. Run the full suite in the background and wait for it.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
