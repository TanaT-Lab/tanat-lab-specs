---
id: TASK-023
title: Final screen - notebook on the left, workflow summary on the right
status: done      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-12
updated: 2026-11-12
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-final
---

# TASK-023: Final screen - notebook on the left, workflow summary on the right

## Goal

The final screen (after step 6, during the outro narration) is readable at a
glance and carries the message: on the left, the whole pipeline as a readable,
scrollable notebook; on the right, a clickable workflow diagram of the 6 steps,
the final figure, three key messages and the call to action.

## Context

Human feedback (2026-11-12): "the final screen is a bit messy; maybe a
notebook effect on the left and an SVG summarising the workflow beside it?".
Today `showFullScript()` (`core/player.js`) adds `.split-view` to
`.main-content` and `.full-script-view` to `body`; the CSS
(`core/styles.css`, `.main-content.split-view ...` ~l.1262-1360) lays the 6
stations out as a 3x2 grid of miniatures: code at ~7 px, figures as
thumbnails, unreadable on a projector. The sidebar swaps the pipeline for
"Explore more" links.

The human chose: notebook left + workflow SVG + key messages + CTA right.
The outro narration (`demos/mimic-clustering/SCRIPT.md`, `## end`): "in about
sixty lines of code, we went from a raw CSV to meaningful patient clusters,
with a workflow that stays readable and reproducible. [...] visit the tanat
documentation." The shown code has 67 non-empty, non-comment lines today.

TASK-021 (merged before this one) put the controls in the header (+ progress
bar, keys).

## Parallel with TASK-022 (do not intersect)

TASK-022 (reading-line framing) is being coded at the same time in another
worktree, on `core/player.js` (goToStation, typewriter, showStationInstantly,
backToScrollView, framingBounds, a new scroll helper), `.spacer` in
`core/styles.css` and `tests/test_player_framing.py`. **Do not touch any of
those.** To keep the two merges trivial:
- Put the final view in **new files**: `core/final-view.js` (build + behaviour:
  notebook, SVG, takeaways, CTA, click-to-scroll) and `core/final-view.css`,
  loaded from `player.html` with one `<script>` and one `<link>` line.
- `core/player.js` gets only a tiny hook: `showFullScript()` calls
  `buildFinalView()` / shows `#final-view` and hides the stations instead of
  adding `.split-view`; `backToScrollView()` hides `#final-view` and shows the
  stations again. Leave the existing `scrollIntoView` line of
  `backToScrollView()` exactly as it is (TASK-022 rewrites it).
- Remove the old `.split-view` / `.full-script-view` grid rules from
  `core/styles.css` (they are far from `.spacer`), nothing else there.
- **Do NOT run the whole test suite**: the tests bind fixed ports and the other
  coder runs the suite at the same time (collision). Run only your new
  `tests/test_player_final.py`, on port **8726**, plus
  `pytest tests -q -k "not player and not intro"` for the non-browser tests.
  The orchestrator runs the whole suite at review.

**Keep it simple and generic.** The final view is built from what the player
already has (stations, blocks from outputs.json) plus a few staging fields in
`config.js`. No new library. A second demo must get a sensible final screen
from its own config.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-final   # branch task/023-final, from task/021-controls @ c819966; runs IN PARALLEL with TASK-022
depends_on: [TASK-021]
inputs:
  - core/player.js        # showFullScript(), backToScrollView(), renderBlock(), generateStations()
  - core/styles.css       # .split-view / .full-script-view rules (to replace), mobile block
  - player.html           # sidebar explore section, mobile explore header
  - demos/mimic-clustering/config.js   # stations, outro
  - demos/mimic-clustering/SCRIPT.md   # ## end (read only, do not edit)
```

## Output contract

```yaml
artifacts:
  - core/player.js, core/styles.css, player.html
  - demos/mimic-clustering/config.js (stations: `api`; outro: `takeaways`)
  - tests/test_player_final.py (new)
contract:
  - Staging fields (config.js): each station gets `api`, the key TanaT call
    shown in the diagram, e.g. 1 'build_intervals()', 2 'barplot()',
    3 'EntityCriterion', 4 'set_t0()', 5 'EditSequenceMetric +
    HierarchicalClusterer', 6 'timeline().facet()'. `outro.takeaways`: three
    short strings, e.g. 'Raw CSV to patient clusters in {lines} lines of
    code', 'Readable, chainable API', 'Reproducible: every output here really
    ran'; `{lines}` is replaced by the count of non-empty, non-comment code
    lines of all shown blocks (computed from outputs.json, never hard-coded).
    Both fields optional: without them the diagram shows names only and the
    messages block is omitted.
  - Final view = a dedicated container (e.g. #final-view) built once by the
    player, shown instead of the stations; the stations DOM is left intact so
    backToScrollView() (Prev) restores the scroll view exactly as before.
    The old 3x2 split-view CSS is removed.
  - Left (~58% width): "notebook". One cell per shown block, in station
    order, grouped under a small step heading ("Step 4 · Align"). Each cell:
    a gutter label `In [n]:` (n = 1..N), highlighted code at a readable size
    (same as during the demo), then its output: text outputs in a muted box,
    capped at 8 lines with a "show all" toggle; figures full cell width. The
    left panel scrolls on its own (overflow-y: auto, height = visible area);
    the page itself does not scroll.
  - Right (~42%, does not scroll at 1280x720 and above): (1) an inline SVG
    workflow of the stations as nodes in reading order with arrows (2 rows of
    3 for 6 stations, generic for N), each node = step number, name, `api` in
    monospace; nodes light up one after the other when the view opens
    (staggered CSS animation, ~150 ms apart; none with
    prefers-reduced-motion); clicking a node scrolls the notebook panel to
    that step's heading and highlights it briefly. (2) The final figure of the
    last station as a thumbnail (click = scroll to it in the notebook).
    (3) The takeaways as a short checklist. (4) CTA: `pip install tanat` in a
    code chip with a copy button, plus Documentation and GitHub links
    (https://tanat-lab.github.io/TanaT/, https://github.com/TanaT-Lab/TanaT).
  - Theme: same dark palette and fonts as the player (CSS variables in
    styles.css); SVG colours from those variables.
  - Sidebar during the final view: keep today's swap (pipeline -> Explore
    more) or drop the duplicated links, your call, say which in the Result.
  - Below 1200 px wide: the right panel goes on top (diagram + CTA, compact),
    the notebook below, the page scrolls normally. Mobile keeps working (no
    horizontal scroll at 390 px).
  - Prev from the final view goes back to step 6 exactly as today; Next is
    disabled on the final view (as today).
  - test_player_final.py: reaching the final view (drive the player fast as
    test_player_framing.py does), at 1920x1080 and 1280x720: #final-view
    visible, notebook has one `In [n]` cell per shown block, the code font
    size is >= 13 px, the right panel is fully inside the viewport, the
    takeaway contains the computed line count (a number, no `{lines}` left),
    clicking the step-5 node scrolls the notebook so the step-5 heading is
    within its visible area; at 1024x576 the layout stacks; Prev returns to
    station 6.
  - tests/test_player_final.py green on its own (port 8726); the whole suite is
    run by the orchestrator at review.
returns: commits on task/023-final + Result filled below, plus screenshots of
  the final view at 1920x1080, 1280x720 and 390x844 under the specs
  tasks/.exchange/tmp/ folder.
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py
$U pytest tests/test_player_final.py -q
```

Port 8726 for the new test file. Do not run the whole suite (see "Parallel with
TASK-022"). Use `kill <pid>`, never `pkill -f` / `pgrep -f` with a pattern that
appears in your own command line.

## Steps (suggested)

1. Baseline: generate, run the suite; screenshot today's final screen.
2. config.js staging fields; build #final-view (notebook + right panel);
   remove the old split-view CSS.
3. Diagram (SVG, animation, click-to-scroll), takeaways, CTA; responsive.
4. Test; screenshots; whole suite; commits (one logical change each), message
   style as in `git log`.

**Do not read files outside the worktree** (opencode ends the session on a
rejected read). Shell `python -c` introspection is fine.

## Attempts

(none yet)

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done on branch task/023-final (2 commits). New `core/final-view.js` / `core/final-view.css` build `#final-view` once; player.js only calls `showFinalView()` / `hideFinalView()` (stations DOM left intact, Prev restores step 6). Old split-view grid CSS and its mobile block removed (one leftover harmless `:not(.split-view)` selector at styles.css ~l.1115 kept, untouched on purpose). Config: `api` per station, `outro.takeaways` with `{lines}` (computed = 67). Sidebar: kept the existing swap to "Explore more" (links duplicate the CTA, but it carries "Back to Demos"). Below 1200px the right panel goes on top, thumbnail hidden, page scrolls; 390px has no horizontal scroll.
Tests: tests/test_player_final.py 3 passed (port 8726); non-browser tests 36 passed. Whole suite not run (per task).

### Artifacts produced

core/final-view.js, core/final-view.css (new), core/player.js, core/styles.css, player.html, demos/mimic-clustering/config.js, tests/test_player_final.py (new). Screenshots: tasks/.exchange/tmp/final-1920x1080.png, final-1280x720.png, final-390x844.png.

### Opinion / concerns

At 1280x720 the right panel fits but is tight (links end ~16px above viewport bottom); the thumbnail flexes to absorb. Diagram text is ~9px at 1280 (SVG scales). Code font in notebook is 0.85rem (13.6px), larger than the demo's 0.7rem (11.2px) to meet the >=13px contract. Notebook code lines are not wrapped (long lines clip, pre scrolls horizontally).

### CLARIFICATION NEEDED

None.
