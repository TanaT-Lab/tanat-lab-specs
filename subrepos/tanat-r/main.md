---
subrepo: tanat-r
parent: TanaT Lab        # ../../main.md
status: draft            # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-12-16
updated: 2026-12-16
tags: [r, reticulate, wrapper, traminer, sequence-analysis, wip]
---

# tanat-r - sub-repo spec

> Spec of the **tanat-r** exploration: making TanaT usable from R. This file
> places it in the ecosystem and records its decisions; the detailed specs are
> in the files listed under "Specs in this folder".

## Purpose / role in the ecosystem

An R package that gives R users access to most of TanaT's features (pools,
metrics, clustering, criteria, zeroing, simulation, visualization) with an
API that feels like R, without re-implementing TanaT. It also connects TanaT
to the R sequence analysis ecosystem (TraMineR, `cluster`, WeightedCluster).

## Goal

1. **Feasibility:** show that a wrapper can expose TanaT's main workflow to R
   users with an idiomatic API, a reasonable installation and faithful data
   type conversions.
2. **Efficiency:** measure the cost of the wrapper (calls, data transfer,
   cold start) and compare TanaT, called from R, with TraMineR on the
   distance computations they share.
3. **Decision:** end with a documented go / no-go on maintaining the package
   (criteria in `evaluation.md`).

The project is exploratory: the first deliverable is the evaluation, not a
release.

## Scope

- **In scope:**
  - an R package wrapping the **published** `tanat` through `reticulate`
    (approach chosen in `approaches.md`);
  - an R layer: S3 classes, constructors, R type conversions, `dist` outputs,
    errors as R conditions (`r_api.md`);
  - interoperability with TraMineR (`stslist` objects) and with R clustering
    packages;
  - vignettes porting TanaT tutorials, and a benchmark suite with its report
    (`evaluation.md`).
- **Out of scope:**
  - re-implementing TanaT algorithms in R or C++ (approaches C and D in
    `approaches.md`, not pursued at this stage);
  - changes to TanaT itself: they are requested from `tanat` (see
    "Interfaces"), not made here;
  - a CRAN release before the go / no-go decision.

## Interfaces with other sub-repos

- **Depends on** `tanat` (PyPI, `tanat>=0.10.4`), through its **public API**
  only: `build_events`, `build_intervals`, `build_states`,
  `build_trajectories`, `set_workspace`, pools (`cast_features`, `copy`,
  `unique_ids`, `temporal_data()`, `static_data()`, `[id]`), entity and
  sequence metrics (registry names such as `"edit"`, `"dtw"`, `"lcs"`),
  `compute_matrix` / `compute_cross_matrix` and `DistanceMatrix`
  (`to_numpy()`, `ids`), clusterers (`PAMClusterer`, `CLARAClusterer`,
  hierarchical), `tanat.dataset` simulation functions, visualization results.
  A change of these in `tanat` must be reflected here.
- **Python side** is installed by the R package itself
  (`reticulate::py_require()`), not by the user.
- **Requests to `tanat` and `tanat-utils`** (to add to their boards if
  accepted):
  1. `tanat-utils`: an environment variable that disables
     `check_latest_version` (`check_version.py`), which `import tanat` runs.
     Today it always calls PyPI (0.5 s timeout, silent when offline) and has
     no switch;
  2. `tanat`: `cache=True` on the numba kernels, to remove most of the JIT
     cold start (about 6 s on the first metric call of each session,
     measured 2026-11-20); this also benefits Python users;
  3. `tanat`: a way to silence the progress output of builders and metrics
     (boxes and progress bars written to the console), if `verbose` is not
     available
     everywhere.
- **Consumed by:** no other sub-repo. `tanat-demo` could show an R notebook
  once the package exists.

## Code location

Local folder `TanaT-lab/tanat-r` (empty on 2026-12-16). Target repo
`TanaT-Lab/tanat-r` on GitHub, to be created (`tasks/README.md`, TASK-003).
R package layout (`DESCRIPTION`, `R/`, `tests/testthat/`, `vignettes/`),
documentation with roxygen2. The R package name is an open question
(proposed: `tanatr`, since R package names cannot contain `-`).

## Public API

Proposed, not implemented. The contract is in `r_api.md` and is fixed at the
"Signatures First" hold points of TASK-004 to TASK-006. Typical use:

```r
library(tanatr)

pool <- tt_states(df, id = "id", start = "start", end = "end")
tt_cast(pool, status = "categorical")

m <- tt_metric("edit", entity_metric = tt_entity_metric("hamming", entity_feature = "status"))
d <- tt_dist(pool, m)                 # an R `dist` object
cl <- tt_cluster(pool, "pam", k = 5, metric = m)
table(cl)
```

## Current state (2026-12-16)

No code. A feasibility spike was run on 2026-11-20 (R 4.3.3, TanaT dev
`0.10.3.post1.dev36` in a local venv, numpy 2.3.5, polars 1.37.1,
pandas 2.3.3):

| Check | Result |
|---|---|
| R `data.frame` -> `build_states` -> `EditSequenceMetric(HammingEntityMetric).compute_matrix` -> `DistanceMatrix.to_numpy()` -> R matrix | works |
| Same distances as TraMineR `seqdist(method = "OM", indel = 1, sm = CONSTANT 1)` | identical (correlation 1.000 at n = 200, 1000, 3000) |
| reticulate 1.35 with NumPy 2.x | fails ("incompatible NumPy binary version"); reticulate 1.47 works |
| Overhead | build 200 sequences 0.05 s; 200 x 200 matrix to R 0.02 s |
| First metric call in a new session | about 6 s (numba JIT, no `cache=True` in TanaT); 0.03 s on the second call |

The spike timings against TraMineR are **not** a valid comparison: the larger
datasets repeated the same 200 sequences, and TraMineR computes identical
sequences only once. The spike script was not kept; TASK-002 rebuilds it.

## Decisions and why

| Topic | Decision | Why |
|---|---|---|
| Approach | Wrap the published `tanat` with `reticulate` (approach A), with generated bindings for long registries (approach B inside A). | Full coverage with one code base, numba speed kept, new TanaT features reach R for free; the spike showed it works. See `approaches.md`. |
| Dependency | Published `tanat` from PyPI with a minimum version, installed by `reticulate::py_require()`. | Same rule as `tanat-demo` and `tanat-graphs`; users do not manage a Python environment. |
| Minimum reticulate | A version that supports NumPy 2 (1.47 tested; exact minimum set by TASK-002). | reticulate 1.35 fails with NumPy 2, which TanaT's dependencies install. |
| Distances | Returned as R `dist` objects labelled with sequence ids. | Plugs directly into `hclust`, `cluster::pam`, WeightedCluster and TraMineR tools. |
| Equivalence with TraMineR | Checked by tests on shared metrics, not assumed. | The spike found identical Edit / OM results; this must hold for each metric pair claimed. |
| Workspace | The package never writes to `~/.tanat` without the user's choice; tests always use a temporary workspace. | Same rule as `tanat-graphs`; R CMD check forbids writing to the home folder. |

Proposed, to confirm at the TASK-004 hold point: **reference semantics**.
TanaT pools change in place (`cast_features`, `fit` of a clusterer adds the
labels as static features). The R functions keep this behavior, document it,
return the pool invisibly (so they chain with `|>`), and offer `tt_copy()`.
The alternative, copying by default, is safer for R users but costs a store
copy per call (`r_api.md`, "Mutability").

## Development rules

- Lab-wide conventions apply (`../../conventions.md`).
- The TanaT constitution (`../tanat/constitution.md`) is written for Python.
  What applies here:
  - **no em dashes** anywhere (code, roxygen docs, vignettes, specs);
  - **"Signatures First"** for every new group of functions: plan, then
    roxygen docs and signatures with bodies that only call
    `stop("not implemented")`, then a hold point for interface approval,
    then the implementation;
  - the data model concepts (entity, sequence, trajectory, pool) are kept as
    is in R names and docs;
  - functional tests, with snapshots for complex outputs.
- R-specific rules:
  - tidyverse style guide for R code; roxygen2 for docs and `NAMESPACE`;
  - one `tt_` prefix for exported functions (proposed, see "Open
    questions");
  - every Python call goes through one internal helper that turns Python
    exceptions into R conditions of class `tanat_error`;
  - Python modules are imported with `delay_load = TRUE` in `.onLoad`, so
    loading the package does not start Python;
  - tests with testthat (3rd edition), `expect_snapshot()` for printed
    outputs, a `skip_if_no_tanat()` helper so the suite skips cleanly when
    Python is unavailable, and an autouse-like setup that calls
    `tanat$set_workspace()` on a temporary folder;
  - `R CMD check` with no errors or warnings is required before a task is
    marked done.

## Known issues / risks

- **Installation:** the R package depends on a working Python with
  compatible binary packages (NumPy 2 needs a recent reticulate). This is the
  main risk for R users; TASK-002 measures it on a clean machine.
- **Cold start:** about 6 s of numba JIT per kernel and per session until
  TanaT adds `cache=True` (request to `tanat`).
- **PyPI check at import:** `import tanat` contacts PyPI (up to 0.5 s, no
  switch in `tanat-utils` as of 2026-12-16). Not acceptable for CRAN (no
  network access without consent); needs the `tanat-utils` request. Until
  then, the warning it may emit is silenced on the R side, but the call
  itself still happens.
- **Console noise:** builder and metric progress boxes are printed in R.
- **Mutability:** in-place changes surprise R users (copy-on-modify is the R
  norm).
- **Pool lifecycle:** each pool owns a virtual context on disk, cleaned by a
  Python finalizer when the pool is garbage collected. From R this depends on
  R's garbage collector releasing the reticulate reference; a crashed session
  leaves `tmp/` folders behind. To check in TASK-004.
- **Large distance matrices:** an R `dist` of n = 20 000 is about 1.6 GB of
  doubles; TanaT can memory-map its matrices. A lazy (Python-backed) option
  may be needed (`r_api.md`, "Distances").
- **Plots:** TanaT draws with matplotlib; R users expect ggplot2 or base
  graphics.

## Next (backlog)

Organized in waves in `tasks/README.md`:

1. Wave 1: package skeleton, environment spike (versions, clean install,
   cold start), GitHub repo and CI.
2. Wave 2: first end-to-end slice (pools, metrics and distances,
   clustering), each with a "Signatures First" hold point.
3. Wave 3: coverage (trajectories, criteria, zeroing, simulation,
   visualization, generated bindings).
4. Wave 4: TraMineR interoperability and equivalence tests.
5. Wave 5: evaluation (vignettes, benchmarks, user test, go / no-go).
6. Wave 6 (only on "go"): release on r-universe, CRAN later.

## Decisions on the project

| Topic | Decision | Date |
|---|---|---|
| Nature | Exploration: the expected outcome is a go / no-go decision backed by `evaluation.md`. | 2026-12-16 |
| Approach | reticulate wrapper of the published `tanat` (`approaches.md`). | 2026-12-16 |
| Release | None before the go / no-go decision. | 2026-12-16 |

## Open questions

- R package name (`tanatr`, `rtanat`, `tanat`?) and function prefix (`tt_`?).
- Reference semantics vs copy by default (TASK-004 hold point).
- Whether `tanat-utils` and `tanat` accept the requests listed under
  "Interfaces" (version check switch, numba cache, quiet mode).
- Visualization: keep matplotlib images, or rebuild the main plots with
  ggplot2 from data returned by TanaT.
- Effort: the 2026-11-20 study gave rough guesses (half a day for wave 1
  setup, 3 to 5 days for the slice, 1 to 2 weeks for coverage, 3 to 4 days
  for TraMineR interop). They were not derived from a task breakdown; to
  re-estimate after wave 2.
- Which TraMineR users run the user test (`evaluation.md`).

## Specs in this folder

- `approaches.md` - design space: the five ways to bring TanaT to R, pros and cons, choice
- `r_api.md` - R API contract: naming, classes, type conversions, mutability, environment
- `evaluation.md` - feasibility and efficiency protocol, go / no-go criteria
- `tasks/README.md` - task board

## Referenced specs

- `../../main.md` - global spec
- `../../architecture.md` - dependencies between sub-repos
- `../tanat/constitution.md` - TanaT rules (partly apply, see "Development rules")
- `../tanat/testing.md` - test strategy of the core library
