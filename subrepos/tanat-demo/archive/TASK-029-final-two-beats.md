---
id: TASK-029
title: Final screen in two beats synced to the outro narration (recap, then call to action)
status: done              # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: claude-sonnet-5-5
created: 2026-11-13
updated: 2026-11-13
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-final-c
---

# TASK-029: Final screen in two beats, synced to the outro narration

## Goal

Replace today's final screen (TASK-023: notebook left, diagram + thumbnail +
takeaways + CTA right) with **option C**, chosen by the human on 2026-11-13:
one subject at a time, following the outro audio.

- **Beat 1, the recap** (from the start of the outro to the start of its 2nd
  paragraph): the key message in large type, then the steps lighting up one by one.
- **Beat 2, the call to action** (from "Thank you for watching..." and while
  the screen stays up for questions): the steps fold into a thin strip at the
  top. At the centre: `pip install tanat`, the docs address and a QR code,
  then the three takeaways.
- The notebook leaves the default screen. A "Full code" button opens it.

It must read well at 1280x720 and on a projector. It must work for both demos,
and for future ones, **without any demo-specific code**.

## Context

The human's diagnosis of today's screen (captures in
`.exchange/029-mockups/current-*.png`):

- The notebook takes 60% of the screen and opens on `import pandas`.
- Six zones have the same visual weight.
- "67 lines of code" is a 15 px bullet.
- The figure thumbnail is unreadable.
- `pip install` is small, at the bottom.
- The sidebar duplicates the links.
- Nothing happens during the 16-18 s of outro audio.

**Mockups** to follow (static HTML built from the real data, not final code):
`/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/029-mockups/`.
`C1-*` = beat 1, `C2-*` = beat 2, each at 1280x720 and 1920x1080, for both
demos. `mockup-gen.py` holds their CSS (sizes on the 1920x1008 stage) and is
a starting point for proportions. The visual language is the player's: dark
palette, JetBrains Mono, CSS variables of `core/styles.css`. Keep it.

**Timing is already known, generically.** `audio/manifest.json` →
`sections.end.offsets` = start time of each paragraph of `## end` in SCRIPT.md:

| Demo | offsets | duration |
|---|---|---|
| mimic-clustering | [0.0, 10.85] | 16.375 s |
| swotted-patterns | [0.0, 13.0] | 18.525 s |

`player.js` already fetches the manifest for the intro notes (~l.94-120).
Reuse it, or fetch it once more: your call, say which in the Result.

Current code, for orientation:

- `core/player.js`:
  - `showFullScript()` (~l.1233) calls `showFinalView()`, adds
    `body.full-script-view`, swaps the sidebar sections and plays the outro
    audio (`playAudioForStation(N+1)`).
  - `backToScrollView()` (~l.1284) calls `hideFinalView()`.
  - `goToPreviousStep()` handles `isZoomedOut`.
  - Pause = `togglePause()` pauses `audioElement`.
- `core/final-view.js` / `core/final-view.css`: the TASK-023 view.
  `fvNotebookHtml()` + the toggle/flash helpers are **reused** for the "Full
  code" panel. The right panel (diagram SVG, thumbnail, takeaways list) goes.
- `tests/test_player_final.py` (port 8726) and `tests/test_swotted_demo.py`
  (~l.150-165, asserts `.fv-takeaways li` and `#fv-notebook .fv-gutter`)
  depend on the old DOM. Update both.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-final-c   # branch task/029-final-two-beats, from main @ ad73a4a
depends_on: []   # TASK-028 (PR #10) touches styles.css .transition-actions only: no overlap
inputs:
  - core/final-view.js, core/final-view.css, core/player.js (showFullScript, backToScrollView, goToPreviousStep, manifest loading), player.html
  - demos/*/config.js (stations[].name/api, outro.takeaways), demos/*/demo.json, demos/*/audio/manifest.json
  - tests/test_player_final.py, tests/test_swotted_demo.py
  - the mockups folder above (read-only)
```

## Output contract

```yaml
artifacts:
  - core/final-view.js, core/final-view.css (rewritten), small hooks in core/player.js, player.html if needed
  - assets/qr-docs.svg (new) + how to regenerate it (one line in README.md, next to the demo authoring notes)
  - tests/test_player_final.py (rewritten), tests/test_swotted_demo.py (final-view assertions updated)
contract:
  Content, generic (no demo id anywhere in core/):
    - Headline = outro.takeaways[0] with {lines} computed as today
      (fvCountCodeLines). The "N lines of code" part is accented (green)
      when present; plain text otherwise.
    - Steps ribbon = demoConfig.stations in order: number, name, `api`
      (split on " + " into lines; no api line when absent, e.g. swotted
      step 5). Long api names never break mid-word (nowrap, chips size
      to content).
    - Eyebrow "Recap · <demo title>" (title from the loaded demo metadata).
    - CTA: `pip install tanat` (with a Copy button, keep today's
      behaviour), the docs address shown as text
      "tanat-lab.github.io/TanaT" and linked to
      https://tanat-lab.github.io/TanaT/, plus the QR code, captioned
      "Documentation". Keep a GitHub link (https://github.com/TanaT-Lab/TanaT),
      secondary.
    - Without outro.takeaways: the headline falls back to the demo title and
      no takeaway list is shown. Without the `api` field: names only.
  QR code:
    - assets/qr-docs.svg encodes https://tanat-lab.github.io/TanaT/, error
      correction M, generated once (e.g. `uv run --with segno python -c ...`,
      the exact command goes in the README line). **Dark modules on a light
      tile with a 4-module quiet zone**: inverted (light-on-dark) codes fail
      on many phone scanners. The mockups show it inverted; do not copy that.
      Check it decodes (e.g. `--with zxing-cpp` or `pyzbar`; if no decoder
      installs, say so in the Result).
  Layout:
    - Final view = a stage designed at 1920x1008 CSS px, scaled uniformly
      (transform: scale) to fit the area under the player header
      (letterboxed, centred). The header (title, Exit/Prev/Pause/Next/Reveal,
      progress bar) stays as is, unscaled. The sidebar is hidden on the final
      view (full width) and comes back on Prev. The "Explore more" sidebar
      swap goes.
    - At 1280x720 every text in the stage renders at >= 16 px (computed
      font-size x stage scale). Nothing overflows the stage; the page does
      not scroll.
    - Below 900 px wide (phones), no scaling: the same content stacks in
      natural flow (ribbon wraps, CTA below) and the page scrolls; no
      horizontal scroll at 390x844. Both beats still apply.
  Choreography, driven by the outro audio clock (audioElement.currentTime), not by setTimeout:
    - Phase switch at t2 = manifest sections.end.offsets[1]. If it is
      missing: 60% of the audio duration.
    - Beat 1: the headline is shown at once; step i (1..N) lights up at
      t = (i / N) x 0.85 x t2 (unlit = dimmed, lit = accent border, as in C1).
    - Beat 2 at t2: the ribbon folds into the top strip (names only), the CTA
      block appears, ~400 ms transition.
    - Pause freezes the sequence (it follows the audio clock), Resume
      continues it.
    - When the audio ends, the view stays on beat 2 (questions).
    - If the audio cannot play (autoplay blocked, load error, no outro
      audio), fall back to a wall clock started when the view opens, with
      the same t2, so the screen never stays stuck on beat 1.
    - prefers-reduced-motion: no transitions or animations; the beats still
      switch at t2, as a cut.
    - Expose the state for tests and debugging:
      `#final-view[data-beat="1"|"2"]`.
  Full code:
    - A discreet "Full code" button (bottom-right of the stage, as in the
      mockups) opens the TASK-023 notebook as a full-area panel over the
      stage: one `In [n]:` cell per shown block, step headings, text outputs
      capped with "show all", figures. Close with a button or Esc.
    - Clicking a step in the strip/ribbon opens the panel scrolled to that
      step (reuse fvScrollTo).
    - Opening it does not stop the audio.
  Navigation (unchanged behaviour):
    - Prev from the final view returns to step 6 exactly as today.
    - Next stays disabled.
    - Reaching the final view again replays from beat 1.
    - Keyboard shortcuts unchanged.
  Removed: the workflow SVG diagram, the figure thumbnail, the right
    panel and its CSS, the sidebar explore swap. No dead code left in
    final-view.*.
  Tests (port 8726 for test_player_final.py; drive the player fast as today's open_final does):
    - For mimic-clustering at 1920x1080 and 1280x720:
      - #final-view is visible and the sidebar hidden;
      - data-beat=1 right after opening;
      - the headline contains the computed line count (no "{lines}");
      - there are N steps;
      - the min rendered text size in the stage is >= 16 px at 1280x720;
      - the stage is fully inside the viewport, with no page scroll.
    - Then jump the audio past t2 (audioElement.currentTime = t2 + 0.2):
      - data-beat=2;
      - the CTA is visible, inside the viewport, and contains "pip install tanat";
      - the QR img has loaded.
    - Full code:
      - it shows one In [n] cell per shown block;
      - Esc closes it;
      - clicking step 5 opens the panel with the step-5 heading visible.
    - Audio blocked (no autoplay flag, or audio route aborted): beat 2 is
      reached by the wall clock within t2 + 2 s.
    - Paused before t2: still beat 1 after t2 + 1 s of wall time. Resume,
      jump past t2: beat 2.
    - 390x844: no horizontal scroll, CTA reachable.
    - Prev returns to station 6.
    - test_swotted_demo.py: same takeaway / line-count / In [n] checks on the
      new DOM (headline + takeaway list + Full code panel).
  Checks:
    - test_player_final.py and test_swotted_demo.py green.
    - `pytest tests -q -k "not framing"` green. The orchestrator runs the
      6-min framing test at review.
returns: commits on task/029-final-two-beats (one logical change each,
  message style as in `git log`, no push) + Result filled below +
  screenshots in
  /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/029-shots/:
  <demo>-beat<1|2>-<1920x1080|1280x720>.png for both demos (8 files), plus
  mimic-clustering-fullcode-1280x720.png and mimic-clustering-beat2-390x844.png.
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py mimic-clustering
$U pytest tests/test_player_final.py -q
```

**swotted-patterns outputs** need torch (requirements-swotted.txt, ~1.8 GB).
Fast path: copy the deployed ones, which CI generated from the same main:

```bash
mkdir -p demos/swotted-patterns/outputs && cd demos/swotted-patterns/outputs
curl -sO https://tanat-lab.github.io/tanat-demo/demos/swotted-patterns/outputs/outputs.json
for f in $(python3 -c "import json;print(' '.join(b['figure'] for b in json.load(open('outputs.json'))['blocks'] if b.get('figure')))"); do curl -sO https://tanat-lab.github.io/tanat-demo/demos/swotted-patterns/outputs/$f; done
```

(`demos/*/outputs/` is git-ignored: nothing to commit there.)

Tests bind fixed ports. If you see "Address already in use", find the holder
with `ss -ltnp | grep 87` and `kill <pid>`. Never use `pkill -f`.

## Steps (suggested)

1. Generate outputs (mimic) and copy the swotted ones. Look at the mockups
   and the current screen.
2. QR asset + README line (commit).
3. Final view rewrite: stage, beats, choreography, Full code panel; player.js
   hooks; old right panel and sidebar swap removed (commit).
4. Tests rewritten / updated (commit). Screenshots; look at each one
   yourself, especially at 1280x720 (text size, overlaps, empty space).
5. Fill the Result, flip status.

## Attempts

(none yet)

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done on `task/029-final-two-beats` (worktree `/home/omni/TanaT-Lab/.worktrees/tanat-demo-final-c`), 4 commits, not pushed:

1. `feat(demo): QR code of the documentation for the final screen`: `assets/qr-docs.svg` + the segno one-liner in README.
2. `feat(player): final screen in two beats synced to the outro narration`: `core/final-view.js/.css` rewritten, hooks in `player.js`, sidebar explore swap removed (`player.html`, `styles.css`).
3. `test(player): final screen beats, Full code panel, fallbacks and phone layout`: `test_player_final.py` rewritten, `test_swotted_demo.py` updated.
4. `docs(readme)`: architecture tree lists final-view and the QR asset.

Behaviour, all generic (no demo id in `core/`):
- Stage 1920x1008 scaled with `transform: scale(var(--fv-scale))`, `--fv-scale` set by a ResizeObserver; sidebar hidden through `body.full-script-view { --sidebar-width: 0 }`, so header, nav and progress bar span the full width.
- Beat 1 / beat 2 on `#final-view[data-beat]`. Clock = `audioElement.currentTime` once the outro track is really playing (`currentTime > 0`, no error, src is the outro); otherwise a pause-aware wall clock started when the view opens. State is monotonic (a step lit or beat 2 reached never goes back) until the view is re-shown. Polled every 100 ms (`setInterval`, reads the clock; nothing is scheduled by `setTimeout`).
- t2 = `sections.end.offsets[1]`; else 60% of the manifest duration; else 60% of `audioElement.duration`; else 12 s.
- Manifest: fetched once more (`fvLoadOutroTiming()` in `final-view.js`, called from `loadDemoConfig`), not shared with `resolveIntroNoteTimes` (that one only fetches when intro notes use anchors; browser caches the file).
- Step i lights at `i/N x 0.85 x t2`.
- Full code panel: `position: fixed` under the header, not scaled (the notebook keeps its natural 13.6 px code size), Close button + Esc, step chip opens it scrolled to the step (instant scroll + flash), audio untouched.
- Phones (< 900 px): no scaling, natural flow, ribbon wraps, beat 2 swaps recap for CTA, page scrolls, no horizontal scroll at 390x844.
- QR decodes: screenshot of the `.fv-qr-tile` at 1280x720 (207 px) decoded with zxing-cpp -> `https://tanat-lab.github.io/TanaT/`.

Tests: `pytest tests/test_player_final.py tests/test_swotted_demo.py` 17 passed. Full `pytest tests -q -k "not framing"`: 74 passed, 1 skipped, 8 deselected (4m45s). The framing test was not run.

### Decisions where the spec let me choose

- Text floor: every stage text is >= 26 stage px, hence >= 16.7 px at 1280x720 (scale 0.643). To fit the 6 chips on one row at that floor I tightened side padding to 48 px, chip padding to 16 px and gap to 28 px (the mockup's 19-20 px api text would render at 12.5 px). Arrows are CSS-drawn chevrons (no text).
- Strip chips in beat 2 show number above name (same layout as beat 1) instead of a smaller variant; the api part collapses (max-width/height to 0) so chips size to the names.
- Beat 2 takeaways list shows all takeaways (including the one used as headline), as in the C2 mockup; the "Thank you · start your own analysis" line is taken from the mockup.
- "Full code" button is shown in both beats (mockup C1 has none); a step chip opens the panel in beat 1 as well.
- QR: SVG with `omitsize` (viewBox only) so it scales, dark `#000` on `#fff`, border 4 modules, EC M. Rendered on a rounded white tile.
- Mobile: besides the sidebar, I also removed the mobile "explore" header (Docs/GitHub links, the phone twin of the sidebar swap) and its CSS; on phones the narration bar moves to the very top on the final view since both mobile headers are hidden there.
- Tests: the audio is served with HTTP Range support (small handler in `test_player_final.py`): `http.server.SimpleHTTPRequestHandler` has no Range, and Chromium then silently ignores `audioElement.currentTime = ...` (the seek jumps back). Pause/audio-blocked tests force `offsets[1] = 2.0` through a manifest route so they run in ~7 s instead of 12+; the wall-clock fallback test aborts `end.mp3`. `open_final` now presses Next on each station without waiting for typing to finish (4 s instead of ~30 s per run).
- `test_swotted_demo.py` uses a manifest route (`offsets[1] = 2.0`) rather than seeking, since its server has no Range support.

### Artifacts produced

- Worktree commits (above).
- Screenshots in `/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/029-shots/`: `{mimic-clustering,swotted-patterns}-beat{1,2}-{1920x1080,1280x720}.png` (8), `mimic-clustering-fullcode-1280x720.png`, `mimic-clustering-beat2-390x844.png`, plus `mimic-clustering-beat1-390x844.png`.

### Opinion / concerns

- Beat 1 is sparse by design (about 200 px of blank band above the recap at 1280x720, content vertically centered); it reads like the C1 mockup, but the 16 px text floor means less is shown than at 1920x1080 relative to the screen.
- The ribbon only just fits on one row at the 26 px floor for mimic (step 5 `HierarchicalClusterer`); a demo with longer api names will wrap to two rows (flex-wrap, arrows then look odd on the second row). A longer-term fix is shortening `api` in config.
- Unlit chips at opacity .35 are low contrast for the green api text on a projector; they are transitional (all lit by 85% of t2), but raise it if the presenter pauses early.
- `fvOutroAudioPlaying()` needs `currentTime > 0`: a stalled network after playback started freezes the audio clock; the wall clock would not take over. Acceptable here (same as the progress bar), noted.

### CLARIFICATION NEEDED

None.

### Orchestrator review (2026-11-13)

Rebased on main @ 63acd01 (PR #10), Co-Authored-By added. Whole suite incl.
framing + swotted: 83 passed, 1 skipped. One defect found in the screenshots:
chips are `<button>`s, which centre content vertically, so names were offset
on chips with 0 or 2 api lines (swotted 5/6, mimic 5). Fixed (flex column,
top-aligned), commit 4903545; final + swotted tests 17 passed; beat-1
screenshots retaken (5 of 6 steps lit). PR #11.
