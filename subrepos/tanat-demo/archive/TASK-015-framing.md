---
id: TASK-015
title: Frame the current step and its newest output on any screen size
status: done             # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-10
updated: 2026-11-10
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-framing
---

# TASK-015: Frame the current step and its newest output on any screen size

## Goal

While a step plays, the code being typed and then its newest output are always
fully visible below the header, whatever the screen size or browser zoom, and
the page scrolls smoothly (no jerks while typing).

## Context

Feedback from talks: depending on the screen size / zoom, the current step and
its output are badly framed. Causes found in `core/player.js` and
`core/styles.css` (worktree paths below):

1. Every scroll uses `scrollIntoView({ block: 'center' })` (lines ~603, 627,
   681, 689). At the end of a step the whole station is centered
   (`player.js:627`): when the station is taller than the screen, centering
   cuts both its title and the bottom of its figure.
2. `typewriter()` re-launches a smooth scroll every 25 characters
   (`player.js:680`): overlapping smooth scrolls make small jerks.
3. Figures are capped at a fixed `max-height: 400px` (`styles.css:1114`), not
   relative to the screen height.
4. A figure may finish loading after the scroll position was computed, which
   then shifts the layout.

**Keep it simple.** This is a small, targeted fix: a few lines in `player.js`
and `styles.css`, plus one short test. No new module, no refactor of the
player (that is TASK-013, not now), no new config option.

A later task (TASK-016) will put two figures side by side inside one step.
The rules below must keep working then: frame the *element* that just
appeared, never compute positions from the station layout.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-framing   # branch task/015-framing, from main @ 92e9c95
depends_on: []
inputs:
  - core/player.js        # goToStation(), typewriter(): the station-flow scrolls
  - core/styles.css       # .station-content, .code-block, .figure-output, --header-height
  - tests/test_player_nav.py, tests/test_player_outputs.py   # how browser tests serve and drive the player
```

## Output contract

```yaml
artifacts:
  - core/player.js
  - core/styles.css
  - tests/test_player_framing.py   # new, short
contract:
  - Scroll rules in the station flow (goToStation / typewriter only):
      while typing: scroll only when the code block leaves the screen
        (block 'nearest'), not on a fixed character count;
      when an output appears: wait for its image to be decoded (figures),
        then make the output fully visible (block 'nearest');
      at step start: the step header at the top, under the fixed header;
      at step end: if the whole step fits on screen, align it at the top
        under the header; otherwise leave the newest output fully visible.
        Never center an element taller than the visible area.
  - CSS: scroll-margin so the fixed header (and the floating nav controls at
    the bottom) never hide the framed element; figure max-height relative to
    the viewport height (e.g. 60vh) instead of 400px.
  - Unchanged: intro notepad scroll, full-script split view, navigation
    behaviour, pipeline sidebar scroll (player.js:238), outputs content.
  - tests/test_player_framing.py: one Playwright test, parametrized on 2-3
    viewports (e.g. 1920x1080, 1280x720, 1024x576 ~ 1280x720 at 125% zoom).
    For each station, once its display is complete, assert that the newest
    output's bounding box lies fully between the header bottom and the
    viewport bottom. Keep it fast (do not wait for real audio or full typing
    if the player offers a way to complete the display; otherwise wait for
    completion with a reasonable timeout).
  - Whole suite green: python generate_all.py then pytest tests -q.
returns: commits on task/015-framing + Result filled below (incl. which
  viewports pass, and one screenshot path per viewport at a figure step,
  saved under the specs tasks/.exchange/tmp/ folder)
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py        # outputs/ is generated, not versioned
$U pytest tests -q
```

Browser tests need Chromium system libraries. If the browser fails to launch
(`libatk-1.0.so.0: cannot open shared object file`), stop and report it under
CLARIFICATION NEEDED: do not install system packages, do not skip the tests.

## Steps (suggested)

1. Generate outputs, run the suite, note the baseline.
2. Take one screenshot at the end of step 2 and step 4 at 1280x720 (before).
3. Apply the scroll rules and the CSS.
4. Write `tests/test_player_framing.py`; run the whole suite.
5. Same screenshots (after); commit (one logical change per commit, e.g. CSS
   + player in one, test in another), message style as in `git log`.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done. Implemented the small targeted framing fix on `task/015-framing`
(2 commits on top of `main @ 92e9c95`).

Scroll rules in `goToStation()` / `typewriter()` (`core/player.js`):
- Step start now scrolls the step header to the top, under the fixed header
  (`block: 'start'` instead of the old `block: 'center'`).
- While typing, scroll happens only when the code block leaves the visible
  area (`block: 'nearest'` behind an `isElementVisible()` guard) instead of
  every 25 chars with `block: 'center'`, removing the overlapping smooth-scroll
  jerks.
- When an output appears it is made fully visible (`block: 'nearest'`); for
  figure outputs the code first waits for the `<img>` to decode
  (`waitForFigure()`), so the layout cannot shift after the scroll position was
  computed.
- Step end: if the whole station fits on screen it is aligned at the top under
  the header; otherwise the newest output is left fully visible. No element
  taller than the visible area is ever centered (all `block: 'center'` calls in
  the station flow removed).
- Unchanged: intro notepad scroll, full-script split view, navigation behaviour
  (`showStationInstantly` still uses `block: 'center'`), pipeline sidebar
  scroll, outputs content.

CSS (`core/styles.css`):
- `.figure-output img` max-height 400px -> `60vh`.
- `scroll-margin-top: calc(var(--header-height) + 1rem)` and
  `scroll-margin-bottom: 6rem` added to `.station-content`, `.code-block`,
  `.figure-output` and `.terminal-output` so the fixed header (top) and the
  floating nav controls (bottom) never hide a framed element.

Test `tests/test_player_framing.py`: one Playwright test parametrized over
viewports 1920x1080, 1280x720, 1024x576 (~1280x720 at 125% zoom). For every
station it completes the display (the player's internal `sleep` is sped up via
`window.sleep` injection so the full `goToStation` flow, including its scrolls,
runs fast without real audio/typing waits) and asserts the newest output's
bounding box lies fully between the header bottom and the viewport bottom.

Whole suite green: `python generate_all.py` then `pytest tests -q` ->
**48 passed** (45 existing + 3 new framing parametrizations).

Viewports that pass: 1920x1080, 1280x720, 1024x576 (all 6 stations each).
Screenshots at figure steps (step 2 and step 4), one per viewport, under
`subrepos/tanat-demo/tasks/.exchange/tmp/opencode/`:
- after_step2_{1920x1080,1280x720,1024x576}.png
- after_step4_{1920x1080,1280x720,1024x576}.png
- (before) before_step2_1280.png, before_step4_1280.png

### Artifacts produced

- `core/player.js` — scroll framing rules in `goToStation`/`typewriter` + helpers
  `framingBounds`, `visibleHeight`, `isElementVisible`, `waitForFigure`.
- `core/styles.css` — figure `max-height: 60vh`; scroll-margin on the framed
  elements.
- `tests/test_player_framing.py` — new, short, parametrized Playwright test.
- Commits: `8834c21` (player+CSS), `4e96999` (test) on `task/015-framing`.

### Opinion / concerns

- This model cannot display images, so visual confirmation was done
  programmatically (newest-output bounding box vs header bottom / viewport
  bottom per station per viewport) rather than by inspecting the PNGs. The
  screenshots are saved for human review.
- `scroll-margin-top` uses `calc(var(--header-height) + 1rem)` rather than the
  bare `--header-height` var because the rendered header is taller than the var
  (fixed header measures ~84px vs the 72px `--header-height`); `+ 1rem` clears
  it. `scroll-margin-bottom: 6rem` clears the floating nav (~78px tall).
- The framing test relies on the player's global `sleep` being a classic-script
  function so it can be overridden via `window.sleep` to run the full flow
  quickly. This keeps it faithful (all scrolls execute) yet fast; a minor
  coupling to the player's internals, acceptable for a browser test.
- TASK-016 (two figures side by side) should keep working: framing targets the
  element that just appeared (newest output / code block), never station-layout
  positions.

### CLARIFICATION NEEDED
