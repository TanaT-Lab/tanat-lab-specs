# Tasks

Index and global status of this sub-repo's tasks. Each task is one file:
`TASK-<NNN>-<slug>.md` (template: `../../_example_subrepo/tasks/TASK-000-template.md`),
kept locally and **not versioned**; durable findings go in `../main.md`.

## Status legend

- **open**: defined, not started
- **in_progress**: being executed
- **done**: completed and contract satisfied
- **needs_review**: done, awaiting human/orchestrator review
- **rejected**: closed without completion (reason in the task)

## Board

| Task | Title | Status | Depends on |
|------|-------|--------|------------|
| TASK-001 | R package skeleton: `DESCRIPTION`, `.onLoad` with `py_require`, call helper, options, testthat setup | open | - |
| TASK-002 | Spike: Python environment matrix, clean install, cold start, PyPI check, console output (report) | open | 001 |
| TASK-003 | GitHub repo `TanaT-Lab/tanat-r` (human) + CI: R CMD check with Python on 3 OS | open | 001 |
| TASK-004 | Pools: `tt_events` / `tt_intervals` / `tt_states`, `tanat_pool` S3, type conversions, `tt_cast`, `tt_copy` (Signatures First) | open | 001, 002 |
| TASK-005 | Metrics and distances: `tt_entity_metric`, `tt_metric`, `tt_dist` (`dist`), `tt_cross_dist`, `tt_list` (Signatures First) | open | 004 |
| TASK-006 | Clustering: `tt_cluster` (pam, clara, hierarchical), `tanat_clustering`, labels as factor, medoids (Signatures First) | open | 005 |
| TASK-007 | Trajectories: `tt_trajectories`, `tanat_trajectory_pool`, aggregation trajectory metric | open (spec at wave start) | 006 |
| TASK-008 | Criteria and filtering, zeroing (T0 setters) | open (spec at wave start) | 006 |
| TASK-009 | Simulation and dataset accessors, `tt_plot` (matplotlib to image) | open (spec at wave start) | 004 |
| TASK-010 | Generated bindings for registries (approach B): generator script + generated docs | open (spec at wave start) | 005, 006 |
| TASK-011 | TraMineR conversions: `as_tanat(stslist)`, `as_stslist(state pool)` | open (spec at wave start) | 004 |
| TASK-012 | Equivalence tests TanaT vs TraMineR (edit/OM, LCS, LCP, Hamming) on `mvad` and simulated data | open (spec at wave start) | 005, 011 |
| TASK-013 | Two vignettes porting TanaT tutorials (`building_pools`, MOOC) | open (spec at wave start) | wave 3 |
| TASK-014 | Benchmark suite B1 to B4 (`evaluation.md`) and report | open (spec at wave start) | wave 4 |
| TASK-015 | User test with TraMineR users (human) | open (spec at wave start) | 013 |
| TASK-016 | Go / no-go review, decision recorded in `../main.md` (orchestrator + human) | open (spec at wave start) | 014, 015 |
| TASK-017 | Release on r-universe (only on "go") | open (spec at wave start) | 016 |

Waves: 1 = 001-003 (setup and de-risking) / 2 = 004-006 (first end-to-end
slice) / 3 = 007-010 (coverage) / 4 = 011-012 (TraMineR) / 5 = 013-016
(evaluation, `../evaluation.md`) / 6 = 017 (release, only on "go").
Task specs are written when their wave starts, so their contracts include the
actual outputs of the previous tasks; TASK-001 to TASK-006 are written.

Not on this board (requests to other sub-repos, see `../main.md`
"Interfaces"): switch to disable the PyPI version check (`tanat-utils`),
numba `cache=True` and a quiet mode (`tanat`).

## Transient exchange

Intermediate exchange between orchestrator and coders goes in
`tasks/.exchange/` (git-ignored). The `TASK-*.md` files are git-ignored too:
only this board is versioned, and what a task teaches (decisions, findings)
goes into `../main.md`.
