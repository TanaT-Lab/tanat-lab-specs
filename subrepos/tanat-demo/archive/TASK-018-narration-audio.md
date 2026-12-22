---
id: TASK-018
title: Apply the validated narration, regenerate audio, MIMIC intro notes
status: done             # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: anthropic/claude-sonnet
created: 2026-11-10
updated: 2026-11-10
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-narration
---

# TASK-018: Apply the validated narration, regenerate audio, MIMIC intro notes

## Goal

The demo narrates the validated text of TASK-017 (MIMIC explained to
non-specialists, step 4 before/after), with regenerated audio and intro notes
that show the MIMIC key facts while they are spoken.

## Context

- Validated text (word for word, do not rephrase):
  `subrepos/tanat-demo/tasks/TASK-017-narration-mimic-before-after.md` in the
  specs repo (`/home/omni/TanaT-Lab/tanat-lab-specs`).
- Step 4 now has three blocks (TASK-016, merged): calendar-time timeline,
  `set_t0`, aligned timeline. The new step 4 text has three paragraphs.
- `tools/tts.py`: SCRIPT.md -> one mp3 per section + `audio/manifest.json`
  (durations, anchors); cached by text hash, so only `intro` and `step4` are
  regenerated; fails above 4 min 45 of audio. `{#name}` anchors are never
  spoken (see its docstring). Kokoro model is downloaded on first run.
- Intro notes in `config.js` hang on anchors (`at` + `delay`), resolved from
  the manifest by the player; `tests/test_intro_notes.py` checks them.
- Budget: 5 min hard for the talk; target <= 4 min 30 wall-clock. Before this
  task: 3 min 32 of audio for ~3 min 50 wall-clock. Expected: ~+30 s of audio.
- TASK-019 edits `config.js` in parallel, but only `stations` (step 4); stay
  within `intro` in `config.js`.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-narration   # branch task/018-narration, from main @ fe5556a
depends_on: [TASK-016, TASK-017]
inputs:
  - demos/mimic-clustering/SCRIPT.md
  - demos/mimic-clustering/config.js      # intro.notes only
  - demos/mimic-clustering/audio/
  - tools/tts.py
  - tests/test_intro_notes.py, tests/test_tts.py
```

## Output contract

```yaml
artifacts:
  - demos/mimic-clustering/SCRIPT.md
  - demos/mimic-clustering/audio/intro.mp3, step4.mp3, manifest.json
  - demos/mimic-clustering/config.js (intro.notes only)
contract:
  - SCRIPT.md: intro last paragraph and step4 body replaced by the validated
    text; anchors may be added in the new intro paragraph (e.g. at "Its open
    demo" and "We will turn"), words unchanged: removing every {#name} gives
    exactly the validated text. Nothing else in SCRIPT.md changes.
  - Audio regenerated with `uv run tools/tts.py mimic-clustering` (voice
    af_heart, default budget); only intro and step4 mp3 change.
  - Intro notes for the MIMIC paragraph, short, in the existing note style
    (bullet / detail / title / svg types), timed on the anchors, e.g.:
      title  "Demo: MIMIC-IV Analysis" (existing, keep)
      bullet "MIMIC-IV: real, de-identified hospital records (Boston)"
      detail "Widely used in health research"
      bullet "Open demo: 100 patients, every stay + admission type"
      svg    workflow-viz (existing) on the "We will turn..." anchor
    Each note appears while its sentence is spoken, before the intro ends.
  - Whole suite green (generate_all.py then pytest tests -q).
returns: commits on task/018-narration + Result filled below with: total
  audio duration (old 212.3 s -> new), intro and step4 durations, and the
  anchor times of the new intro paragraph
```

## How to run

From the worktree:

```bash
uv run tools/tts.py mimic-clustering
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py
$U pytest tests -q
```

Commits: one for SCRIPT.md + audio, one for the intro notes; message style as
in `git log`, ending with
`Co-Authored-By: Claude Sonnet <dev-studio@inria.fr>`.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Validated text applied (intro last paragraph with anchors `mimic`, `open`,
`turn`; step4 three paragraphs). Audio regenerated (only intro + step4 mp3).

- Total audio: 212.3 s -> 239.9 s (+27.6 s; budget 285 s).
- intro: 56.55 s -> 73.4 s. step4: 21.8 s -> 32.5 s.
- New intro anchors (s): mimic 48.525, open 59.525, turn 68.95; intro ends 73.425.
- Intro notes (config.js `intro.notes` only): divider mimic+0.5, title
  "Demo: MIMIC-IV Analysis" mimic+1.0, bullet "MIMIC-IV: real, de-identified
  hospital records (Boston)" mimic+2.5, detail "Widely used in health research"
  mimic+8.0, bullet "Open demo: 100 patients, every stay + admission type"
  open+1.0, svg workflow-viz turn+0.5 (appears ~69.5 s, 4 s before the end).
- Commits on task/018-narration: 0467eb0 (SCRIPT + audio), 67295ab (intro
  notes), be6a3a6 (test fixture, see below).
- Suite: generate_all.py OK; `pytest tests -q`: 48 passed (run alone; two
  runs collided with the parallel coder's pytest on the hard-coded port 8723).

### Artifacts produced

- demos/mimic-clustering/SCRIPT.md, audio/intro.mp3, audio/step4.mp3, audio/manifest.json
- demos/mimic-clustering/config.js (intro.notes)
- tests/test_tts.py, tests/fixtures/mimic-script-validated.md (new)

### Opinion / concerns

- `test_mimic_script_words_unchanged_by_anchors` compared SCRIPT.md minus
  anchors to a git ref (e8a4ba9) holding the OLD text, so it failed by design
  once the text changed. I replaced the git ref with a plain-text fixture
  (the validated narration, no anchors), which also no longer skips silently
  when the ref is unreachable after a squash merge. Small out-of-scope edit,
  needed to keep the suite green.
- Tests use fixed ports (8723 in test_intro_notes/test_player_framing): two
  coders running pytest at once collide. Worth using port 0.
- Intro is now 73 s, the longest section; the last two notes land late in a
  dense paragraph. Wall-clock estimate ~4 min 20 s, inside the 4 min 30 target.

### CLARIFICATION NEEDED

None.
