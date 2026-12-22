---
id: TASK-028
title: Start button flashes before the demo is ready (stylesheet overrides the critical CSS)
status: needs_review      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: claude-sonnet-5-5
created: 2026-11-13
updated: 2026-11-13
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-start-flash
---

# TASK-028: Start button flashes before the demo is ready

## Goal

On the transition screen, the Back / "Ready to start" buttons are never
visible before the demo is ready. They appear once, when TASK-020's readiness
logic says so, and never earlier.

## Context

Human feedback (2026-11-13): "the Ready to start button comes too early,
disappears, then reappears". TASK-020 (PR #5) was supposed to fix it.

**Root cause (observed by the orchestrator in Chromium, live site, frame by
frame).** `player.html` hides `.transition-actions` in its critical inline
`<style>`, but `core/styles.css` (loaded **after** it, same specificity)
declares `.transition-actions { display: flex; ... animation: fadeIn 0.5s }`
(~l.381), which wins. So as soon as styles.css is applied the buttons are
shown and fade in. The script only hides them (inline `style.display='none'`)
at the end of `await loadDemoConfig()` + `initializePlayer()` +
`showLayout('transition')` in the DOMContentLoaded handler; then
`waitUntilReady()` shows them again. Measured:

| Network | Visible (wrongly) | Hidden | Shown (correctly) |
|---|---|---|---|
| fast | 199 -> 329 ms | 329 ms | 1129 ms |
| throttled 1.6 Mbit/s, 150 ms RTT | 454 -> 1363 ms (fully opaque at 981 ms) | 1363 ms | 4319 ms |

During the wrong window the click listener is not even attached yet (it is
added after the config loads), so a click does nothing.

TASK-020's test missed it: it only samples visibility at 1.5 s, after the
script has already hidden the buttons; nothing checks the first frames.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-start-flash   # branch task/028-start-flash, from main @ ad73a4a
depends_on: []
inputs:
  - core/styles.css        # .transition-actions (~l.381)
  - player.html            # critical <style>: .transition-actions { display: none; }
  - core/player.js         # DOMContentLoaded handler, end of file: hide, waitUntilReady, show
  - tests/test_player_ready.py   # TASK-020 tests, port 8724
```

## Output contract

```yaml
artifacts:
  - core/styles.css (and/or player.html, core/player.js: smallest change)
  - tests/test_player_ready.py (new test added to it)
contract:
  - The buttons' hidden state comes from CSS that nothing loaded later
    overrides. Preferred: `.transition-actions` is `display: none` in
    styles.css and becomes visible only through a state the script sets once
    ready (e.g. an `is-ready` class or the existing inline `display:flex`);
    keep the fadeIn animation on reveal. Remove the now-redundant early
    `transitionActions.style.display = 'none'` in player.js only if it is
    really redundant. No other behaviour or UX change: same timings
    (MIN_READY_MS, READY_SAFETY_MS), same loading texts, same look.
  - New browser test in tests/test_player_ready.py (port 8724, existing
    server fixture): an init script (page.add_init_script) samples
    #transition-actions every animation frame from the first frame
    (computed display != 'none' and opacity > 0 and a non-zero box =
    visible) and records the timestamps; config.js of the demo is held
    ~1 s by page.route so the pre-config window is wide and deterministic.
    Assert the buttons are never visible before `window.__readyAt` (or
    before the "=== Player Ready ===" console message, whichever is simpler
    and robust) and are visible after it, and that visibility never goes
    true -> false -> true.
  - The new test FAILS on main @ ad73a4a (run it before the fix and paste
    the failure in the Result) and passes after.
  - Existing tests green: tests/test_player_ready.py, test_player_nav.py,
    test_player_controls.py, plus `pytest tests -q -k "not player and not
    intro"`. Do not run test_player_framing.py (6 min, load-sensitive);
    the orchestrator runs the whole suite at review.
  - Screenshots of the transition screen once ready, 1920x1080 and
    1280x720, saved to
    /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/tmp/028-ready-1920x1080.png
    and 028-ready-1280x720.png (look must be unchanged).
returns: commits on task/028-start-flash (fix, then test, one logical change
  each, message style as in `git log`) + Result filled below. Do not push.
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py mimic-clustering
$U pytest tests/test_player_ready.py -q
```

`generate_all.py` for swotted-patterns needs torch (requirements-swotted.txt):
generating mimic-clustering only is enough for these tests. Tests bind fixed
ports: if "Address already in use", find the holder with `ss -ltnp | grep 87`
and `kill <pid>` (never `pkill -f`).

## Steps (suggested)

1. Generate outputs; write the new test; run it on the untouched code and
   confirm it fails (keep the output for the Result).
2. Fix; new test and existing ready tests pass; commit fix, then test.
3. Run the listed tests, screenshots, fill the Result, flip status.

## Attempts

1 attempt (coder, 2026-11-13): done.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Fixed on `task/028-start-flash` (not pushed):
- `946a63a fix(player): hide transition buttons in styles.css so they never flash before ready`
- `37f0407 test(player): buttons never visible before the demo is ready`

Fix: `core/styles.css` `.transition-actions` is now `display: none` (the
rule that used to be `display: flex` and overrode the critical CSS); the
existing inline `style.display = 'flex'` in player.js reveals it once ready,
so the `fadeIn` animation plays on reveal (it starts when the element becomes
rendered). Removed the early `transitionActions.style.display = 'none'` in
player.js (redundant now: nothing shows the buttons before the ready step).
The critical `.transition-actions { display: none; }` in player.html is left
as is (harmless). No timing/text/look change.

New test `test_buttons_never_visible_before_ready` (port 8724): init script
samples `#transition-actions` every rAF from the first frame (display != none,
opacity > 0, non-zero box), a console.log wrapper records `window.__readyAt`
at "=== Player Ready ===", config.js held 1 s via page.route. Asserts no
visible frame before ready, visible after, and exactly one visibility change.

Before the fix (main @ ad73a4a code, new test only):
```
AssertionError: buttons visible before ready: first at 273 ms, 63 frames, ready at 2126 ms
1 failed, 2 deselected
```
After the fix: `tests/test_player_ready.py` 3 passed.
Also green: test_player_ready + test_player_nav + test_player_controls =
16 passed (140 s); `pytest tests -q -k "not player and not intro"` =
40 passed, 4 skipped. test_player_framing.py not run (as instructed).

### Artifacts produced

- core/styles.css, core/player.js (fix), tests/test_player_ready.py (test)
- .exchange/tmp/028-ready-1920x1080.png, .exchange/tmp/028-ready-1280x720.png
  (transition screen once ready; look unchanged: title, logo, Back + Ready to
  start buttons centred)

### Opinion / concerns

None blocking. The sampler keys off the "=== Player Ready ===" console message
(wrapped in the init script); if that log line is ever renamed the test will
time out rather than silently pass.

### CLARIFICATION NEEDED

None.
