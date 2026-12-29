---
id: 37-3
kind: task
title: readable shortcuts
repo: TanaT            # the code repo this task targets
issue: 37          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 37-quick-store-cleanup                # the concept this task ships into
depends_on: [37-2] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-29
updated: 2026-12-29
---

# 37-3: readable shortcuts

## Goal

Make the ephemeral-store code of the four `build_*` shortcuts readable: rename the store-layer helpers after what they return, and replace the `tmp = ... if ... else ...` / `tmp.name if tmp else store_name` pattern with one context manager, `store_location`, in `src/tanat/core/path.py`. No behavior change.

## Context

- Issue #37, follow-up to 37-2 (same concept `37-quick-store-cleanup`, PR #69, not merged). Maintainer readability remark on PR #69 (2026-12-29, relayed by lead-dev A, agreed by the maintainer):
  - `new_ephemeral_store` returns a `TemporaryDirectory` handle, not a store: the name misleads.
  - In the shortcuts, creating `tmp` and passing `tmp.name if tmp else store_name` hides its only purpose (keeping the directory alive until the pool is opened).
- Agreed design:
  - Rename in `src/tanat/store/base/ephemeral.py`: `new_ephemeral_store` → `ephemeral_store_dir`, `lookup_ephemeral_store` → `lookup_ephemeral_dir`; update every caller (`store/base/store.py`, `store/trajectory/store.py`, the shortcuts) and `tests/store/test_ephemeral.py`. No alias for the old names (unreleased code).
  - Add to `src/tanat/core/path.py`, next to `resolve_path`, a public context manager (`contextlib.contextmanager`):
    ```python
    @contextmanager
    def store_location(store_name: str | None, kind: str) -> Iterator[str]:
        """Yields where to build a store: store_name, or an ephemeral dir kept alive for the block."""
        if store_name:
            yield store_name
        else:
            tmp = ephemeral_store_dir(kind, get_workspace().tmp_dir)
            yield tmp.name
    ```
    The local `tmp` keeps the handle alive until the `with` block exits (by then the pool's store holds it); `yield ephemeral_store_dir(...).name` would let it be collected at once. `core` may import the store layer (`core/workspace.py` already imports `store.factory`); the store layer must not import `tanat.core`.
  - Each shortcut becomes, e.g.:
    ```python
    with store_location(store_name, "event") as location:
        return EventSequencePool(
            store=builder.build(location, exist_ok=True),
            id_column=id_column,
            time_column=time_column,
        )
    ```
    In `build_trajectories`, the builder is prepared before the `with`; only `builder.build(...)` and the `TrajectoryPool(...)` construction go inside it. The `pool = ...; return pool` leftovers go. The shortcuts no longer import `get_workspace` or the ephemeral module if unused.
  - Tests: reuse the existing fixtures and helpers (`tests/build/test_shortcuts.py`: `fresh_workspace`, `_quick_dirs`, `_pool_store`; `tests/store/test_ephemeral.py`; `tests/core/`). Add at most a short test of `store_location` (named → yields the name, creates nothing; unnamed → yields a path under `<workspace>/tmp/` that exists inside the block and is gone once the block exits and nothing else holds it) in the existing core test module that fits (e.g. a `tests/core/test_path.py` if one exists, else `tests/core/test_workspace.py`).
- Out of scope: any behavior change, the redundancy between the sequence shortcuts beyond the lines this task rewrites, multiprocessing, docs, CHANGELOG.
- Environment: build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed), `.venv/` stays out of git. The machine is heavily loaded: run `tests/build tests/core tests/store` first, then the full suite once, in the background, and wait for it.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 37-3>
branch: task/37-3, from 37-quick-store-cleanup
inputs:
  - src/tanat/store/base/ephemeral.py
  - src/tanat/core/path.py
  - src/tanat/sequence/shortcuts.py
  - src/tanat/trajectory/shortcuts.py
  - tests/build/test_shortcuts.py
  - tests/store/test_ephemeral.py
scope:
  write: [src/tanat/store/base/ephemeral.py, src/tanat/store/base/store.py, src/tanat/store/trajectory/store.py, src/tanat/core/path.py, src/tanat/sequence/shortcuts.py, src/tanat/trajectory/shortcuts.py, tests/build/test_shortcuts.py, tests/store/test_ephemeral.py, tests/core/]
  read_only: [src/ (other files), tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests/build tests/core tests/store   # all pass
  - pytest -n auto --import-mode=importlib tests                                # all pass
```

## Output contract

### Criteria

- WHEN `src/` and `tests/` are searched THEN `new_ephemeral_store` and `lookup_ephemeral_store` no longer appear; `ephemeral_store_dir` and `lookup_ephemeral_dir` are used instead
- WHEN `src/tanat/core/path.py` is read THEN it defines the context manager `store_location(store_name, kind)` with a one-line docstring, next to `resolve_path`
- WHEN the four shortcuts are read THEN each builds its store inside `with store_location(store_name, "<kind>") as location:`, with no `tmp` variable, no `if/else` on `store_name`, and no `pool = ...; return pool`
- WHEN `store_location` is used with a name THEN it yields that name and creates no directory
- WHEN `store_location` is used without a name THEN it yields a directory under `<workspace>/tmp/` that exists inside the block, and is deleted once the block has exited and no store holds it
- WHEN the 37-1 and 37-2 tests of `tests/build/test_shortcuts.py` and `tests/store/test_ephemeral.py` run THEN they pass, changed only for the renames
- WHEN the store layer (`src/tanat/store/`) is read THEN it does not import `tanat.core`; no function-local `import` is added
- WHEN the new tests are read THEN they use the existing fixtures and helpers, and add no duplicate of them
- WHEN `git diff 37-quick-store-cleanup` is read THEN only files in `scope.write` change

### Artifacts

- the files of `scope.write` that need a change

### Returns

One commit on `task/37-3` via `agents-kit commit --role implementer --task 37-3 ...`.

## Steps (suggested)

1. Rename the two helpers and their callers and tests.
2. Add `store_location` to `core/path.py`; rewrite the four shortcuts with it.
3. Add the short `store_location` test; run the checks; commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
