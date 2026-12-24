---
id: 37-1
kind: task
title: quick store cleanup
repo: TanaT            # the code repo this task targets
issue: 37          # the forge issue N this task is numbered under (N-1, N-2…)
assignee: implementer
mr: 37-quick-store-cleanup                # the concept this task ships into
depends_on: [] # shipped into the concept first, or [] when none
model: claude-native / claude-haiku-5-5
created: 2026-12-24
updated: 2026-12-24
---

# 37-1: quick store cleanup

## Goal

Stores created by the `build_*` shortcuts without a `store_name` live under `<workspace>/tmp/` and are deleted with `weakref.finalize` when their pool is garbage-collected, so `~/.tanat` no longer accumulates `_quick_*` stores.

## Context

- Issue #37. `build_events`, `build_intervals`, `build_states` (`src/tanat/sequence/shortcuts.py`) and `build_trajectories` (`src/tanat/trajectory/shortcuts.py`) build `_quick_<kind>_<hex8>` at the workspace root when `store_name` is `None`, and nothing ever deletes them.
- Maintainer decision (2026-12-24): option A. Ephemeral stores go in `<workspace root>/tmp/`, not in the system temp dir (`/tmp` can be a small tmpfs, and macOS and Windows clean their temp dirs differently).
- Pattern to follow: the virtual stores' GC safety in `SequencePool.__init__` / `_finalize_cleanup` (`src/tanat/sequence/base/pool.py`) and `TrajectoryPool` (`src/tanat/trajectory/pool.py`). Use `weakref.finalize` (not `__del__`), registered on the returned pool, removing the store directory (`shutil.rmtree(path, ignore_errors=True)`).
- A `store_name` given explicitly keeps today's behaviour: a persistent store at the workspace root, never deleted.
- **Shared stores**: check whether a `TrajectoryPool` built by `build_trajectories` from quick sub-pools reads the sub-pools' store directories by path. If it does, a sub-pool's store must not be deleted while a trajectory pool built on it is alive: the finalizer must keep it (e.g. the trajectory pool holds a reference to the sub-pools, or ownership moves). Report what you found in *Opinion / concerns*.
- `Workspace` (`src/tanat/core/workspace.py`): `tmp` is not a store. `list_stores()` must skip it, and `clear_tmp()` must also remove `<root>/tmp/` (leftovers after a crash).
- Environment: `python3-venv` is missing on this machine; build an env with `uv venv .venv && uv pip install -e ".[test]"` (with `SETUPTOOLS_SCM_PRETEND_VERSION=0.10.5` if needed) and keep `.venv/` out of git (`.git/info/exclude`).
- Out of scope: virtual stores, the pool classes' own finalizers (read only, unless the shared-store point above requires a one-line change: then ask via *CLARIFICATION NEEDED* first), docs, CHANGELOG.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/TanaT
worktree: <printed by agents-kit start 37-1>
branch: task/37-1, from 37-quick-store-cleanup
inputs:
  - src/tanat/sequence/shortcuts.py
  - src/tanat/trajectory/shortcuts.py
  - src/tanat/core/workspace.py
  - tests/build/test_shortcuts.py
scope:
  write: [src/tanat/sequence/shortcuts.py, src/tanat/trajectory/shortcuts.py, src/tanat/core/workspace.py, tests/build/test_shortcuts.py, tests/build/__snapshots__/test_shortcuts.ambr, tests/core/test_workspace.py]
  read_only: [src/ (other files), tests/ (other files)]
checks:
  - pytest -n auto --import-mode=importlib tests   # all pass
```

## Output contract

### Criteria

- WHEN `build_events` is called 10 times without `store_name` in a fresh workspace and the pools are dropped (`del` + `gc.collect()`) THEN the workspace root holds no `_quick_*` directory and `<root>/tmp/` holds none either
- WHEN a pool from `build_events` (and `build_intervals`, `build_states`, `build_trajectories`) without `store_name` is alive THEN its store is under `<workspace root>/tmp/` and the pool works as before (existing tests and snapshots unchanged)
- WHEN a shortcut is called with an explicit `store_name` THEN the store is created at the workspace root and is still there after the pool is garbage-collected
- WHEN `build_trajectories` is built from quick sub-pools and the sub-pool variables are deleted and collected THEN the trajectory pool still reads all its data; once it is collected too, no `_quick_*` directory remains
- WHEN `Workspace.list_stores()` is called THEN `tmp` is not listed
- WHEN `Workspace.clear_tmp()` is called THEN `<root>/tmp/` is removed along with the per-store `tmp/` directories
- WHEN `git diff 37-quick-store-cleanup` is read THEN only files in `scope.write` change

### Artifacts

- the files of `scope.write` that need a change

### Returns

One commit on `task/37-1` via `agents-kit commit --role implementer --task 37-1 ...`.

## Steps (suggested)

1. Add one private helper (e.g. in `core/workspace.py`) that returns a fresh ephemeral store path under `<root>/tmp/` and one that registers the cleanup finalizer on a pool.
2. Use it in the four shortcuts when `store_name` is `None`.
3. Handle the shared-store case for `build_trajectories`.
4. Update `list_stores` / `clear_tmp`; add the tests; run the checks; commit.

## Attempts

## Result

### Outcome

### Artifacts produced

### Opinion / concerns

### CLARIFICATION NEEDED
