---
id: 1-1
kind: task
title: version check errors
repo: tanat-utils            # the code repo this task targets
issue: 1          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 1-version-check-errors                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-22
updated: 2026-12-22
---

# 1-1: version check errors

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

`check_latest_version` never raises on network or HTTP failures, and can be
skipped through the environment (`TANAT_NO_VERSION_CHECK=1`, or `CI` set).

## Context

- Issue tanat-utils#1 (milestone v0.1.1): `check_latest_version` is called at
  `import tanat` and queries PyPI with `timeout=0.5`. A timeout while
  **reading** the response raises `TimeoutError`, which is not a
  `urllib.error.URLError`, so it is not caught and `import tanat` fails
  (seen in tanat-demo CI). Connect timeouts are wrapped in `URLError` and are
  already caught; only the read path leaks.
- Reproduction from the issue (must no longer raise):

  ```python
  import urllib.request
  from unittest import mock

  class SlowResponse:
      def __enter__(self): return self
      def __exit__(self, *a): return False
      def read(self): raise TimeoutError("The read operation timed out")

  with mock.patch.object(urllib.request, "urlopen", return_value=SlowResponse()):
      from tanat_utils import check_latest_version
      check_latest_version("tanat")   # -> TimeoutError today
  ```

- This is a **patch release (0.1.1)**: change nothing else in tanat-utils.
  The settings redesign (Component) is planned for 0.2.0, not here.
- The package version comes from git tags (hatch-vcs): do not edit any
  version string.
- Code: `src/tanat_utils/check_version.py`; tests:
  `tests/test_check_version.py`; `CHANGELOG.md`.

## Input contract

```yaml
repo: TanaT-Lab/tanat-utils
worktree: <printed by agents-kit start>   # the implementer works only here
branch: task/1-1, from 1-version-check-errors
inputs:
  - src/tanat_utils/check_version.py
  - tests/test_check_version.py
  - CHANGELOG.md
scope:
  write:
    - src/tanat_utils/check_version.py
    - tests/test_check_version.py
    - CHANGELOG.md
  read_only:
    - src/
    - tests/
    - pyproject.toml
checks:
  - bash scripts/test.sh
```

## Output contract

### Criteria

- WHEN `urlopen` returns a response whose `read()` raises `TimeoutError`
  (the issue's reproduction) THEN `check_latest_version` returns `None`,
  raises nothing and emits no warning.
- WHEN `urlopen` raises any `OSError` (`urllib.error.URLError`,
  `TimeoutError`, `ConnectionError`, …) or any `http.client.HTTPException`
  (e.g. `http.client.RemoteDisconnected`, `http.client.IncompleteRead`)
  THEN `check_latest_version` raises nothing and emits no warning.
- WHEN the exception tuple is read THEN it lists `OSError` and
  `http.client.HTTPException` in place of `urllib.error.URLError`; the
  existing `PackageNotFoundError`, `json.JSONDecodeError`, `KeyError`,
  `ValueError` stay caught. No bare `except:` / `except Exception`.
- WHEN the environment variable `TANAT_NO_VERSION_CHECK` equals `"1"` THEN
  the check is skipped: `urlopen` is not called and no warning is emitted.
- WHEN the environment variable `CI` is defined (present in `os.environ`,
  whatever its value) THEN the check is skipped: `urlopen` is not called.
- WHEN neither variable is set and PyPI reports a newer version THEN the
  existing `UserWarning` is still emitted (current behaviour unchanged).
- WHEN the test suite runs THEN no test reaches the real network: every test
  that would call `urlopen` patches it, and the tests clear
  `TANAT_NO_VERSION_CHECK` and `CI` (e.g. `monkeypatch.delenv(...,
  raising=False)`) where they rely on the check running, so they pass both
  locally and under CI.
- WHEN `CHANGELOG.md` is read THEN it has a `## [v0.1.1]` entry above
  `v0.1.0` with a `### Fixed` line (read timeouts and HTTP errors no longer
  escape `check_latest_version`, refs #1) and an `### Added` line
  (`TANAT_NO_VERSION_CHECK=1` and `CI` skip the check).
- WHEN `bash scripts/test.sh` runs THEN it passes.
- WHEN the diff is read THEN it touches only the three files in
  `scope.write`.

### Artifacts

- `src/tanat_utils/check_version.py` (fix + env skip, docstring mentions
  the two variables)
- `tests/test_check_version.py` (new tests for each criterion above)
- `CHANGELOG.md` (v0.1.1 entry)

### Returns

One commit on `task/1-1` made with `agents-kit commit --role implementer
--task 1-1 ...`, and the Result section below filled in.

## Steps (suggested)

1. Add an early return at the top of `check_latest_version` when
   `os.environ.get("TANAT_NO_VERSION_CHECK") == "1"` or `"CI" in os.environ`.
2. Replace `urllib.error.URLError` with `OSError, http.client.HTTPException`
   in the `except` tuple (import `http.client`, drop the unused
   `urllib.error` import if it becomes unused).
3. In the tests, add an autouse fixture that deletes `CI` and
   `TANAT_NO_VERSION_CHECK`; add tests: slow read (issue reproduction),
   parametrized `OSError`/`HTTPException` subclasses, env skip for each
   variable asserting `urlopen` is not called.
4. Add the CHANGELOG entry (date: December 2026).
5. Run `bash scripts/test.sh`.

## Attempts

- 2026-12-22 #1: launched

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
