# Specification: feasibility and efficiency evaluation

> Protocol of wave 5 (`tasks/README.md`). It turns the exploration into a
> decision: **go** (maintain and release the package), **go with changes**
> (e.g. requests to TanaT first), or **no-go** (document why and stop).
> Benchmarks also run earlier as smoke checks (TASK-002), but only the wave 5
> report counts for the decision.

## Questions

1. **Feasibility:** can an R user run TanaT's main workflows from R, with an
   idiomatic API, a simple installation and faithful conversions?
2. **Wrapper cost:** how much do calls, conversions and data transfer add to
   the same work done in Python?
3. **Value against TraMineR:** on the distances both libraries compute, is
   TanaT called from R faster, as fast, or slower, and does it scale further?
4. **Usability:** what blocks an experienced TraMineR user?

## Feasibility

| Check | Method | Pass |
|---|---|---|
| Tutorial coverage | Port two TanaT tutorials to R vignettes (proposed: `building_pools` and the MOOC tutorial). | Both run end to end from R, with no `reticulate` call in the vignette code. |
| API reach | Count the public TanaT functions and registry entries reachable from R (`tt_list()` vs Python `list_registered()`). | Every registry entry reachable; the main workflow functions wrapped by hand. |
| Type fidelity | Round-trip tests for each row of `r_api.md` "Type conversions". | All pass, or the loss is documented and warned. |
| Installation | Fresh machine or container with R and no Python: `install.packages()` then the first call. | Works without manual Python steps; time and download size recorded. |
| R CMD check | On Linux, macOS, Windows (CI). | No errors or warnings. |

## Efficiency benchmarks

Tool: the `bench` package (R) and `timeit` / `time.perf_counter` (Python).
Report median and spread over at least 5 runs, peak memory (R `bench`
memory, Python `tracemalloc` or `/usr/bin/time -v`), machine, versions.

### B1. Wrapper overhead

Same operations from R (through tanat-r) and from Python: build a pool, cast,
`compute_matrix` (warm), clustering, conversion of results.
Sizes: n = 1 000, 5 000 sequences.
**Target:** less than 5 % overhead on operations longer than 1 s.

### B2. Data transfer

Inputs from 10^4 to 10^7 entities, three routes to build the same pool:

1. R `data.frame` through reticulate (pandas);
2. Arrow (`nanoarrow` or `arrow` to `pyarrow`), if supported;
3. a parquet file path read by polars on the Python side.

Outputs: `dist` conversion time and memory for n = 1 000 to 20 000, and the
`lazy = TRUE` alternative.

### B3. Cold start

Time from `library()` to the first result in a new R session, split into
Python start, `import tanat` (with and without network, since the PyPI check
runs there), and the numba JIT of the first metric call. Repeated with
`cache=True` if TanaT adopts it.

### B4. Against TraMineR

Metric pairs, checked for equality before timing (same values, or a
documented, explained difference):

| TanaT (from R) | TraMineR | Note |
|---|---|---|
| `edit` with `hamming` entity metric | `seqdist(method = "OM")`, constant substitution cost, indel 1 | identical in the 2026-11-20 spike |
| `lcs` | `seqdist(method = "LCS")` | to check |
| `lcp` | `seqdist(method = "LCP")` | to check |
| `linearpairwise` with `hamming` | `seqdist(method = "HAM")` | to check; equal lengths only |
| `dtw` | none in TraMineR | report TanaT only |

Rules:

- **Unique sequences only.** TraMineR computes identical sequences once;
  datasets made by repeating sequences favor it unfairly (the spike's error).
  Generate distinct sequences, report the number of unique sequences, and add
  a second dataset with realistic duplication (e.g. `mvad`, available in both
  libraries) as a separate line.
- Sizes: n = 1 000, 5 000, 10 000, 20 000, with sequence lengths of about 10
  and 50.
- Warm runs for TanaT (cold start reported in B3), single-threaded and
  multi-threaded runs reported separately (numba `parallel=True` kernels).
- Peak memory for both.

## Usability

- One or two TraMineR users reproduce a typical analysis (state sequences,
  OM distances, PAM clustering, cluster plots) with tanat-r, from the
  vignettes only.
- Record where they get stuck, questions asked, time to finish, and their
  opinion on the mutability policy and on the plots.

## Go / no-go criteria

| Criterion | Go if |
|---|---|
| Tutorials | Both vignettes run unchanged from R. |
| Installation | One `install.packages()` and no manual Python step on a clean machine. |
| Overhead (B1) | Less than 5 % on operations longer than 1 s. |
| Value (B4) | TanaT is faster than TraMineR on at least the `edit` / OM pair for n >= 5 000, **or** offers analyses TraMineR lacks (interval and event sequences, trajectories, DTW) that the user test confirms as useful. |
| Usability | No blocking issue left open after the user test. |

A failed criterion with an identified fix outside tanat-r (e.g. a TanaT
request) gives **go with changes**.

## Deliverables

- `bench/` scripts in the tanat-r repo, runnable with one command.
- A benchmark report (results, machine, versions, interpretation) in the
  tanat-r repo, summarized in `main.md` ("Current state").
- The go / no-go decision, recorded in `main.md` ("Decisions on the
  project") and in `../../architecture.md` if it changes the ecosystem.
