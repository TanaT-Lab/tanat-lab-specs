---
subrepo: tanat-graphs
parent: TanaT Lab        # ../../main.md
status: active           # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-12-16
updated: 2026-12-16
tags: [graphs, allen-relations, temporal-reasoning, neo4j, graphml, rdf, machine-learning]
---

# tanat-graphs - sub-repo spec

> Spec of the **tanat-graphs** extension. This file places it in the
> ecosystem and records its decisions; the detailed contracts are in the
> files listed under "Specs in this folder".

## Purpose / role in the ecosystem

Extension of TanaT that turns a pool (`TrajectoryPool`, or one
`EventSequencePool` / `IntervalSequencePool` / `StateSequencePool`) into a
**property graph**: one node per trajectory, sequence and entity, linked by
membership edges and by the **Allen relations** between the entities of a same
individual. The graph is a `networkx.MultiDiGraph` and can be exported to
**Neo4j** as a Cypher script. Other graph models and formats are planned
(`representations.md`).

## Goal

Represent pools as graphs for two families of downstream uses:
**machine learning** (e.g. GraphML, graph neural networks) and **reasoning**
(e.g. RDF, rules), besides querying in a graph database (Neo4j, current).

- Offer a **wide range of alternative graph representations** (graph models
  x export formats), so users can choose, and compare, the one that fits
  their task (`representations.md`).
- Represent every pairwise temporal relation between the entities of an
  individual, events included (as degenerate intervals).
- Keep graphs small with a **lossless** reduction: an edge that can be
  inferred from the others by Allen's composition is not stored.
- Hand the graph to graph tools without re-implementing TanaT's data model
  there.

## Scope

- **In scope:**
  - Allen's interval algebra extended to points, its composition table, the
    lossless reduction and its inverse (algebraic closure): `allen.md`;
  - graph models built from pools; today the entity graph with Allen edges:
    `graph_model.md`; others proposed in `representations.md`;
  - exporters from the graph to files; today Cypher for Neo4j 5
    (`cypher_export.md`); GraphML, RDF, rules, graph ML library formats
    proposed (`representations.md`);
  - a demo notebook (`notebooks/graph_from_trajectories.ipynb`).
- **Out of scope:**
  - the data model, stores, criteria, zeroing, metrics (`tanat`);
  - training models on the exported graphs, and feature embeddings
    (`tanat-embs`);
  - running reasoners, triple stores or a Neo4j server.

## Interfaces with other sub-repos

- **Depends on** `tanat` (`tanat>=0.10.4`, PyPI) through its **public API**
  only: `TrajectoryPool`, `EventSequencePool`, `IntervalSequencePool`,
  `StateSequencePool`, and on pools: `settings` (`id_column`, `time_column`,
  `start_column`, `end_column`, `entity_features`), `unique_ids`,
  `temporal_data()`, `static_data()`, `sequence_pools`.
  A change of these in `tanat` must be reflected here.
- **Should depend on** `tanat-utils` (`Registrable` for builders and
  exporters, as required by the constitution); not yet the case.
- Other runtime dependencies: `networkx>=3.2`, `numpy`, `pandas`, `polars`.
  Format-specific libraries (e.g. `rdflib`, `torch_geometric`) will be
  optional extras.
- **Consumed by:** no other sub-repo yet. A graph ML export would need
  numeric feature encodings: to coordinate with the `tanat-embs` encoders.
- **Relation to `tanat`:** whether tanat-graphs stays an independent repo or
  is merged into the core library will be studied later. Until then, it only
  uses TanaT's public API, so that both options stay open.

## Code location

[TanaT-Lab/tanat-graphs](https://github.com/TanaT-Lab/tanat-graphs).
Package `tanat_graphs` under `src/`, tests under `tests/`, packaging with
hatchling + hatch-vcs (version from git tags).

## Public API

Exported by `tanat_graphs/__init__.py`:

| Name | Module | Role | Spec |
|---|---|---|---|
| `build_graph(pool, *, allen=True, reduce=True, name=None)` | `builder.py` | Pool to `networkx.MultiDiGraph` | `graph_model.md` |
| `to_cypher(graph, path=None, *, batch_size=1000)` | `export/cypher.py` | Graph to Cypher script | `cypher_export.md` |
| `Relation` | `allen.py` | The 13 Allen relations (`IntEnum`) | `allen.md` |
| `classify(s1, e1, s2, e2)` | `allen.py` | Relation of one interval w.r.t. another | `allen.md` |
| `compose(r1, r2)` | `allen.py` | Composition table lookup | `allen.md` |
| `allen_edges(starts, ends, *, reduce=True, max_entities=5000)` | `allen.py` | (Reduced) relation edges of a set of intervals | `allen.md` |
| `recover_relations(n, edges)` | `allen.py` | Full relation matrix from reduced edges | `allen.md` |

Typical use:

```python
from tanat_graphs import build_graph, to_cypher

graph = build_graph(trajectory_pool)   # networkx.MultiDiGraph
to_cypher(graph, "graph.cypher")       # cypher-shell -u neo4j -f graph.cypher
```

## Current state (2026-12-16)

First working version (commit "Neo4j export", 2026-11-12): Allen algebra with
points, lossless reduction, `build_graph` for trajectory and sequence pools,
Cypher export, demo notebook, pytest suite (`test_allen.py`,
`test_builder.py`, `test_cypher.py`, `test_environment.py`). No release tag
yet (version falls back to `0.0.0`).

## Decisions and why

| Topic | Decision | Why |
|---|---|---|
| Graph container | `networkx.MultiDiGraph`; nodes carry `labels` (tuple) + `properties` (dict), edges carry `type` (also the multigraph key) + `properties`. | Mirrors the property-graph model of Neo4j, so exporters are generic; a multigraph allows `BELONGS_TO` and an Allen edge between the same nodes. |
| Node keys | Stable strings: `traj:<id>`, `seq:<pool>:<id>`, `ent:<pool>:<id>:<k>`. | Readable, deterministic, unique across pools; reused as `uid` in Neo4j. |
| Events | Degenerate intervals `[t, t]`. | One algebra for the three sequence types, so events and intervals of a trajectory can be related (e.g. an act `DURING` a prescription). |
| Point ambiguities | Fixed priority `EQUALS > STARTS > FINISHES > DURING > MEETS > OVERLAPS > BEFORE` (and converses). | With points, several Allen relations can hold at once; one deterministic choice is needed. A point at the start of an interval STARTS it, at its end FINISHES it. |
| Composition table | Generated by brute force from `classify` on a 6-value grid, not copied from the textbook. | The textbook table is wrong with points under the convention above; brute force makes every inference sound by construction. |
| Edge orientation | Only the 7 forward relations are stored (`BEFORE`, `MEETS`, `OVERLAPS`, `STARTS`, `DURING`, `FINISHES`, `EQUALS`); converses are read by reversing the edge. | Half the edge types, one edge per pair. |
| Allen edges scope | Between entities of the **same individual** only, across all its sequences. | Relations between individuals carry no meaning in calendar time and would be quadratic in the pool size. |
| Reduction | On by default (`reduce=True`), lossless, not guaranteed minimal. | Full graphs have n(n-1)/2 edges per individual; the reduced graph keeps local edges (a chain of BEFOREs becomes its Hasse diagram) and loses no information. |
| Sequence pool input | Accepted: no trajectory node, static features go to the sequence nodes. | Lets users graph a single pool without building a trajectory pool. |
| Missing values | Dropped from node properties (`None`, `NaN`, `NaT`). | Neo4j has no null property; absence is the graph equivalent. |
| Neo4j export | A Cypher script (constraints + batched `UNWIND ... CREATE`), no driver dependency. | Runs with `cypher-shell -f`; no server needed to build or test; batching is much faster than one statement per element. |
| Time values in Neo4j | Naive datetimes become `localdatetime`, aware ones `datetime`, dates `date`, timedeltas `duration`. | Keeps temporal types queryable with Cypher temporal functions. |

## Development rules

- Lab-wide conventions apply (`../../conventions.md`).
- **The TanaT constitution applies in full** (`../tanat/constitution.md`),
  with the code review rules (`../tanat/review.md`) and the test strategy
  (`../tanat/testing.md`). In particular:
  - Google-style docstrings with a one-line first sentence, `Examples::` on
    non-obvious public functions, strict typing in signatures (Python 3.10+
    unions), no types in `Args`;
  - imports at the top of the file, PEP 8 order, no lazy imports;
  - no em dashes anywhere (code, docstrings, specs);
  - reuse of `tanat-utils` mixins (`Registrable`, `Cachable`,
    `CachableSettings`) where they fit;
  - **"Signatures First"** for every new feature: plan, then a skeleton with
    signatures, types and docstrings only, then a hold point for interface
    approval, then the implementation;
  - functional tests with pytest and syrupy snapshots for complex outputs
    (graphs, exported files).
- The data model and store rules of the constitution are respected by
  construction: tanat-graphs only reads pools through their public API and
  never writes to a store.
- Tests: pytest, functional. Every test runs in a temporary TanaT workspace
  (`tanat.set_workspace` in an autouse fixture of `tests/conftest.py`), never
  in `~/.tanat`. Shared fixtures: `event_pool`, `interval_pool`,
  `state_pool`, `trajectory_pool` (two individuals `p1`, `p2`, datetime
  dates, static features `sex`, `age`).
- Losslessness is tested by property: random sets of intervals and points,
  `recover_relations(allen_edges(...)) == relation_matrix(...)`.
- Formatting: black, line length 100; lint: pylint.

## Known issues / gaps

- **Sequence-level static features are dropped** when the input is a
  `TrajectoryPool`: only the trajectory static features are written (on
  `Trajectory` nodes). See `graph_model.md`.
- **Querying a reduced graph** needs care: removed edges are implicit, so a
  pattern `(a)-[:DURING]->(c)` only matches explicit edges. Workarounds:
  paths (`[:BEFORE|MEETS*]`), comparison of `start` / `end` properties, or
  `reduce=False`. Documented in the notebook, not in the API docs.
- **Cost:** the relation matrix is O(n^2) in memory per individual and the
  reduction is O(n^3) in the worst case; `allen_edges` only warns above
  `max_entities` (5000). `recover_relations` is a test/validation tool, not
  meant for large n.
- **Neo4j property types:** feature values must be storable by Neo4j
  (scalars, homogeneous lists). A dict or mixed list would produce a script
  that fails at load time; `to_cypher` does not check it.
- **Script is not idempotent:** it uses `CREATE`; loading it twice in the same
  database fails on the uniqueness constraints. Load into an empty database.
- **Constitution violations in the current code** (to fix, see "Next"):
  - docstrings are NumPy style (`Parameters` / `Returns` sections), not
    Google style; no `Examples::` blocks;
  - untyped signatures: `classify`, `relation_matrix`, `allen_edges` and
    `recover_relations` inputs, `_literal`, `_batches`, `_orient`,
    `_to_numeric`;
  - no syrupy snapshots: the Cypher export is checked with a hand-written
    golden string, graphs with manual assertions;
  - `tanat-utils` mixins not used (no registry of builders / exporters).
- **GraphML through networkx fails on the current encoding** (tuple labels,
  dict properties, datetimes are rejected by `write_graphml`): see
  `representations.md`.

## Next (backlog, to prioritize)

1. Bring the current code in line with the constitution (Google docstrings,
   typing, syrupy snapshots); no behavior change.
2. Architecture for several representations: base classes for builders and
   exporters with `Registrable`, optional extras for format libraries
   (`representations.md`, "Design rules").
3. Choose the first proposed model / format pairs (ML and reasoning) and
   write their detailed specs before any code.
4. Put sequence-level static features on `Sequence` nodes in trajectory mode,
   as in sequence-pool mode.
5. Querying helpers for reduced graphs (Cypher snippets, or materializing the
   closure for a subset of relation types).

## Decisions on the project

| Topic | Decision | Date |
|---|---|---|
| Rules | The TanaT constitution applies in full (with `review.md` and `testing.md`). | 2026-12-16 |
| Release | No PyPI release at this stage; installation from the repo only. | 2026-12-16 |
| Repo strategy | Independent repo vs merge into `tanat`: to be studied later. Meanwhile, public TanaT API only. | 2026-12-16 |
| Use cases | Exports for machine learning (e.g. GraphML) and for reasoning (e.g. RDF); a wide range of alternative representations is an objective. | 2026-12-16 |

## Open questions

- Which ML and reasoning experiments come first; they decide the order of
  the proposed representations (`representations.md`).
- Repo strategy (independent vs merged into `tanat`), when the API is stable.
- Whether `tanat-demo` should show tanat-graphs once it is released.

## Specs in this folder

- `representations.md` - design space: graph models x export formats, ML and reasoning use cases
- `graph_model.md` - graph schema and `build_graph` contract
- `allen.md` - Allen algebra with points, composition, lossless reduction
- `cypher_export.md` - `to_cypher` contract (Neo4j 5)
- `README.md` - task board (agents-kit specs `N-M-<slug>.md` in this folder)

## Referenced specs

- `../../main.md` - global spec
- `../../architecture.md` - dependencies between sub-repos
- `../tanat/constitution.md` - TanaT rules (apply in full)
- `../tanat/review.md` - code review rules (apply)
- `../tanat/testing.md` - test strategy (applies, with this repo's fixtures)
