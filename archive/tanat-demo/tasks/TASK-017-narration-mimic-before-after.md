---
id: TASK-017
title: Narration - MIMIC for non-specialists + step 4 before/after
status: done             # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: orchestrator + human
model: -
created: 2026-11-10
updated: 2026-11-10
---

# TASK-017: Narration - MIMIC for non-specialists + step 4 before/after

## Goal

Validated replacement text for two parts of
`demos/mimic-clustering/SCRIPT.md`, applied by TASK-018 together with the
audio regeneration (changing the script alone would leave the audio stale).

## Context

Talk feedback (2026-11): explain MIMIC to non-specialists; show a before/after
of the alignment. Budget: 5 min hard, target <= 4 min 30 wall-clock (3 min 50
today: 3 min 32 of audio + typing/transitions). Estimated +30 s.

MIMIC shifts each patient's dates into the future for de-identification: the
CSV spans 2110-2210. This is what the "before" timeline shows and why the
alignment is needed.

## Output contract (validated by the human, 2026-11-10)

### intro: replace the last paragraph (`{#mimic}...`) with

```
{#mimic}Let's put this into practice on MIMIC-IV, a public database of real, de-identified hospital records from a Boston medical center, widely used in health research. Its open demo covers one hundred patients: every hospital stay, with its admission type, such as emergency, elective or observation. We will turn these raw records into clusters of patient trajectories.
```

### step4: replace the whole section body with

```
First, the cohort on the calendar. Journeys are scattered across a whole century: MIMIC shifts each patient's dates into the future to protect privacy, so calendar dates cannot be compared between patients.

To compare journeys, we align them on a common reference point, called T zero: each patient's first emergency admission.

On the aligned timeline, negative days come before that emergency, positive days after. Every journey now starts from the same point, and patterns become visible.
```

Three paragraphs, matching the three step 4 blocks of TASK-016 (absolute
timeline, `set_t0`, relative timeline).

## Result

### Outcome

Text proposed by the orchestrator and validated as is by the human.
