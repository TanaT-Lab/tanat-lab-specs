---
id: TASK-027
title: swotted-patterns - staging, narration audio, screenshot review
status: done    # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: claude-sonnet (atomic-coder subagent)
created: 2026-11-12
updated: 2026-11-13
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-pipeline
---

# TASK-027: swotted-patterns - staging, narration audio, screenshot review

## Goal

Make `demos/swotted-patterns/` a complete, playable demo: validated
narration in `SCRIPT.md`, its audio, `config.js` staging (intro notes,
6 stations, outro), all tests green, and screenshots proving it reads well.
The human's brief: **simple, catchy, clear, accessible**.

## Context

- Same worktree and branch as TASK-025 (`task/025-swotted-pipeline`, its
  commits 7f54edf, 6f8b9f7 on top of the spike): continue on it.
- Read first: `/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-025/blocks.md`
  (block ids, shown/hidden, outputs, figures, proposed stations).
- Narration: **validated text** at
  `/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-026/SCRIPT.draft.md`
  (496 words). Copy it verbatim to `demos/swotted-patterns/SCRIPT.md`. Only
  allowed edits: a number that does not match `outputs.json` (fix the number,
  say so in Result). Intro anchors: `welcome, what, bridge, mimic, open, model`.
- Model staging on `demos/mimic-clustering/config.js` (structure, comments,
  `intro.notes` with `at`/`delay`, `visualizations`, `outro.takeaways` with
  `{lines}`, `stations`). The player, landing and CSS are shared: **do not
  change `core/`** unless a test proves the new demo cannot be staged
  otherwise (then stop and explain in Result).
- Stations (from blocks.md): 1 `['1a','1b']` build_events; 2 `['2a']`
  EntityCriterion; 3 `['3a']` to_tensor; 4 `['4a','4c']` SWoTTeD fit;
  5 `['5b','5c']` patterns; 6 `['6a','6b','6d']` add_static_features +
  timeline().facet(). Names short and plain (e.g. Load, Filter, To tensor,
  Learn, Patterns, Back to TanaT).
- Intro notes: few, short, plain English, shown when said. Must include:
  the bridge idea (a small SVG: trajectories -> tensor -> model -> back to
  TanaT, in the spirit of `workflow-viz` of demo 1), MIMIC-IV key facts
  (real, de-identified, Boston; open demo 100 patients, procedures), and
  "SWoTTeD: learns temporal patterns, runs on PyTorch; any tensor model
  would do".
- "Illustration, not a clinical finding" is **said** (step5 narration) **and
  shown**: the 5b print does it; also make it visible in the staging if the
  config offers a natural place (e.g. station description), without
  touching `core/`.
- Outro takeaways (3, short): trajectories -> tensor in one call;
  learned patterns back as a patient attribute; `{lines}` lines, every
  output really ran. No clinical claim.
- Audio: `uv run tools/tts.py swotted-patterns` (Kokoro-82M, CPU, cached by
  hash, voice `af_heart`; fails above 4 min 45). Target audio <= 4 min 15.
  mp3 + `audio/manifest.json` are versioned, as for demo 1.
- Tests: many `tests/test_player_*.py` target mimic-clustering. Add the
  minimum to cover the new demo (at least: it loads, every listed block exists
  in outputs.json and no hidden block is listed, intro note anchors exist in
  the manifest). Front tests use fixed ports 8722/8723: if another pytest run
  holds them, wait and retry, do not edit ports.
- Venv: `/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/tmp/opencode/cpu-venv`
  (has swotted, CPU torch, pytest, playwright; Chromium is in
  `~/.cache/ms-playwright`). TTS runs through `uv run` (its own deps).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-pipeline   # branch task/025-swotted-pipeline @ 6f8b9f7
depends_on: [TASK-025, TASK-026]
inputs:
  - tasks/.exchange/TASK-025/blocks.md
  - tasks/.exchange/TASK-026/SCRIPT.draft.md (validated)
  - demos/mimic-clustering/{config.js,SCRIPT.md,audio/manifest.json} as models
```

## Output contract

```yaml
artifacts:
  - demos/swotted-patterns/SCRIPT.md
  - demos/swotted-patterns/audio/*.mp3 + audio/manifest.json
  - demos/swotted-patterns/config.js
  - tests covering the new demo
  - screenshots in /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-027/ (landing; intro with notes; each station end; final screen) at 1920x1080 and 1280x720
contract:
  - "`python generate_all.py` then `pytest tests/` all green in the venv, front tests included (state counts)"
  - audio total <= 4 min 45 (report the total and per section)
  - no change under core/ (or a stop + explanation)
  - every station's newest output is framed on 1920x1080 and 1280x720 (screenshots); figures readable
  - landing shows both demo cards
returns: commits on the branch (git log --oneline 6f8b9f7..HEAD), audio durations, test counts, screenshot paths, any problem seen on the screenshots; no push, no PR
```

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done, needs review. 6 commits on `task/025-swotted-pipeline` (6f8b9f7..a868232):

```
a868232 test: swotted-patterns staging, audio anchors and playthrough
23a2191 feat(demo): stage swotted-patterns (intro notes, 6 stations, takeaways)
b96fd9f fix(demo): shorten the swotted-patterns subtitle so it fits the player header
57e3620 fix(demo): widen the 5c heatmaps so labels stay readable at 720p
f4732c0 feat(demo): swotted-patterns narration audio (Kokoro, 3 min 17)
3b325c3 docs(demo): swotted-patterns narration script
```

- **SCRIPT.md**: validated draft, verbatim, with one number fixed: step2 said
  "Three hundred and fifty different procedures"; at that point the pool holds
  **286** distinct codes (352 in the whole CSV, before the one-year cut). Now
  "Two hundred and eighty-six". Not printed in outputs.json (checked on the data).
  All other numbers match outputs.json (722/92, 63, 63x345x30, 5 patterns, 7 days).
- **Audio** (Kokoro af_heart, budget 255 s): total **196.7 s = 3 min 17**.
  intro 56.4, step1 22.9, step2 13.5, step3 25.9, step4 12.8, step5 20.2,
  step6 26.5, end 18.5. Anchors welcome 0.0, what 3.15, bridge 15.5, mimic 27.2,
  open 37.0, model 46.0. Step 4 (12.8 s) is shorter than the real 28 s training,
  harmless because the player replays recorded outputs.
- **config.js**: intro notes (tagline, bullet, title, bridge SVG
  trajectories -> tensor -> SWoTTeD -> back in TanaT staggered on the narration,
  MIMIC-IV / open demo / SWoTTeD bullets, "any model that reads a tensor would
  do"); 6 stations Load, Filter, To tensor, Learn, Patterns, Back to TanaT with
  the planned blocks; "Illustration, not a finding" is the description of
  station 5 (shows in the sidebar and the step title) and said + printed by 5b;
  3 takeaways (`{lines}` = 84).
- **Two fixes outside the strict list**, each its own commit, easy to drop:
  - `demo.json` subtitle was 118 chars: at 1280x720 it wrapped on 2 lines and
    ran under the Exit/Prev/Pause buttons. Now "Tensors, PyTorch and SWoTTeD
    patterns" (also the blue line on the landing card).
  - `pipeline.py` block 5c: figure 3 columns x 2 rows, figsize (13, 5.6), tick
    font 8 (was 2 columns x 3 rows, 8x7.5, font 6): at 720p the 60vh cap made
    the labels ~5 px. Code lines unchanged (84), outputs identical otherwise.
- Nothing under `core/` changed.

### Tests
`generate_all.py` OK (both demos), then `pytest tests/` in the venv: **75
tests, all green** (71 passed + the 4 `test_intro_notes` that errored with
"Address already in use" on 8723 held by the other session; rerun alone once the
port was free: 4 passed; test_player_framing/outputs also re-run green).
New file `tests/test_swotted_demo.py` (9 tests, port 8731): stations list the
planned blocks; every listed block exists and no hidden block (1c, 4b, 5a, 6c)
is listed, non-hidden == listed; intro anchors used by config.js exist in the
manifest (exactly the six expected) and every note falls inside the intro
audio; the 8 mp3 exist and are in the manifest; total audio <= 285 s; narration
numbers match outputs.json; Playwright playthrough to the final screen (6
stations, 11 blocks, 11 `In [n]` cells, 3 takeaways, `84 lines of code` computed
from outputs.json, no JS error); landing shows both cards.

### Artifacts produced
- demos/swotted-patterns/{SCRIPT.md, config.js, audio/*.mp3 + manifest.json}
- demos/swotted-patterns/{demo.json (subtitle), pipeline.py (5c layout)}
- tests/test_swotted_demo.py
- Screenshots, 1920x1080 and 1280x720, in
  `tasks/.exchange/TASK-027/`: landing-, start-, intro-a/b/c-, intro-end-,
  station1..6-, final-<size>.png (scripts and logs in `tasks/.exchange/tmp/TASK-027/`).

### Problems seen on the screenshots
- Landing: card icons render as tofu boxes (no emoji font in this headless
  Chromium; same for demo 1): environment, not a bug.
- 1280x720: the intro notepad is taller than the screen (the player scrolls it);
  last bullets are below the fold in a still shot. Same behaviour as demo 1.
- 1280x720 and the 6d figure (and its thumbnail on the final screen): the figure
  is height-capped at 60vh, so the patient ids and axis labels are tiny; the
  coloured dots, the six facets and their titles stay readable. Not fixed (would
  need a pipeline change to 6d or a player change). 5c is now readable.
- Every station's newest output is framed on both sizes (checked on the shots).
- Final screen: node 5 "Patterns" has no API line (no TanaT call there), fine.

### Opinion / concerns
- Station-5 caution lives in the description ("Illustration, not a finding"),
  which wraps on two lines in the sidebar at the small font; readable but dim.
- The player waits for Next after the intro (and between stations): nothing
  plays itself, as in demo 1.
- Pattern content (5b) is generated per run; it is deterministic here (seed,
  1 thread) but depends on swotted/torch versions.
- The role file says "no trailer lines"; I followed the launch prompt and ended
  every commit with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.

### CLARIFICATION NEEDED
- Keep the two extra fix commits (subtitle, 5c layout)? Drop them with
  `git rebase`/cherry-pick if you prefer the strict scope.
- 6d legibility at 720p: accept, or widen/shorten the figure in a follow-up?
