---
id: 37-2
kind: task
title: store owned cleanup
repo: TanaT            # the code repo this task targets
issue: 37          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 37-quick-store-cleanup                # the concept this task ships into
depends_on: [37-1] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-26
updated: 2026-12-26
---

# 37-2: store owned cleanup

## Goal

Move the cleanup of ephemeral stores from the `build_*` shortcuts into the store layer, built on `tempfile.TemporaryDirectory`, so that a store under `<workspace>/tmp/` is deleted once no store object opened on its path is alive, however its pool was created.

## Context

- Issue #37, follow-up to 37-1 (same concept `37-quick-store-cleanup`, PR #69, not merged). Maintainer review of PR #69 (2026-12-26): the cleanup must not live in the shortcuts ("not the only way to init an obj"), and the local import in `core/workspace.py` must go. Maintainer motto: do not reinvent the wheel; simple, clear, modular code.
- Today (37-1): each shortcut calls `remove_store_on_collect(pool, store_path)` (`core/workspace.py`), which relies on `_EXITING`, `_register_exit_marker`/`atexit`, an owner weakref, and in `build_trajectories` a `_sub_pools` hold plus the no-op `_release_sub_pools` finalizer. A pool opened on the same path by another route (`EventSequencePool(store=path)`, `TrajectoryPool._build_pools` reopening linked sub-stores by path) is not protected.
- Agreed design (maintainer decision, option B):
  - A small module in the store layer (e.g. `src/tanat/store/base/ephemeral.py`) owns a `weakref.WeakValueDictionary` mapping a resolved store path to its `tempfile.TemporaryDirectory` handle.
  - `new_ephemeral_store(kind: str, parent: Path) -> TemporaryDirectory` creates `TemporaryDirectory(prefix=f"_quick_{kind}_", dir=parent, ignore_cleanup_errors=True)` (`parent.mkdir(parents=True, exist_ok=True)` first), registers it, and returns it. The caller keeps the handle alive until the pool is built.
  - `BaseStore.__init__` (`src/tanat/store/base/store.py`) looks its resolved `root_path` up in that registry and keeps a strong reference to the handle when found (e.g. `self._ephemeral = lookup(root_path)`). Every store object opened on that path therefore keeps the directory alive (pool, `subset`/`copy` views, sub-stores reopened by a trajectory pool). When the last one is collected, `TemporaryDirectory`'s own finalizer deletes the directory; at interpreter exit it does as well. No custom `atexit`, no exit flag, no owner check.
  - The location stays `<workspace root>/tmp/` (not the system temp dir): `TemporaryDirectory` is used only for its cleanup.
  - Shortcuts: when `store_name` is `None`, `tmp = new_ephemeral_store("<kind>", get_workspace().tmp_dir)`, build into `tmp.name`, build the pool, return it. Nothing else. `get_workspace` is imported at module top level from `tanat.core.context` (or wherever the shortcuts already get it).
  - `core/workspace.py`: keep `tmp_dir`, `list_stores()` skipping `tmp`, and `clear_tmp()` removing `<root>/tmp/`. Remove `new_ephemeral_store`, `new_ephemeral_store_path` (replaced), `remove_store_on_collect`, `_remove_store_dir`, `_EXITING`, `_mark_exiting`, `_register_exit_marker` and the now unused imports.
  - `trajectory/shortcuts.py`: remove the `_sub_pools` hold and `_release_sub_pools`. The trajectory pool's reopened sub-stores hold the handles of their ephemeral sub-stores through the registry, as long as the sub-pools are alive when `build_trajectories` runs.
- **Amendment (2026-12-26, maintainer decision after the first attempt, commit `39b7c80`)**:
  - Gap found by the implementer: `TrajectoryStore` opens its linked sub-stores lazily, so a quick trajectory pool reopened by path (`TrajectoryPool(store=path)`) holds no handle on its ephemeral sub-stores; once the original pools are collected, the sub-store directories are deleted and the reopened pool fails with `FileNotFoundError`.
  - Fix (option A): in `TrajectoryStore.__init__` (`src/tanat/store/trajectory/store.py`), read `store_links` and keep the ephemeral handle of each linked sub-store (`lookup_ephemeral_store(self._root_path / rel)`) in an attribute, without opening the sub-stores (they stay lazy). Then remove the forced `_ = tpool._store.sequence_stores` (and its comment) from `build_trajectories`.
  - Multiprocessing: no fork guard (no `os.register_at_fork`, no custom handle class): keep `tempfile.TemporaryDirectory`. A forked child that drops its copy of a handle deletes the directory under the parent; document it instead. In the docstring of each shortcut, next to `store_name`, add one sentence: with `multiprocessing`, pass an explicit `store_name` (a named store is never deleted automatically).
- Watch for import cycles: `core/workspace.py` imports `store.factory`; the new store module must not import `tanat.core` (the shortcuts pass `parent`). No function-local import in the diff.
- Store names: `_quick_<kind>_<random>` (the random suffix is `TemporaryDirectory`'s, no longer `hex8`); update docstrings that say `<hex8>`.
- Out of scope: the redundancy between `build_events` / `build_intervals` / `build_states` beyond what this task removes (maintainer decision: later, see after this fix), `save(destination=...)`, virtual stores, docs, CHANGELOG.
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`). The machine is heavily loaded: run `tests/build tests/core` first, then the full suite once, in the background, and wait for it.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 37-2>
branch: task/37-2, from 37-quick-store-cleanup
inputs:
  - src/tanat/core/workspace.py
  - src/tanat/sequence/shortcuts.py
  - src/tanat/trajectory/shortcuts.py
  - src/tanat/store/base/store.py
  - tests/build/test_shortcuts.py
  - tests/core/test_workspace.py
scope:
  write: [src/tanat/store/base/ephemeral.py, src/tanat/store/base/store.py, src/tanat/store/trajectory/store.py, src/tanat/core/workspace.py, src/tanat/sequence/shortcuts.py, src/tanat/trajectory/shortcuts.py, tests/build/test_shortcuts.py, tests/core/test_workspace.py, tests/store/test_ephemeral.py]
  read_only: [src/ (other files), tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests/build tests/core   # all pass
  - pytest -n auto --import-mode=importlib tests                    # all pass
```

## Output contract

### Criteria

- WHEN `build_events` is called 10 times without `store_name` and the pools are dropped and collected THEN no `_quick_*` directory remains at the workspace root or under `<root>/tmp/`
- WHEN a quick pool is dropped while another pool opened on the same path by its constructor (`EventSequencePool(store=path, ...)`) is alive THEN the directory stays and that pool reads its data; once both are collected, the directory is gone
- WHEN a trajectory pool is built from quick sub-pools and the sub-pool variables are deleted and collected THEN the trajectory pool still reads all its data; once it is collected too, no `_quick_*` directory remains
- WHEN a quick trajectory pool is reopened by path (`TrajectoryPool(store=path, ...)`) while the originals are alive, and the original trajectory pool and sub-pools are then deleted and collected THEN the reopened pool still reads all its data; once it is collected too, no `_quick_*` directory remains
- WHEN `build_trajectories` is read THEN it does not access `tpool._store`
- WHEN a persistent trajectory store is opened THEN its sub-stores are still opened lazily (no `SequenceStore` is built in `TrajectoryStore.__init__`)
- WHEN the shortcuts' docstrings are read THEN each tells to pass an explicit `store_name` with `multiprocessing`
- WHEN a `subset()` or `copy()` view of a quick pool outlives the pool THEN the view still reads its data
- WHEN a shortcut is called with an explicit `store_name` THEN the store is created at the workspace root and persists after GC
- WHEN `list_stores()` / `clear_tmp()` are called THEN they behave as in 37-1
- WHEN the diff is read THEN `remove_store_on_collect`, `_EXITING`, `_register_exit_marker`, `atexit`, `_sub_pools` and `_release_sub_pools` no longer appear in `src/`, the shortcuts contain no cleanup code, and no function-local `import` is added
- WHEN `git diff 37-quick-store-cleanup` is read THEN only files in `scope.write` change

### Artifacts

- the files of `scope.write` that need a change

### Returns

One commit on `task/37-2` via `agents-kit commit --role implementer --task 37-2 ...`.

## Steps (suggested)

1. Add the store-layer module (registry, `new_ephemeral_store`, lookup) and the handle lookup in `BaseStore.__init__`.
2. Rewrite the four shortcuts' ephemeral branch; remove the 37-1 machinery from `core/workspace.py` and `trajectory/shortcuts.py`.
3. Adapt the 37-1 tests that target removed internals; add the constructor-reopen test; run the checks; commit.

## Attempts

- 2026-12-26 #1: commit 39b7c80, CLARIFICATION (reopened quick trajectory pool loses its sub-stores) / spec amended: hold linked sub-store handles in `TrajectoryStore.__init__`, drop the forced open in `build_trajectories`, document multiprocessing; continue from 39b7c80 with a second commit

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
