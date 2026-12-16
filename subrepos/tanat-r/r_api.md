# Specification: R API of tanat-r

> Contract of the R layer over TanaT (approach A of `approaches.md`).
> **Proposed**: function names and signatures are fixed at the "Signatures
> First" hold points of TASK-004, TASK-005 and TASK-006 (`tasks/README.md`);
> this file is updated with what is approved there.

## Principles

1. **R first:** inputs and outputs are R objects (`data.frame`, factor,
   `dist`, character vectors); Python objects stay hidden behind S3 classes.
2. **Thin:** the R layer converts and documents; it never re-implements a
   TanaT algorithm.
3. **Complete by registry:** a component family available by name in TanaT
   (registry, `list_registered()`) is available by the same name in R.
4. **Faithful:** every conversion is documented and tested by a round trip;
   a lossy conversion warns.
5. **Quiet by default:** no Python progress output, no PyPI warning, unless
   the user asks for it.

## Naming

- Exported functions start with `tt_` (proposed prefix, open question in
  `main.md`). Snake case.
- Component names are TanaT's registry names, as strings: `"edit"`, `"dtw"`,
  `"lcs"`, `"lcp"`, `"chi2"`, `"softdtw"`, `"linearpairwise"` (sequence
  metrics); `"hamming"`, `"l2entity"`, `"combinedentity"` (entity metrics);
  `"aggregation"` (trajectory metric); `"pam"`, `"clara"`, `"hierarchical"`
  (clusterers); `"direct"`, `"feature"`, `"position"`, `"query"` (T0
  setters); `"timeline"`, `"spanplot"`, `"barplot"`, `"distribution"`
  (visualizations).
- Settings are passed as R named arguments, mapped to the Settings dataclass
  fields of the component (same names, snake case already in TanaT).
- Column arguments are shortened in R: `id`, `time`, `start`, `end`
  (TanaT: `id_column`, `time_column`, `start_column`, `end_column`).

## S3 classes

| R class | Wraps | Main methods |
|---|---|---|
| `tanat_pool` (+ `tanat_event_pool`, `tanat_interval_pool`, `tanat_state_pool`) | `EventSequencePool`, `IntervalSequencePool`, `StateSequencePool` | `print`, `format`, `length`, `names` (ids), `[[` (one sequence), `as.data.frame` (temporal data), `tt_static()`, `tt_copy()` |
| `tanat_trajectory_pool` | `TrajectoryPool` | same, plus `$` / `[[` by sequence alias |
| `tanat_sequence`, `tanat_trajectory` | one `Sequence`, one `Trajectory` | `print`, `length`, `as.data.frame` |
| `tanat_entity_metric`, `tanat_metric` | entity, sequence and trajectory metrics | `print` (shows settings) |
| `tanat_clustering` | a fitted clusterer | `print`, `as.factor`, `tt_medoids()` |

Every class keeps its Python object in a field (`x$py`), reachable for
advanced users and documented as unstable.

## Functions (first slice)

Proposed signatures, to approve at the hold points:

```r
# Pools (TASK-004)
tt_events(data, id, time, static = NULL, name = NULL)
tt_intervals(data, id, start, end, static = NULL, name = NULL)
tt_states(data, id, start, end, static = NULL, name = NULL)
tt_cast(pool, ...)                      # tt_cast(pool, status = "categorical")
tt_copy(pool)
tt_static(pool)                         # static data as data.frame
tt_workspace(path = NULL)               # get / set the TanaT workspace

# Metrics and distances (TASK-005)
tt_entity_metric(name, ...)             # tt_entity_metric("hamming", entity_feature = "status")
tt_metric(name, entity_metric = NULL, ...)  # tt_metric("edit", entity_metric = h, normalize = TRUE)
tt_dist(pool, metric, lazy = FALSE)     # R `dist` labelled with ids
tt_cross_dist(pool, other, metric)      # R matrix, rows = pool ids, cols = other ids
tt_list(family)                         # registry names, e.g. tt_list("metric")

# Clustering (TASK-006)
tt_cluster(pool, method, k, metric, ...) # tanat_clustering; as.factor() gives labels
tt_medoids(clustering)
```

Later waves (signatures written at their hold points): `tt_trajectories()`,
criteria and filtering (`tt_filter()` with criterion constructors), zeroing
(`tt_t0()`), simulation (`tt_simulate_*()`, `tt_dataset()` for the dataset
accessors `mvad`, `mooc_events`, `mimic4`, `sentinel_health`),
visualization (`tt_plot()`), TraMineR conversions (`as_tanat()`,
`as_stslist()`).

## Data input

- An R `data.frame` (or tibble, data.table) is converted by reticulate to a
  pandas DataFrame, then passed to the TanaT shortcut. Data is copied once,
  into the TanaT store; the R object can then be removed.
- A **file path** (parquet or CSV) is read on the Python side with polars
  (`pl$scan_parquet()`, `pl$scan_csv()`) and passed as a LazyFrame, so large
  inputs never go through R memory.
- An Arrow route (R `nanoarrow` or `arrow` to `pyarrow`) is evaluated in
  `evaluation.md`; adopted only if it is clearly faster than the pandas route
  for large inputs.

## Type conversions

To verify and complete in TASK-004 (round-trip tests for each row):

| R type | Python / polars type expected | Points to check |
|---|---|---|
| `character` | `pl.String` | `NA` becomes null |
| `factor` | `pl.Categorical`? or String | whether TanaT keeps categories or needs `tt_cast(..., "categorical")`; level order |
| `integer` | `pl.Int32` / `Int64` | `NA_integer_`; `bit64::integer64` |
| `double` | `pl.Float64` | `NA` vs `NaN` |
| `logical` | `pl.Boolean` | `NA` |
| `Date` | `pl.Date` or `Datetime` | conversion path through pandas |
| `POSIXct` | `pl.Datetime` with time zone | `tzone` attribute kept or dropped; UTC vs local |
| `difftime` | `pl.Duration` | units |

Cast targets in `tt_cast()` are given as strings (`"categorical"`,
`"string"`, `"integer"`, `"float"`, `"datetime"`, `"date"`) and mapped to
polars dtypes.

## Mutability

Proposed (decision at the TASK-004 hold point):

- R functions that change a pool in TanaT (`tt_cast`, `tt_cluster` which
  adds labels to the static data, in-place filters) **change it in place**,
  as TanaT does, and **return the pool invisibly** so calls chain with `|>`.
- `tt_copy()` gives an independent pool (TanaT `copy()`).
- Every such function says so in its documentation (`@section Side effects`).
- Alternative kept for the decision: copy by default, with an
  `inplace = FALSE` argument, closer to R habits but with a store copy per
  call.

## Distances

- `tt_dist()` returns an R `dist` object (lower triangle, doubles) with
  `Labels` set to the sequence ids, and the attribute `method` set to the
  metric name. It plugs into `hclust`, `cluster::pam`, WeightedCluster.
- `lazy = TRUE` returns a `tanat_dist` object that keeps the Python
  `DistanceMatrix` (possibly memory-mapped) and converts on `as.dist()` /
  `as.matrix()`, for large n (n = 20 000 is about 1.6 GB as an R `dist`).
- Conversion uses `DistanceMatrix.to_numpy()` and `ids`.

## Errors, warnings, output

- An internal helper wraps every Python call. A Python exception becomes an R
  error of class `c("tanat_error", "error", "condition")`, with the Python
  exception type and message, without the full traceback (available with
  `reticulate::py_last_error()`).
- Python `UserWarning`s become R warnings.
- Option `tanatr.verbose` (default `FALSE`): when `FALSE`, TanaT progress
  output is silenced (through TanaT's `verbose` arguments where they exist,
  otherwise by capturing Python stdout / stderr).
- The PyPI version check warning is silenced (see `main.md`, "Known issues").

## Python environment

- `.onLoad` declares `reticulate::py_require("tanat>=0.10.4")` and imports
  TanaT modules with `delay_load = TRUE`: loading the package does not start
  Python; the first call does.
- Minimum reticulate version: the first that supports NumPy 2 (set by
  TASK-002).
- `tt_python_info()` reports the Python, TanaT, numpy, polars versions and
  the workspace path, for bug reports.
- The TanaT workspace defaults to a per-session temporary folder unless the
  user sets one with `tt_workspace()` or the option `tanatr.workspace`.
  Proposed; to confirm, since pools stored in a temporary workspace do not
  survive the session.

## Plots

- First version: `tt_plot(pool, type = "timeline", ...)` calls the TanaT
  visualization builder, saves the matplotlib figure to a PNG file and shows
  it in the R graphics device (or returns the file path in knitr).
- ggplot2 versions of the main plots (timeline, distribution) are a later
  option, built from data returned by TanaT (open question in `main.md`).

## Open questions

- Default workspace: temporary per session, or `~/.tanat` as in Python.
- Whether `tt_cast()` should accept R type names (`"factor"`) in addition to
  TanaT ones.
- Whether `[[` on a pool should return an R `data.frame` directly instead of
  a `tanat_sequence`.
