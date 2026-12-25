# Tasks

Index and global status of this sub-repo's tasks. Each task is one file:
`TASK-<NNN>-<slug>.md` (template: `../../_example_subrepo/tasks/TASK-000-template.md`).

## Status legend

- **open**: defined, not started
- **in_progress**: being executed
- **done**: completed and contract satisfied
- **needs_review**: done, awaiting human/orchestrator review
- **rejected**: closed without completion (reason in the task)

## Board

| Task | Title | Status | Depends on |
|------|-------|--------|------------|
| TASK-001 | State of the art of sequence encoding methods, mapped onto the tanat-embs backbone | needs_review | - |
| TASK-002 | Reorganize the tanat-embs framework into a minimal set of reusable building blocks | open | TASK-001 (approved) |
| TASK-003 | Write the specifications that implement the approved framework design | open | TASK-002 (approved) |

## Transient exchange

Intermediate exchange between orchestrator and coders goes in
`tasks/.exchange/` (git-ignored). The `TASK-*.md` files are git-ignored too:
only this board is versioned, and what a task teaches (decisions, findings)
goes into `../main.md`.
