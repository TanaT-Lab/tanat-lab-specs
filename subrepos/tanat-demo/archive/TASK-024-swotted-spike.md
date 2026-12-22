---
id: TASK-024
title: Spike - can the SWoTTeD tutorial become a second demo?
status: done      # open | in_progress | done | needs_review | rejected
parent: subrepos/tanat-demo/main.md
subrepo: tanat-demo
assignee: coder
model: claude-sonnet (atomic-coder subagent)
created: 2026-11-12
updated: 2026-11-13
worktree: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-spike
---

# TASK-024: Spike - can the SWoTTeD tutorial become a second demo?

## Goal

Find out, by running it, whether the TanaT tutorial "Learning clinical temporal
patterns with SWoTTeD" can be turned into a second narrated demo
(`demos/swotted-patterns/`) that meets the tanat-demo rules, and hand back a
working draft `pipeline.py` plus a short report with measured numbers and a
recommendation.

## Context

- Human request (2026-11-12): a second demo on **Deep Learning**, inspired by
  the SWoTTeD tutorial. It is also backlog item 6 of `../main.md` ("a second
  demo, to prove adding a demo = a folder").
- Reference tutorial (read it first):
  `/home/omni/TanaT-Lab/TanaT/doc/source/user-guide/tutorials/learning/phenotype_with_swotted.py`
  (TanaT HEAD = tag v0.10.4). Steps: SQL ingest of `hosp/procedures_icd` into
  an `EventSequencePool`, keep the top 30 ICD procedure codes, drop empty
  sequences, `pool.to_tensor(features="icd_code", bin_size="365D",
  fill_value=0, ohe=True)` -> `(N, M, K)`, transpose to `(N, K, M)`, train
  `fastSWoTTeDModule` (R=5, Tw=7, Bernoulli, 50 epochs, CPU), print the top
  codes per pattern, assign each patient its dominant pattern.
- tanat-demo rules (`../main.md`, "Decisions and why"): code written once in
  `pipeline.py` and really executed by `generate_all.py`; **no network at run
  time** (data as a versioned CSV in `data/`, rebuilt by a script with
  `--check`, provenance + ODbL licence documented); versions pinned; narration
  under 4 min 45 of audio; outputs shown as the libraries print them.
- See `demos/mimic-clustering/pipeline.py` and `data/build_csv.py` for the
  existing conventions (preamble before the first `# %%`, one figure max per
  block, `# %% <id>` blocks).
- Known weak spots of the tutorial, to check (not to assume):
  1. `bin_size="365D"` but the comments say `Tw = 7` **days**: with yearly
     bins the window is 7 years. MIMIC shifts dates per patient (2110-2210).
  2. No seed: are the patterns stable between two runs?
  3. 100 demo patients, ~92 with procedures: are the patterns meaningful or
     noise? ICD codes alone (e.g. `0331`) mean nothing to an audience.
  4. `swotted` 1.0.3 (LGPL-3) declares heavy deps (lightning,
     pytorch-lightning, fastapi, jupyter, ipykernel, psycopg, ...); torch from
     plain PyPI on Linux pulls CUDA wheels (GBs). CI installs everything on
     each run.
  5. `polars<2` is pinned for tanat 0.10.4 (static-feature join bug).

## Input contract

```yaml
repo: /home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-spike   # branch task/024-swotted-spike, from main @ 84ace6f
depends_on: []
inputs:
  - TanaT tutorial: /home/omni/TanaT-Lab/TanaT/doc/source/user-guide/tutorials/learning/phenotype_with_swotted.py
  - tanat-demo conventions: README.md, data/README.md, data/build_csv.py, demos/mimic-clustering/pipeline.py, generate_all.py
  - MIMIC-IV demo SQLite via tanat.dataset.access("mimic4") (network allowed in this spike, at build time only)
```

## Output contract

```yaml
artifacts:
  - data/build_procedures_csv.py      # rebuilds data/mimic_procedures.csv from access("mimic4"); --check mode like build_csv.py
  - data/mimic_procedures.csv         # subject_id, time (day), icd_code, icd_version, long_title (from hosp/d_icd_procedures)
  - demos/swotted-patterns/pipeline.py  # draft: tutorial ported to the CSV, runs via `python generate_all.py swotted-patterns`
  - demos/swotted-patterns/demo.json    # minimal card metadata
  - requirements file change: proposal only (see report), CPU-only torch
  - /home/omni/TanaT-Lab/tanat-lab-specs/subrepos/tanat-demo/tasks/.exchange/TASK-024/report.md
contract:
  - pipeline.py reads only data/mimic_procedures.csv (no SQL, no network) and runs end to end with tanat==0.10.4 and polars<2
  - training is seeded; two runs give the same printed patterns (state it in the report with the evidence)
  - the report gives measured numbers for: tensor shape and sparsity per bin size tried (at least 1D, 7D, 30D, 365D) with the matching Tw, training time on CPU, generate_all.py wall time, install size/time of the extra deps with the CPU torch index vs the swotted declared deps
  - the report says, for the best configuration, the top procedures per pattern with their long_title, and whether a non-specialist could read them
  - the report proposes 1-2 figures that make the patterns visible (e.g. pattern heatmap codes x Tw, patient activations) and the draft pipeline produces them
  - round trip back into TanaT (decided 2026-11-12, see ../main.md backlog 6): the draft pipeline adds each patient's dominant pattern to the pool as a static feature and draws one timeline per pattern (as mimic-clustering does per cluster); the report checks the labels land on the right patients (compare with the ids returned by to_tensor)
  - the report ends with a recommendation: go / go with changes / no-go, and the open questions for the human
  - existing tests still pass (pytest tests/), mimic-clustering untouched
returns: report.md path + branch task/024-swotted-spike (commits, no PR)
```

## Steps (suggested)

1. Set up a venv in the worktree with `requirements.txt` + `swotted` using
   `--extra-index-url https://download.pytorch.org/whl/cpu`; try `swotted`
   with `--no-deps` + only what its import actually needs; measure both.
2. Write `data/build_procedures_csv.py` on the model of `data/build_csv.py`;
   join `hosp/d_icd_procedures` for `long_title`; document it in
   `data/README.md` (same source and licence).
3. Port the tutorial to `demos/swotted-patterns/pipeline.py` (`# %% <id>`
   blocks, CSV source via the TanaT builder as in mimic-clustering). Seed
   torch/numpy. Keep the tutorial's steps; deviations go in the report.
4. Sweep bin size / Tw, pick the configuration whose patterns are readable;
   add the figure(s).
5. Write the report; commit on the branch (one logical change per commit).

## Attempts

- **1 - opencode (albert/deepseek-v4-flash-0731), 2026-11-12, stopped by the
  orchestrator after 11 min** at the human's request (switch to Claude Sonnet
  for speed). Done: step 1 only, no commit, worktree clean. Measurements to
  reuse (from `.exchange/logs/TASK-024-1.log`):
  - venv with `swotted` and its declared deps (incl. CUDA torch): **6.3 GB**.
  - venv `tanat==0.10.4` + `polars<2` + `swotted --no-deps` + `lightning` +
    torch CPU (`--extra-index-url https://download.pytorch.org/whl/cpu`):
    **1.8 GB** (torch CPU alone 776 MB); `import tanat, polars, torch,
    swotted` OK. Kept at `.exchange/tmp/opencode/cpu-venv` (Python 3.12):
    reuse it, do not reinstall. Install time not recorded: measure it if cheap.
  - `swotted/fastswotted.py` lines 119 and 240: `SyntaxWarning: invalid escape
    sequence '\o'` at import (noise in the shown output, note it).

## Result

> Filled in by the executor. Do not delete the contract above; append the
> outcome below and flip `status` in the front-matter.

### Outcome

**Recommendation: go with changes** (the workflow yes, the "clinical findings" no). Draft runs end to end via `python generate_all.py swotted-patterns` (12 blocks, 3 figures, 39-45 s wall, training 28 s). Branch `task/024-swotted-spike`, 3 commits, not pushed. Full measured report: see the hand-back message of the coder (the `report.md` write was refused by the harness: "subagents return findings as text").

Key measured facts:

- Tutorial weak spot 1 confirmed: `365D` + `Tw=7` = 7 years; on the absolute MIMIC axis (2110-2210, dates shifted per patient) 1D/7D bins hit the 2000-bin cap (33,204 / 4,744 bins). Draft aligns each patient on their first procedure (integer day timestep), keeps the first 365 days: tensor `(64, 345, 30)`, 232 non-zero cells, 99.965% sparse.
- Tensor per bin (top-30 codes, aligned, overlap `max`): 1D (69,2700,30) 99.9949%; 7D (69,376,30) 99.9663%; 30D (69,88,30) 99.8655%; 365D (69,8,30) 98.65%. Absolute axis: 30D (69,1107,30), 365D (69,91,30) 99.88%.
- Extra tutorial defects found: (a) `to_tensor(ohe=True)` default `overlap_rule="first"` keeps one code per bin (91 vs 227 non-zero cells at 365D); (b) 50 epochs = 50 optimiser steps, not converged (loss 267k vs 1.4k at 300); (c) step 7 `mode(argmax)` gives pattern 1 to every patient (64/64) once converged: draft uses sum of activation + "No pattern" (13/64).
- Reproducibility: seed alone is not enough (multi-thread runs differed); `torch.set_num_threads(1)` + seed gives identical patterns/pathways and identical `outputs.json` text in 3/3 full runs.
- **Patterns are not stable across seeds**: matched top-5 Jaccard 0.19-0.27 vs random baseline 0.20 (R=5, K=30); smaller R/K only slightly above chance. Only ~232 non-zero cells for 1,050 pattern parameters.
- Install: swotted declared deps + plain PyPI torch = 6.3 GB (CUDA 2.15.0+cu132: nvidia 3.0 GB, torch 1.2 GB, triton 1.0 GB); CPU torch index + `swotted --no-deps` + lightning/munkres/omegaconf = 1.8 GB venv (torch 776 MB; ~0.9 GB over today's requirements). Times from attempt 1 (warm uv cache): full ~50 s, CPU torch ~9 s.
- Round trip works: `pool.add_static_features` + `timeline().facet(by="pattern", is_static=True)` on a timestep pool; labels verified on the right patients (block 5b prints `True`, `tests/test_swotted_labels.py`, 2 tests).
- Tests: `pytest tests/` 65 passed, 1 skipped (the swotted test, skipped in the env without swotted; it passes (2 passed, 40 s) in the CPU venv). mimic-clustering untouched.

### Artifacts produced

Branch `task/024-swotted-spike` in `/home/omni/TanaT-Lab/.worktrees/tanat-demo-swotted-spike`:

- `f823666 feat(data): add mimic_procedures.csv and its rebuild script` (`data/build_procedures_csv.py` with `--check`, `data/mimic_procedures.csv` 722 rows, `data/README.md` section)
- `22cbe3f feat(demo): draft swotted-patterns pipeline` (`demos/swotted-patterns/pipeline.py`, `demo.json`)
- `ae243ba test: swotted-patterns labels land on the patients of the tensor` (`tests/test_swotted_labels.py`)
- Scratch (not versioned): `.exchange/tmp/TASK-024/` (sweep.py, stab.py, blocktime.py, logs); venv reused `.exchange/tmp/opencode/cpu-venv` (pytest added to it).
- Requirements change: proposal only (no file touched): `requirements-swotted.txt` with `--extra-index-url https://download.pytorch.org/whl/cpu`, `torch`, `lightning`, `munkres`, `omegaconf`, plus `pip install --no-deps swotted==1.0.3` in CI/README. No `config.js`, `SCRIPT.md`, audio.

### Opinion / concerns

- Plumbing is cheap and the round trip is a good demo of "TanaT feeds a DL model and takes the result back", but the content is weak: on 100 patients SWoTTeD's patterns are at chance level between seeds. A public demo should say "illustration", or find a bigger/synthetic dataset. Backlog item 6 ("prove adding a demo = a folder") is met on the structure side.
- Worth an upstream note to TanaT: `overlap_rule="first"` default under `ohe=True` drops codes, and the tutorial's 50 epochs and step 7 are broken.
- CI cost: +~0.9 GB, +~45 s per run (mimic demo: 15 s). Consider a separate job.
- Commit trailers: the role file says no trailers, the launch prompt and harness say add `Co-Authored-By`; I used `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` (the harness line) on all 3 commits, rather than "Claude Sonnet".
- Another pytest (not mine, PID started 21:01) held port 8723 for ~8 min during my run, contrary to the launch note; my first front-test attempt failed on the port, the full run afterwards was clean (65 passed).

### CLARIFICATION NEEDED

1. Are patterns that are at chance level between seeds acceptable for a public demo if narrated as an illustration of the pipeline? If not: bigger cohort impossible (full MIMIC is credentialed), so synthetic data or drop.
2. CI budget (+0.9 GB, +45 s) acceptable on every PR, or separate job / cached outputs?
3. SWoTTeD is LGPL-3: OK as an imported library for the demo?
4. Dominant pattern definition: sum of activation with a "No pattern" class (draft) instead of the tutorial's mode-of-argmax (degenerate).
5. ICD-9 vs ICD-10 duplicates split concepts (e.g. ventilation): keep both, restrict to one version, or map?
