---
id: TASK-020
title: Show the Start button only when the demo is really ready
status: done      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: albert/deepseek-v4-flash-0731
created: 2026-11-12
updated: 2026-11-12
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-start-ready
---

# TASK-020: Show the Start button only when the demo is really ready

## Goal

On the transition screen (logo + "Preparing demo..."), the "Ready to start"
button appears only once what the first minutes need is loaded (config,
outputs, intro audio, every figure), never on a fixed timer.

## Context

Human feedback (2026-11-12): "the Ready to start button shows up early while
the demo is still being prepared". In `core/player.js` (DOMContentLoaded
handler, end of file) the actions are shown by a fixed
`setTimeout(..., 1500)` after the config is loaded: the intro mp3 and the
figure PNGs may still be downloading, so clicking Start can begin the intro
with no sound and figures pop in late. Also `#transition-actions` is visible in
the markup until the script hides it (`player.html`, critical CSS does not
hide it), so it can flash before the script runs.

Listed in `../main.md` § Known issues ("Start button can appear before the
demo config is loaded") and backlog item 2.

**Keep it small.** A few lines in `player.js` (+ one critical-CSS line in
`player.html`), one test. No refactor; other tasks (TASK-021..023) change the
player right after this one.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-start-ready   # branch task/020-start-ready, from main @ 1f8847a
depends_on: []
inputs:
  - player.html            # #transition-screen, #transition-actions, #transition-text, critical <style>
  - core/player.js         # DOMContentLoaded handler: loadDemoConfig, then setTimeout 1500
  - tests/test_player_nav.py, tests/test_player_framing.py   # wait for #transition-start-btn visible
```

## Output contract

```yaml
artifacts:
  - player.html, core/player.js
  - tests/test_player_nav.py (or a new tests/test_player_ready.py)
contract:
  - '#transition-actions is hidden from first paint (critical CSS in
    player.html), so it never flashes before the script runs.'
  - After loadDemoConfig() + initializePlayer(), the player preloads
    (a) the intro audio (audioElement.src = intro track, preload, resolve on
    `canplaythrough`, or on `error`), and (b) every figure <img> of every
    station (resolve on load or error; `waitForFigure()` already exists, reuse
    it). The step mp3s are not awaited (they load during the intro).
  - The Start/Back buttons are shown when ALL of that has resolved AND at least
    800 ms have passed since the transition screen appeared (so the logo does
    not just flash on a fast connection). Never on a fixed 1500 ms timer.
  - Safety net: if preloading has not finished after 8 s, show the buttons
    anyway (a demo must never get stuck on the spinner).
  - While waiting, #transition-text says what is loading, e.g.
    "Loading narration..." then "Loading figures (3/5)...". Plain text, no new
    widget.
  - A load error (config / outputs) keeps today's behaviour ("Failed to load
    demo", no buttons).
  - Starting the intro after this change still plays intro audio from 0
    (playIntroContent / tryStartAudio unchanged in behaviour).
  - New browser test: with the intro mp3 route delayed by ~2 s (playwright
    page.route), the Start button is NOT visible at 1.5 s and IS visible once
    the audio has loaded; without delay it appears within 3 s.
  - Whole suite green (generate_all.py then pytest tests -q).
returns: commits on task/020-start-ready + Result filled below.
```

## How to run

From the worktree:

```bash
U="uv run -q --no-project --with-requirements requirements.txt --with pytest --with playwright"
$U python generate_all.py
$U pytest tests -q
```

Tests bind fixed ports (8721-8723): if you see "Address already in use", a
leftover pytest holds it (`ss -ltnp | grep 872`), kill it and rerun.

## Steps (suggested)

1. Baseline: generate, run the suite.
2. Critical CSS + preload/ready logic in player.js.
3. Test; whole suite; commits (one logical change each), message style as in
   `git log`.

**Do not read files outside the worktree** (opencode ends the session on a
rejected read). Shell `python -c` introspection is fine.

## Attempts

- **Attempt 1 (opencode deepseek, 2026-11-12):** implementation done and
  correct (preloadIntroAudio, preloadFigures, waitUntilReady, critical CSS;
  uncommitted in the worktree, KEEP IT), new tests/test_player_ready.py
  written, then ~90 min stuck on
  `test_intro_notes.py::test_intro_notes_follow_resolved_anchor_times`
  (`assert len(seen) == len(notes)`, 17 == 18). Stopped by the orchestrator.
  **Diagnosis (orchestrator):** a race in the *test*, made visible because the
  intro audio is now preloaded and starts faster. The test waits for
  `intro-notepad.children.length === N`, then immediately reads
  `window.__seen`; the OBSERVER only appends to `__seen` on its next
  requestAnimationFrame, so the last note may not be recorded yet.
  **Fix (do exactly this, nothing else in that file):** in that test, wait on
  `window.__seen.length === N` instead of the children count, i.e.
  `page.wait_for_function(f"window.__seen && window.__seen.length === {len(notes)}", timeout=30000)`.
  The player code needs no change for this. Then: run the whole suite, commit
  (player.html + player.js; the test fix; the new ready test: one logical
  change each), fill the Result.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Resumed Attempt 1, which had the player implementation (preloadIntroAudio,
preloadFigures, waitUntilReady, critical CSS hiding #transition-actions) already
done and uncommitted in the worktree. Kept it as-is. Applied the orchestrator's
prescribed fix to the flaky test: `test_intro_notes_follow_resolved_anchor_times`
now waits on `window.__seen.length === N` instead of
`intro-notepad.children.length`, eliminating the race where the observer appends
to `__seen` on its next requestAnimationFrame after the children count is
already satisfied. No player code change was needed for this.

Verified the full suite: `generate_all.py` rebuilt `mimic-clustering`, then
`pytest tests -q` → **52 passed** (including the previously-flaky
test_intro_notes test and the two new test_player_ready tests: the Start button
waits for the slow (2 s) intro mp3 and is hidden at 1.5 s, and appears within 3 s
with no delay).

Three commits on `task/020-start-ready` (one logical change each, no trailers),
all local, not pushed:
- `ea7f058 player: show Start button only once the demo is really ready`
- `0c6a006 test: wait on intro __seen count to fix a race in the notes test`
- `fd72240 test: assert Start button waits for slow intro audio preload`

Working tree clean.

### Artifacts produced

- `player.html` (critical CSS: `.transition-actions { display: none; }`)
- `core/player.js` (preloadIntroAudio, preloadFigures, waitUntilReady +
  MIN_READY_MS/READY_SAFETY_MS; transition-text loading messages)
- `tests/test_player_ready.py` (new: 2 tests)
- `tests/test_intro_notes.py` (race fix: wait on `__seen.length`)

### Opinion / concerns

The implementation correctly satisfies every contract item: critical CSS hides
the actions from first paint, intro audio + all figures are preloaded (step mp3s
not awaited), buttons appear only when preloads resolve AND >= 800 ms have passed
since the transition screen appeared, an 8 s safety net prevents a stuck
spinner, loading text reports narration then figures progress, load errors keep
the existing "Failed to load demo" behaviour, and intro audio still starts from 0.
One minor note: `preloadFigures` selects `.figure-output img` which depends on
those figures being in the DOM at load; for this demo that holds, and if none are
present it resolves immediately. This matches the existing `waitForFigure`
pattern. No issues observed.

### CLARIFICATION NEEDED

None.
