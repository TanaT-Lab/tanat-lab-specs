---
id: TASK-025
title: swotted-patterns - final pipeline, card, deps and CI
status: done     # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: claude-sonnet (atomic-coder subagent)
created: 2026-11-12
updated: 2026-11-13
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-pipeline
---

# TASK-025: swotted-patterns - final pipeline, card, deps and CI

## Goal

Turn the spike draft into the final, CI-ready code of the second demo
`demos/swotted-patterns/`: a pipeline that tells the "TanaT bridges tools"
round trip in 6 short steps, the decided card, the extra dependencies
installed in CI, and the README updated. No narration, staging or audio
(next tasks).

## Context

- Spike TASK-024 (branch `task/024-swotted-spike` @ ae243ba, this worktree
  starts from it): report at
  `/home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-024/report.md`.
  Read it first. The draft `demos/swotted-patterns/pipeline.py` works, is
  reproducible (seed + 1 thread) and its round-trip check prints `True`.
- Decisions by the human (2026-11-12, `../main.md` backlog item 6):
  - Framing: **TanaT bridges tools**, not "deep learning". SWoTTeD is one
    example of a model fed by a TanaT tensor.
  - Data: **option A**, the MIMIC-IV demo, presented as an **illustration**:
    the patterns are not stable across seeds (spike), so nothing in the shown
    code, comments or prints may claim clinical findings.
  - Card: title `From trajectories to tensors`, subtitle `Turn care pathways
    into PyTorch-ready tensors, learn temporal patterns with SWoTTeD, and
    bring them back into TanaT.`
  - Defaults accepted: CI cost (+0.9 GB, +45 s) with CPU torch and pip cache;
    dominant pattern = largest total activation + "No pattern" class; keep
    ICD-9 and ICD-10 as they are; SWoTTeD LGPL-3 imported, not redistributed.
- Shown code budget: mimic-clustering shows 67 non-empty, non-comment lines
  for 4 min of narration. The draft has ~180. Target **<= 90 shown lines**.
  A block that runs but is not listed in `config.js` stays hidden (README,
  "Adding a New Demo"): put plumbing (SWoTTeD config, seed, DataLoader,
  trainer flags, plot styling) in blocks meant to be hidden, and keep the
  shown blocks about the bridge.
- Story the shown blocks must carry (one station each, staged in a later task):
  1. Trajectories in TanaT: load the CSV, align on the first procedure, build
     the pool.
  2. Keep the 30 most frequent codes, drop empty sequences.
  3. **TanaT -> tensor**: `to_tensor` returns array + ids + feature names.
  4. **Tensor -> SWoTTeD**: transpose, fit.
  5. The learned patterns: top codes with titles + heatmap (`4b`, keep it).
  6. **Back into TanaT**: dominant pattern as a static feature, the
     round-trip check, one timeline per pattern.
- Figure `5c` (timeline per pattern) is weak: facets look alike (orchestrator
  review of the spike). Redesign so each facet shows what its pattern is
  about, e.g. events whose code belongs to the facet's pattern top codes in
  the pattern colour, the rest grey; keep `figsize` readable at full width.
  `5d` (activation heatmap): keep it only if it serves step 6, else drop it.
- tanat-demo rules (`../main.md`, "Decisions and why"): code written once and
  really executed; outputs shown as the libraries print them (only the
  pipeline's own prints are tuned); no network at run time; versions pinned;
  `polars<2` stays.
- `generate_all.py` runs every demo: without swotted installed it fails on
  this demo. Local devs and CI must install the extras.

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-pipeline   # branch task/025-swotted-pipeline from task/024-swotted-spike @ ae243ba
depends_on: [TASK-024]
inputs:
  - spike report: /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-024/report.md
  - draft: demos/swotted-patterns/pipeline.py, demo.json, tests/test_swotted_labels.py
  - CI: .github/workflows/pages.yml; README.md
  - ready venv (Python 3.12, tanat 0.10.4, polars<2, CPU torch, swotted --no-deps, lightning, munkres, omegaconf, pytest): /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/tmp/opencode/cpu-venv
```

## Output contract

```yaml
artifacts:
  - demos/swotted-patterns/pipeline.py   # final; shown blocks <= 90 non-empty non-comment lines, hidden blocks for plumbing
  - demos/swotted-patterns/demo.json     # decided title/subtitle; description and tags on the bridge framing, no "deep learning" claim
  - requirements-swotted.txt             # CPU torch index + pinned torch, lightning, munkres, omegaconf (versions from the spike env)
  - .github/workflows/pages.yml          # installs requirements-swotted.txt and `swotted==1.0.3 --no-deps`
  - README.md                            # demo table row, install of the extras, "Adding a New Demo" untouched otherwise
  - tests/test_swotted_labels.py         # still passes; skip-if-no-swotted kept
  - /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-025/blocks.md  # handed to the narration task
contract:
  - "`python generate_all.py` (all demos) passes in the venv; two clean runs of swotted-patterns give the same outputs.json (ignoring TanaT's `Done (... s)` timing)"
  - "`pytest tests/` passes in the venv (front tests included); mimic-clustering outputs unchanged"
  - shown blocks carry the 6-step story above; no print or comment claims clinical meaning; one comment or print says the patterns are an illustration on 64 patients
  - figure 5c: each facet visibly differs and relates to its pattern
  - blocks.md lists every block id, shown or hidden (your proposal), its code line count, its printed output and figure, and which story step it serves, so the narration and staging can be written without rerunning
returns: blocks.md path + commits on task/025-swotted-pipeline (git log --oneline task/024-swotted-spike..HEAD); no push, no PR (the orchestrator opens it)
```

## Steps (suggested)

1. Read the spike report and draft; cut the shown code to the story, move
   plumbing to hidden blocks.
2. Redesign 5c; decide on 5d.
3. `demo.json`, `requirements-swotted.txt`, CI step, README.
4. Run `generate_all.py` twice + `pytest tests/`; write blocks.md.

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

Done, needs review. Branch `task/025-swotted-pipeline`, 2 commits
(`git log --oneline task/024-swotted-spike..HEAD`):

- `7f54edf feat(demo): final swotted-patterns pipeline and card`
- `6f8b9f7 build: install the swotted-patterns extras locally and in CI`

- Shown code: **84** non-empty non-comment lines (budget 90) in 11 blocks
  (1a 1b 2a 3a 4a 4c 5b 5c 6a 6b 6d); hidden: 1c, 4b (SWoTTeD plumbing, 38
  lines), 5a, 6c (colouring). Six stations carry the story.
- Figure `5c` (pattern heatmap) kept; the timeline per pattern is now `6d`:
  an event is coloured with the pattern colour when its code is among the 6
  heaviest of its patient's pattern (hidden block 6c adds a per-event `role`
  feature), grey otherwise. Facets visibly differ. `5d` dropped.
- Illustration statement: first print of 5b, "Illustration only: 5 patterns
  learned from 63 patients". No print or comment claims clinical meaning.
- Card: decided title/subtitle; description and tags on the bridge framing.
- `requirements-swotted.txt` (CPU torch 2.15.0, lightning 2.6.6, munkres 3.0.0,
  omegaconf 2.4.0), CI installs it + `swotted==1.0.3 --no-deps`, pip cache
  keyed on both requirements files, README row + install notes.
- Tests: `python generate_all.py` (both demos) passes twice from a clean
  `outputs/`; swotted-patterns `outputs.json` identical (md5 abe81a3f, minus
  TanaT's `Done (... s)`). `pytest tests/`: 38 passed, 8 skipped (the 8 are the
  Playwright front tests: playwright is not in the ready venv, so the front
  tests were NOT run locally; CI runs them).
- mimic-clustering: pipeline untouched; its outputs.json differ between runs
  only by TanaT timings and the temp store path (pre-existing).

### Artifacts produced

- `demos/swotted-patterns/pipeline.py`, `demo.json`
- `requirements-swotted.txt`, `.github/workflows/pages.yml`, `README.md`
- `tests/test_swotted_labels.py`: unchanged, passes (the names it reads from
  the pipeline namespace are kept)
- `.exchange/TASK-025/blocks.md`

### Opinion / concerns

- 63 patients, not 64: the spike's top-30 selection (`sort_values`, quicksort)
  breaks ties on the 30th code arbitrarily and could drift across numpy/CPUs;
  `nlargest(30)` is deterministic (ties by code). Tensor (63, 345, 30), same
  232 non-zero cells. The patterns listed in the spike report therefore differ.
- `6d.png` is not byte-identical between runs: TanaT draws coloured and grey
  markers in a non-deterministic order, so overlapping same-day events swap
  z-order (outputs.json is identical). Same family as the known legend-order
  issue; for upstream.
- The landing now lists swotted-patterns but there is no `config.js` yet, so
  its player page is empty until the staging task.
- `torch==2.15.0` with `--extra-index-url` relies on pip preferring `2.15.0+cpu`
  over the PyPI CUDA wheel (local version sorts higher): untested here (no
  network); the first CI run will tell. Pinning `torch==2.15.0+cpu` is the
  strict alternative, but breaks macOS dev machines.
- Local devs running `python generate_all.py`/`run.py` now need the extras
  (README says so).

### CLARIFICATION NEEDED

None.
