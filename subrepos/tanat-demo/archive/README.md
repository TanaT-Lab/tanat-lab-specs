# Archive: the old TASK-<NNN> workflow

Read-only. Before 2026-12-22 (ADR-002), tasks were `TASK-<NNN>-<slug>.md`
files in `tasks/`, written by an orchestrator and not versioned; only the board
was. Tasks now follow `agents-kit` (board `../README.md`).

- `board.md`: the old board, TASK-001..029 (status, PRs, waves).
- `TASK-015..029-*.md`: the task files that were still on the orchestrator's
  machine, versioned here so they are not lost. TASK-001..014 files were never
  versioned: only their board rows remain.
