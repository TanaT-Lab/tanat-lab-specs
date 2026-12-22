---
id: TASK-026
title: swotted-patterns - SCRIPT.md narration
status: done      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: orchestrator + human
created: 2026-11-12
updated: 2026-11-13
---

# TASK-026: swotted-patterns - SCRIPT.md narration

## Goal

A validated `demos/swotted-patterns/SCRIPT.md` (sections intro, step1..6,
end, `{#anchor}` marks for the intro notes) for the "TanaT bridges tools"
story, under 4 min 45 of audio, target <= 4 min 30 wall-clock.

## Decisions (human, 2026-11-12)

- The demo is **standalone**: the intro presents TanaT and MIMIC-IV again
  (shorter than mimic-clustering).
- "Illustration, not a clinical finding" is **said aloud** (step5) **and
  shown** on screen (pipeline print/comment from TASK-025, plus a staging
  note in TASK-027).
- Framing: bridge out (`to_tensor`) and bridge back (static feature +
  timelines); SWoTTeD is one model among others, runs on PyTorch.

## Input contract

```yaml
depends_on: [TASK-025]   # numbers and block contents from blocks.md
inputs:
  - draft: tasks/.exchange/TASK-026/SCRIPT.draft.md (orchestrator, 509 words; demo 1 = 577 words for 4 min 00)
  - tasks/.exchange/TASK-025/blocks.md
```

## Output contract

```yaml
artifacts:
  - text validated by the human, applied in TASK-027 as demos/swotted-patterns/SCRIPT.md
contract:
  - every number said matches the outputs of TASK-025
  - anchors: welcome, what, bridge, mimic, open, model (intro notes)
```

## Result

### Outcome
