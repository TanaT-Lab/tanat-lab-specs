---
id: 63-1
kind: task
title: faster test suite
repo: TanaT            # the code repo this task targets
issue: 63          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 63-faster-test-suite                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-23
updated: 2026-12-23
---

# 63-1: faster test suite

## Goal

Cut the test suite's run time by (a) running the Numba-vs-Python consistency tests only for entity metrics that have a Numba path, and (b) running pytest in parallel with pytest-xdist, without losing any real coverage.

## Context

- Issue #63 (milestone v0.10.5), roadmap task T-02d.
- CI takes about 1 h per Python version (`test (3.10)` / `test (3.13)` jobs, `bash scripts/test.sh`).
- `tests/metric/conftest.py` has an `entity_metric` fixture parametrized over every registered entity metric (`hammingentity`, `l2entity`, `combinedentity`). `L2EntityMetric` and `CombinedEntityMetric` have `NUMBA_OPTIM = False` (`src/tanat/metric/entity/type/*/metric.py`), so for them the `*_numba_vs_python` tests in `tests/metric/sequence/` (`test_dtw.py`, `test_edit.py`, `test_lcp.py`, `test_lcs.py`, `test_linear_pairwise.py`, `test_softdtw.py`) compare the Python path with itself. These are the slowest tests of the suite (the 15 slowest, 107-135 s each, are all `test_matrix_numba_vs_python[*-combinedentity]`).
- Local measurement with `pytest -n 16`: 24 min, 4768 passed, 39 skipped, 748 snapshots passed, 0 failures.
- Every other test using `entity_metric` (snapshots, matrix vs pair consistency, compute_matrix...) must keep running for all three metrics: they are the only coverage of the 0.10.4 L2 / Combined features.
- syrupy does not support updating snapshots under xdist: `scripts/test.sh --update` must stay sequential.
- `python3-venv` is missing on this machine, so `scripts/test.sh` cannot create its venv here: build an equivalent env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if the version cannot be computed) and run pytest from it; keep `.venv/` out of git (`.git/info/exclude`).
- PR #62 (`left_join()` utility, #56) was merged into main and ships in 0.10.5: it gets a CHANGELOG line in this task.
- Out of scope: anything under `src/`, other test files, `.github/`. Another session works on #56 in `src/`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 63-1>
branch: task/63-1, from 63-faster-test-suite
inputs:
  - tests/metric/conftest.py
  - tests/metric/sequence/test_{dtw,edit,lcp,lcs,linear_pairwise,softdtw}.py
  - pyproject.toml
  - scripts/test.sh
  - CHANGELOG.md
scope:
  write:
    - tests/metric/conftest.py
    - tests/metric/sequence/test_dtw.py
    - tests/metric/sequence/test_edit.py
    - tests/metric/sequence/test_lcp.py
    - tests/metric/sequence/test_lcs.py
    - tests/metric/sequence/test_linear_pairwise.py
    - tests/metric/sequence/test_softdtw.py
    - pyproject.toml
    - scripts/test.sh
    - CHANGELOG.md
  read_only: [src/, tests/ (other files), .github/workflows/ci.yml]
checks:
  - pytest --collect-only -q --import-mode=importlib tests/metric/sequence | grep numba_vs_python   # no l2entity / combinedentity id
  - pytest -n auto --import-mode=importlib tests/   # full suite, in parallel
```

## Output contract

### Criteria

- WHEN the tests are collected THEN no `*_numba_vs_python*` test has an `l2entity` or `combinedentity` id, and every one still runs for `hammingentity`; the selection is derived from `NUMBA_OPTIM` (e.g. a `numba_entity_metric` fixture parametrized over registered metrics whose class has `NUMBA_OPTIM = True`), not from a hard-coded list of names, so a metric that gains a Numba path is tested again without editing the tests.
- WHEN the diff is read THEN no `skip`, `skipif` or `xfail` was added, and no test other than the `*_numba_vs_python*` ones lost a parameter.
- WHEN `pyproject.toml` is read THEN `pytest-xdist` is in the `test` extra.
- WHEN `bash scripts/test.sh` runs THEN pytest runs with `-n auto` (coverage options kept); WHEN `bash scripts/test.sh --update` runs THEN it stays sequential (no `-n`).
- WHEN the full suite runs with `-n auto` THEN 0 failed, 0 errors, snapshots all passed and none unused; the passed count equals the previous 4775 (main at the start of the task, re-check it) minus the number of removed `*_numba_vs_python*` cases, and the skipped count is unchanged.
- WHEN `CHANGELOG.md` is read THEN the `## [v0.10.5]` entry has two more lines: under `### Fixed`, after the existing bullets, `- Every left join keeps the left row order explicitly (#56)` (PR #62, already merged, ships in 0.10.5); and a new `### Changed` section placed after `### Fixed` with `- Tests: faster suite (parallel run, no Numba consistency tests for metrics without a Numba path)`. Nothing else in the CHANGELOG changes.

### Artifacts

- the files in `scope.write` that need a change.

### Returns

One commit on task/63-1 (`agents-kit commit --role implementer --task 63-1 ...`) and a report with: the number of removed test cases, the passed / skipped counts before and after, the local wall time with `-n auto` and the number of workers.

## Steps (suggested)

1. Collect the current test ids and count the `*_numba_vs_python*` cases per metric.
2. Add the `NUMBA_OPTIM`-based fixture in `tests/metric/conftest.py`, use it in the `*_numba_vs_python*` tests only.
3. Add `pytest-xdist` to the `test` extra; add `-n auto` to the normal branch of `scripts/test.sh`.
4. Add the CHANGELOG line.
5. Run the full suite with `-n auto` (in the background or in shards if it exceeds the tool timeout), compare counts.
6. Commit, report.

## Attempts

## Result

> Filled in by the executor, **always**, even on failure.

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
