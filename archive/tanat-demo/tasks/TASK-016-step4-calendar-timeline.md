---
id: TASK-016
title: Step 4 shows the cohort on the calendar before the alignment
status: done                    # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-10
updated: 2026-11-10
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-step4
---

# TASK-016: Step 4 shows the cohort on the calendar before the alignment

## Goal

Step 4 ("Align") draws the emergency cohort in calendar time first, then sets
T0, then draws the aligned timeline, so the audience sees a before/after.

## Context

Talk feedback: show a before/after of the alignment. MIMIC shifts each
patient's dates into the future for privacy (the CSV spans 2110-2210), so in
calendar time the journeys are scattered across a century; aligned on T0 they
become comparable. The narration for this (3 paragraphs, one per block) is
already validated (TASK-017) and is applied later (TASK-018): do not touch
`SCRIPT.md` or the audio here.

Keep it small: one new block in the pipeline, block ids renumbered, staging
updated. The side-by-side layout is a later task (TASK-019): here the three
blocks stay stacked, as every other step.

TanaT's timeline is in calendar time by default (`time_mode="absolute"`).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-step4   # branch task/016-step4-calendar, from main @ 93ed0c1
depends_on: [TASK-015]
inputs:
  - demos/mimic-clustering/pipeline.py   # blocks '# %% 4a' (set_t0) and '# %% 4b' (relative timeline)
  - demos/mimic-clustering/config.js     # station 4: blocks ['4a', '4b']
  - tests/                               # tests that name step 4 blocks, if any
```

## Output contract

```yaml
artifacts:
  - demos/mimic-clustering/pipeline.py
  - demos/mimic-clustering/config.js
  - tests/* only where they reference the step 4 block ids
contract:
  - pipeline.py step 4 becomes three blocks, in this order:
      4a (new): calendar-time timeline of emergency_pool, before set_t0:
          # The cohort on the calendar, before any alignment
          SequenceVisualizer.timeline(allow_large=True) \
              .colors(ADMISSION_COLORS) \
              .title("Emergency Cohort (Calendar Time)") \
              .draw(emergency_pool, entity_feature="admission_type")
      4b: the former 4a (set_t0 + print), code unchanged
      4c: the former 4b (relative timeline), code unchanged
  - config.js station 4: blocks ['4a', '4b', '4c']; nothing else changes.
  - No change to the player, CSS, SCRIPT.md, audio, other steps.
  - generate_all.py produces the new figure; whole suite green.
returns: commits on task/016-step4-calendar + Result filled below, incl. the
  path of one screenshot of step 4 at 1280x720 after its display completes
  (saved under the specs tasks/.exchange/tmp/ folder)
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py        # outputs/ is generated, not versioned
$U pytest tests -q
```

`tests/test_player_framing.py` shows how to drive the player fast and take a
screenshot (sped-up `window.sleep`).

## Steps (suggested)

1. Generate outputs, run the suite (baseline).
2. Edit pipeline.py and config.js; regenerate; fix tests naming step 4 ids.
3. Run the suite; take the screenshot; one commit, message style as in
   `git log`.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Step 4 of the mimic-clustering pipeline now shows the cohort on the calendar
before any alignment. pipeline.py step 4 is split into three blocks, in order:
- **4a (new)**: `SequenceVisualizer.timeline(allow_large=True)` in default
  absolute/calendar time, title "Emergency Cohort (Calendar Time)", drawn on
  `emergency_pool` **before** `set_t0` (code as specified in the contract).
- **4b**: the former 4a (set_t0 + print), code unchanged.
- **4c**: the former 4b (relative timeline), code unchanged.

config.js station 4 now lists `blocks: ['4a', '4b', '4c']`; nothing else changed
(player, CSS, SCRIPT.md, audio, other steps untouched).

Verification:
- `generate_all.py mimic-clustering` regenerated cleanly; outputs.json block ids
  are `['1a','1b','2a','2b','3a','3b','4a','4b','4c','5a','5b','6a']` and a new
  `4a.png` figure is produced (1517x767, ~120KB, distinct from the relative 4c).
- Full suite: `pytest tests -q` → **48 passed**.
- Player screenshot of step 4 taken at 1280x720 after its display completed
  (station 4 shows 3 blocks).

Commit on `task/016-step4-calendar`: `9b28256` "feat: step 4 shows the cohort in
calendar time before the alignment" (no trailer lines).

### Artifacts produced

- `demos/mimic-clustering/pipeline.py` (3-block step 4)
- `demos/mimic-clustering/config.js` (station 4 blocks)
- `outputs/4a.png` (regenerated, not versioned)
- Screenshot: `.../tasks/.exchange/tmp/opencode/step4_1280x720.png`
  (1280x720, after station 4 display completes)

### Opinion / concerns

- No tests referenced the step 4 block ids, so none needed updating; the only
  block-id change was in config.js, which I verified.
- The side-by-side before/after layout is intentionally left for TASK-019; the
  three blocks stay stacked, matching every other step, as specified.
- Note: this model cannot render images, so I verified the new figure by
  dimensions/size and successful regeneration rather than visual inspection.

### CLARIFICATION NEEDED
