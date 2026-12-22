---
id: TASK-019
title: Step 4 before/after figures side by side
status: done      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-10
updated: 2026-11-10
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-columns
---

# TASK-019: Step 4 before/after figures side by side

## Goal

At step 4 the calendar-time timeline (before) and the aligned timeline (after)
end up side by side at the same height, so the audience compares them at a
glance, while the code still types block after block as in every step.

## Context

TASK-016 (merged) made step 4 three stacked blocks: `4a` calendar-time
timeline (figure), `4b` `set_t0` (text output), `4c` aligned timeline
(figure). TASK-015 (merged) frames the newest output after each block
(`goToStation`, `isElementVisible`, `waitForFigure` in `core/player.js`) and
`tests/test_player_framing.py` checks it on 3 viewports.

**Keep it simple and fluid.** The human insists: do not break the "code typing"
experience. Typing order stays `station.blocks`; only the placement changes.
No refactor of the player, no generic layout engine: one optional staging
field and a few CSS lines.

Another task (TASK-018) edits `config.js` in parallel, but only the `intro`
section; do not touch `intro` here.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-columns   # branch task/019-columns, from main @ fe5556a
depends_on: [TASK-015, TASK-016]
inputs:
  - core/player.js                     # generateStations(): renders station.blocks
  - core/styles.css
  - demos/mimic-clustering/config.js   # station 4: blocks ['4a', '4b', '4c']
  - demos/mimic-clustering/pipeline.py # blocks 4a and 4c (timelines)
  - tests/test_player_framing.py       # how to drive the player fast + screenshots
```

## Output contract

```yaml
artifacts:
  - core/player.js, core/styles.css
  - demos/mimic-clustering/config.js   (station 4 only)
  - demos/mimic-clustering/pipeline.py (blocks 4a and 4c only, if figsize needed)
  - tests/test_player_framing.py       (one extra assertion or test)
contract:
  - Optional station field `columns`, e.g. for station 4:
      columns: [['4a'], ['4b', '4c']]
    generateStations() renders those blocks in a 2-column grid, each column
    stacking its blocks (code + output) as today. Stations without `columns`
    render exactly as before. Typing order is unchanged (station.blocks).
  - The two figures sit at the same height: align the columns' bottoms
    (e.g. each column a flex column with justify-content: flex-end, or
    equivalent). Their tops may differ by a few pixels at most.
  - Narrow screens: the columns stack (one column) below a breakpoint chosen
    so that code lines in a column never need horizontal scrolling at the
    breakpoint width (check the longest step 4 line). Say which breakpoint.
  - Figures readable at half width: if needed, give 4a and 4c the same
    `.figsize(width, height)` (public TanaT builder method, one chained line)
    so both fully fit in the visible area at 1280x720. Same figsize on both.
  - Framing (TASK-015 rules) still holds: test_player_framing.py green on its
    3 viewports. Add one check: at 1280x720, after station 4, the 4a and 4c
    figures are side by side (4c left edge >= 4a right edge, tops within a
    few px) and both fully visible; at the narrowest viewport they stack.
  - Whole suite green (generate_all.py then pytest tests -q).
returns: commits on task/019-columns + Result filled below, incl. the
  breakpoint, the figsize used (if any), and screenshots of step 4 at the end
  of its display at 1920x1080, 1280x720 and the narrowest viewport (under
  the specs tasks/.exchange/tmp/ folder)
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py
$U pytest tests -q
```

## Steps (suggested)

1. Baseline: generate, run the suite.
2. `columns` in generateStations() + CSS; config.js station 4.
3. Screenshots; adjust figsize / breakpoint if the figures are unreadable or
   do not fit.
4. Test check; whole suite; commits (one logical change each), message style
   as in `git log`.

## Attempts

- **Attempt 1 (opencode, 2026-11-10):** ended at baseline: the coder tried to
  Read TanaT's installed sources under `~/.cache/uv/...`, outside the
  worktree; opencode auto-rejects that and the session ends. **Do not read
  files outside the worktree** (shell `python -c` introspection is fine).
  What it was looking for: `.figsize(width, height)` is a chainable builder
  method, sizes in inches, applied before `.draw(...)`; the timeline default
  is `figsize=(10, 5)`. Example:
  `SequenceVisualizer.timeline(allow_large=True).figsize(6, 6).colors(...)...`

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done. Step 4 now shows the calendar-time timeline (4a) and the T0-aligned
timeline (4c) side by side at the same height (bottom-aligned; measured tops
equal at 356.06px), with 4b's text above 4c. Code still types block by block
in `station.blocks` order (4a, 4b, 4c). Verified end-of-display at three
viewports via a Playwright measure script: side by side at 1280x720 and
1920x1080, stacked at the narrowest 1024x576 (where the newest output 4c is
framed). Whole suite green: 50 passed (baseline 48 + 2 new tests), framing
file 5 passed.

- **Breakpoint:** 1200px (`@media (max-width: 1200px)`, columns stack below
  it). Chosen so code lines never need horizontal scrolling at any width:
  the longest step-4 line (76-char comment in block 4b) would need a
  half-width column ≥558px and thus a viewport ≥1404px for side-by-side,
  which is impossible while keeping 1280 stacked-free — so code wraps
  inside a half-width column (`white-space: pre-wrap; word-break:
  break-word;`) instead. At 1280 the code + figure fit comfortably; below
  1200 the layout stacks.
- **Figsize:** none. No `pipeline.py` change was needed — figures 4a and 4c
  already share the default timeline `figsize` (both rendered 1517x767), so
  both are identical in size and fully readable at half width at 1280x720.

### Artifacts produced

Commits on `task/019-columns` (from `fe5556a`):
- `e50ee6c` `core/player.js` + `core/styles.css` — `generateStations()`
  renders an optional `columns` field as a `.columns-grid` of `.column` divs
  (flex, bottom-aligned); `.columns-grid`/`.column`/code-wrap CSS and the
  1200px stacking breakpoint.
- `76e2fa6` `demos/mimic-clustering/config.js` — station 4 gets
  `columns: [['4a'], ['4b', '4c']]`; `intro` untouched (TASK-018's area);
  typing order unchanged.
- `e76537c` `tests/test_player_framing.py` — `goto_station` helper,
  `_fig_box`, `test_station4_figures_side_by_side_then_stack` (1280x720 side
  by side + bottom-aligned tops + fully visible; 1024x576 stacked).

Screenshots (end of step 4 display) in
`tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/tmp/`:
`step4-1920x1080.png`, `step4-1280x720.png`, `step4-1024x576.png`.

`demos/mimic-clustering/outputs/` and `demos/index.json` are gitignored, so
regenerated outputs produce no diff.

### Opinion / concerns

- The side-by-side layout is achieved with a tiny, non-generic `columns`
  field and a few CSS lines, per the "keep it simple" constraint — no player
  refactor.
- Test-infra hazard worth flagging to the team: the test suite binds a fixed
  port 8723 that collides across modules; a lingering `pytest` process
  holding it caused 8 spurious errors on the first full run. Kill the
  leftover process (`ss -ltnp | grep 8723`) before running the suite.
- The breakpoint (1200px) is driven by the test contract (1280 side-by-side,
  1024 stacked) rather than by content, and code-wrapping is what makes the
  content fit. Reasonable and pragmatic; noted for anyone tuning widths later.

### CLARIFICATION NEEDED

(none)
