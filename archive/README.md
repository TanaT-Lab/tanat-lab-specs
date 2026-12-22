# Archive: the old TASK-<NNN> workflow

Read-only. Before 2026-12-22 (ADR-002), tasks were `TASK-<NNN>-<slug>.md`
files in `subrepos/<name>/tasks/`, written by an orchestrator and **not
versioned**; only the board `tasks/README.md` was. Tasks now follow
`agents-kit` (see the root `README.md`).

| Path | Content |
|------|---------|
| `tanat-demo/tasks/README.md` | Board of TASK-001..029 (status, PRs, waves). |
| `tanat-demo/tasks/TASK-015..029-*.md` | The task files still on the orchestrator's machine, versioned here so they are not lost. TASK-001..014 files were never versioned: only their board rows remain. |
| `_example_subrepo/tasks/` | The old board and task template (`TASK-000-template.md`). |

The other sub-repos (`tanat`, `tanat-utils`, `tanat-embs`, `tanat-synthea`,
`tanat-graphs`) had empty boards: removed, nothing to archive.
