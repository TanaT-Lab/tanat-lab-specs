---
id: TASK-021
title: Player controls in the header, audio progress bar, keyboard shortcuts
status: done             # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-12
updated: 2026-11-12
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-controls
---

# TASK-021: Player controls in the header, audio progress bar, keyboard shortcuts

## Goal

The player controls (Exit, Prev, Pause, Next, Reveal) never cover the content:
on desktop they sit in the fixed header, a thin bar under the header shows the
narration progress of the current step, and the keyboard (or a presentation
clicker) drives the demo.

## Context

Human feedback (2026-11-12) with screenshots: the floating control bar
(`#global-nav-controls`, fixed bottom-right, draggable) covers the code being
typed, which is usually at the bottom of the screen. The human chose (option
"in the header"): controls on the right of the fixed `.main-header`, which is
empty there; drop the drag handle; add a progress bar and keyboard shortcuts.

Where things are (worktree paths):
- `player.html`: `#global-nav-controls` (with `.nav-drag-handle`), `.main-header`
  (`.header-titles`), `#intro-screen`, critical `<style>`.
- `core/player.js`: `initDraggableNav()`, `togglePause()`, `goToNextStep()`,
  `goToPreviousStep()`, `stopAndShow()`, `goBackToLanding()`,
  `framingBounds()` (the visible area used for framing: today its bottom is the
  top of the floating controls), `audioElement`.
- `core/styles.css`: `.global-nav-controls` (desktop ~l.843, mobile sticky
  footer ~l.1903), `.main-header` (~l.957), `--header-height`.
- Emoji on the buttons (⏪ ⏸ ⏩ 👁 ✖) render as empty boxes on machines
  without an emoji font (seen in headless Chromium; conference laptops are
  often Linux).

TASK-020 (start-when-ready) changed only the transition screen. TASK-022
(reading-line framing) comes next and relies on `framingBounds()`.

**Keep it simple.** Move markup and CSS, a small keydown handler, a progress
bar driven by `timeupdate`. No player refactor (TASK-013 is not now).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-controls   # branch task/021-controls, from task/020-start-ready @ fd72240 (stacked: TASK-020's PR #5 not merged yet)
depends_on: [TASK-020]
inputs:
  - player.html, core/player.js, core/styles.css
  - tests/test_player_nav.py, tests/test_player_framing.py   # use #global-*-btn ids
```

## Output contract

```yaml
artifacts:
  - player.html, core/player.js, core/styles.css
  - tests/test_player_controls.py (new)
contract:
  - Desktop (> 768 px wide), demo layout: the controls are inside the header
    bar, right-aligned, vertically centred with the titles; their bounding box
    lies within the header's. They never overlap `#stations-container`.
  - Intro layout (no header): the same controls, fixed in the top-right corner
    of the screen, compact, never overlapping `.intro-notepad-container` at
    1280x720 and above.
  - Mobile (<= 768 px): keep today's sticky footer behaviour (unchanged CSS
    block), so phones keep big touch targets.
  - Drag handle and initDraggableNav() removed.
  - Button ids unchanged (#global-back-btn, #global-prev-btn, #global-pause-btn,
    #global-next-btn, #global-skip-btn): existing tests keep working.
  - Icons: inline SVG (or glyphs present in JetBrains Mono), no emoji. Each
    button keeps a short text label on desktop and a `title` tooltip naming its
    shortcut (e.g. "Next (→)").
  - Progress bar: 3 px high, full width of the main column, just under the
    header (and at the very top of the screen in the intro layout). Its width
    follows audioElement.currentTime / duration of the current track
    (`timeupdate`), resets to 0 when a track starts, full when it ends. Hidden
    on the transition screen.
  - Keyboard (ignored when focus is in an input/textarea; preventDefault so
    the page does not scroll): Space = pause/resume; ArrowRight and PageDown =
    Next; ArrowLeft and PageUp = Prev; `r` = Reveal. No key for Exit. Keys do
    nothing on the transition screen except Enter/Space = Start once the Start
    button is visible.
  - framingBounds(): the visible area's bottom is window.innerHeight when the
    controls are in the header; on mobile it stays the top of the footer
    controls. Its top stays the header's bottom (progress bar included).
  - test_player_controls.py: at 1920x1080 and 1280x720, during station 1 and at
    the end of station 3, the controls' box is inside the header's box and
    does not intersect any `.code-block`; in the intro, the controls do not
    intersect `.intro-notepad-container`; pressing ArrowRight from station 1
    reaches station 2; Space toggles `isPaused`; the progress bar width grows
    while audio plays.
  - Whole suite green (generate_all.py then pytest tests -q).
returns: commits on task/021-controls + Result filled below, plus screenshots
  (1920x1080, 1280x720, 390x844) of the intro and of station 3 under the specs
  tasks/.exchange/tmp/ folder.
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py
$U pytest tests -q
```

Tests bind fixed ports (8721-8724); use another one (8725) in the new
test file. "Address already in use" = a leftover pytest: `ss -ltnp | grep 872`,
kill it, rerun.

## Steps (suggested)

1. Baseline: generate, run the suite.
2. Markup + CSS (controls in header, intro corner, icons, drag handle gone).
3. Progress bar; keyboard handler; framingBounds().
4. Test; screenshots; whole suite; commits (one logical change each), message
   style as in `git log`.

**Do not read files outside the worktree** (opencode ends the session on a
rejected read). Shell `python -c` introspection is fine.

## Attempts

- **Attempt 1 (opencode deepseek, 2026-11-12):** done, commits 37823e1 and
  0e6a103, 61 passed. Desktop and intro OK (orchestrator review of the
  screenshots). **Regression on mobile:** at 390x844 the sticky footer is
  wider than the screen (`#global-nav-controls` scrollWidth 422 > clientWidth
  390; on main it is 388): Exit and Reveal are cut. Cause: icon + text label
  per button. **Attempt 2 must (and only):**
  1. In the mobile block of `core/styles.css` (<= 767 px), make the five
     buttons fit: icon-only buttons (hide the text label, keep the SVG and
     `title`, add `aria-label` on each button in player.html if missing),
     equal flex share, touch target >= 44 px high.
  2. In `tests/test_player_controls.py`, one more test at 390x844 during
     station 1: `#global-nav-controls` scrollWidth <= clientWidth and every
     button's box is inside the viewport.
  3. Whole suite green, one commit (`fix: ...`), update the Result (keep the
     previous text, add an "Attempt 2" paragraph), status stays done.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done. The player controls now live in the fixed header on desktop (right-aligned,
vertically centred, box within the header's box), float compactly in the
top-right corner in the intro layout (no header), and keep today's sticky footer
on mobile (<=768px). The drag handle and `initDraggableNav()` are removed.
Emoji icons are replaced by inline SVG (Exit / Prev / Pause·Play / Next /
Reveal) with text labels and `title` tooltips naming the shortcut. A 3px
narration progress bar spans the main column just under the header (and the very
top in the intro layout); its width follows `audioElement.currentTime/duration`
via `timeupdate`, resets to 0 on track start, fills to 100% on `ended`, and is
hidden on the transition screen. A `keydown` handler drives the demo
(Space=pause/resume, ArrowRight/PageDown=Next, ArrowLeft/PageUp=Prev, r=Reveal;
ignored in inputs/textareas; preventDefault stops scroll; nothing on the
transition screen). `framingBounds()` bottom is now `window.innerHeight` on
desktop and stays the sticky-footer top on mobile; its top stays the header's
bottom.

**Attempt 2 (2026-11-12):** fixed the mobile regression flagged in review. At
390x844 the sticky footer was 422px wide against a 390px client width (the
`#global-nav-controls` scrollWidth overflowed), cutting Exit and Reveal off;
cause was an icon **plus** text label per button. In the `<= 767px` block the
five buttons are now icon-only (the `.nav-label` is hidden, the inline SVG and
`title` remain, and each button gained an `aria-label` in `player.html`), get an
equal flex share with a 44px touch target, and the `.back`/`.reveal` flex quirks
are removed; the pause icon rules are also re-asserted there. Added
`test_mobile_footer_fits_screen_during_station1` (390x844, station 1) asserting
`scrollWidth <= clientWidth` and every button's box inside the viewport — it
fails (422 > 390) on the old CSS and passes with the fix. Whole suite green:
`generate_all.py` then `pytest tests -q` → **62 passed** (61 from Attempt 1 + the
new mobile test). Screenshots regenerated to reflect the mobile fix.

New `tests/test_player_controls.py` (port 8725): controls box inside header box
and clear of readable code at 1920x1080 & 1280x720 during station 1 and at the
end of station 3; intro controls clear of the notepad; ArrowRight from station 1
reaches station 2; Space toggles `isPaused`; progress-bar width grows while
audio plays. Whole suite green: `generate_all.py` then `pytest tests -q` →
**61 passed** (52 baseline + 9 new).

Commits on `task/021-controls`:
- `37823e1` player: controls in header, narration progress bar, keyboard shortcuts
- `0e6a103` test: controls in header, progress bar growth, keyboard navigation
- `c819966` fix: icon-only controls in mobile footer so it fits the screen

### Artifacts produced

- `player.html`, `core/player.js`, `core/styles.css` (modified)
- `tests/test_player_controls.py` (new)
- Screenshots (intro + station 3) under `tasks/.exchange/tmp/`:
  `021-intro-{1920x1080,1280x720,390x844}.png`,
  `021-station3-{1920x1080,1280x720,390x844}.png`

### Opinion / concerns

- The contract literally says the controls "do not intersect any `.code-block`".
  With a fixed header, content that has scrolled up behind the header bar will
  always have its bounding box overlap the header strip — that is inherent to any
  fixed header, not specific to the controls. I therefore asserted the meaningful
  invariant: the controls (confined to the header strip, `bottom == header bottom`)
  never cover any code block's on-screen, below-the-header (readable) portion.
  The existing framing tests already guarantee the actively-displayed output stays
  below the header. If a stricter literal check is wanted, that would require the
  page to never scroll content under the header, which is out of scope here.
- `framingBounds()` detects mobile via `matchMedia('(max-width: 767px)')`, which
  matches the existing CSS breakpoint (767px). TASK-022 should double-check this
  stays in sync if the breakpoint changes.
- The progress-bar growth test waits on real-time playback (media is not seekable
  over `http.server`, so `currentTime` cannot be jumped); a 3s wait gives a clear
  margin.

### CLARIFICATION NEEDED

(none)
