# Specification: approaches to bring TanaT to R

> Design space of the sub-project, from the 2026-11-20 study. Approach A is
> **chosen**; B is used **inside** A; C, D and E are **not pursued** at this
> stage and are kept here so the choice can be revisited with the evaluation
> results (`evaluation.md`).

## Objective

Make most of TanaT's features usable from an R session, with an API that R
users find natural, at a maintenance cost the lab can sustain, and without
losing the performance of TanaT's numba kernels.

## What shapes the choice

Facts about TanaT (commit `deba869`, 2026-11-20) that any approach must handle:

| Fact | Consequence for an R wrapper |
|---|---|
| About 30 000 lines of Python, numba kernels for the metrics. | Re-implementing is expensive; calling the kernels keeps their speed. |
| Components are found by name through registries (`register_name="edit"`, `"dtw"`, ...) and configured by Settings dataclasses. | Generic R constructors (`tt_metric("edit", ...)`) can cover a whole registry; bindings can be generated. |
| Pools are stored on disk (Arrow store in the TanaT workspace) and read through polars. | Data enters once (build), then stays on the Python side; only results come back to R. |
| Pools change in place (`cast_features`, clustering adds labels); `copy()` and `inplace=` exist. | The R API must choose and document a mutability policy. |
| `import tanat` calls PyPI (`tanat-utils` `check_latest_version`). | The wrapper must avoid an uncontrolled network call at load time. |
| Builders and metrics print progress boxes and bars. | The wrapper must keep the R console readable. |
| Results are Python objects (`DistanceMatrix`, clusterers, matplotlib figures). | Each needs an R conversion (`dist`, factor, image or ggplot). |

## Approaches

| Id | Approach | Status |
|---|---|---|
| A | **reticulate wrapper** of the published `tanat`, with an R layer (S3 classes, conversions, `dist` outputs). | **chosen** |
| B | **Generated bindings**: a script reads the registries and Settings dataclasses and writes R functions and roxygen docs. | used inside A for long registries |
| C | **Native R re-implementation** (Rcpp kernels, R data structures). | not pursued |
| D | **Shared compiled core**: kernels moved to Rust or C++, bound to Python (pyo3) and R (extendr, Rcpp). | not pursued; possible later step |
| E | **File or service interop**: Python CLI, REST or Arrow Flight service, or exchange of parquet stores. | not pursued as an API; file paths used inside A for large inputs |

### A. reticulate wrapper (chosen)

- **Pros:**
  - covers all of TanaT at once with a single code base; new TanaT features
    reach R without porting;
  - keeps numba performance: the R layer only adds call and conversion costs
    (measured as small in the spike, `main.md` "Current state");
  - `reticulate::py_require()` can provision the Python environment (through
    uv) without user action;
  - accepted on CRAN (e.g. keras, tensorflow).
- **Cons:**
  - needs a compatible Python stack; binary incompatibilities happen
    (reticulate 1.35 fails with NumPy 2);
  - in-place changes conflict with R's copy-on-modify habits;
  - Python errors and tracebacks reach users unless translated;
  - plots are matplotlib figures, not ggplot objects;
  - numba JIT cold start in every new session.

### B. Generated bindings (inside A)

- **Pros:** the R functions and docs for registries (metrics, criteria,
  clusterers) stay in sync with TanaT; adding a metric in TanaT adds it in R.
- **Cons:** generated code is less idiomatic; the generator is one more tool
  to maintain and depends on TanaT keeping Settings dataclasses documented.
- **Use:** for the long, regular lists only; the main workflow (pools,
  distances, clustering) is written by hand.

### C. Native R re-implementation

- **Pros:** no Python, fully idiomatic R, CRAN-friendly, natural integration
  with TraMineR.
- **Cons:** rewriting about 30 000 lines; two code bases that diverge; most of
  the state sequence part duplicates what TraMineR already offers.
- **When to revisit:** only for a small subset that TraMineR lacks, if the
  evaluation shows Python is a blocker for the target users.

### D. Shared compiled core

- **Pros:** best long-term performance; R would not need Python for the
  computations.
- **Cons:** a deep refactor of TanaT (numba kernels rewritten); covers the
  kernels only, while the data model (stores, metadata, polars) would still
  be duplicated.
- **When to revisit:** after a "go", if cold start or installation are the
  main complaints and TanaT wants compiled kernels for its own reasons.

### E. File or service interop

- **Pros:** fully decoupled, language-agnostic, suits batch pipelines.
- **Cons:** no live objects, latency, poor interactive experience; not what
  exploratory sequence analysis in R needs.
- **Use inside A:** large inputs are given as a parquet or CSV path (read by
  polars on the Python side) instead of an R `data.frame`, to avoid copying
  data through R (`r_api.md`, "Data input").

## Design rules for A

- Only TanaT's **public API** is called; no access to private modules or the
  store layout.
- One internal helper wraps every Python call: it converts exceptions to R
  conditions and applies the verbosity setting.
- Python objects stay on the Python side; R objects hold references to them
  and convert on demand (`as.data.frame`, `as.dist`, `as.factor`).
- Every conversion that can lose information (time zones, categorical
  levels, missing values, integer width) is documented in `r_api.md` and
  covered by a round-trip test.

## Open questions

- Whether approach D becomes relevant for TanaT itself (independently of R).
- Whether the generated bindings (B) should be produced by TanaT (a
  machine-readable description of its registries) rather than by tanat-r.
