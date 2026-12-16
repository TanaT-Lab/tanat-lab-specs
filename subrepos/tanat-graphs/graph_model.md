# Specification: graph model and `build_graph`

## Overview

`build_graph` converts a TanaT pool into a property graph stored in a
`networkx.MultiDiGraph`. It lives in `src/tanat_graphs/builder.py`.

```python
from tanat_graphs import build_graph

graph = build_graph(trajectory_pool)              # reduced Allen edges
full = build_graph(trajectory_pool, reduce=False) # every pair linked
plain = build_graph(trajectory_pool, allen=False) # membership edges only
g = build_graph(event_pool, name="acts")          # a single sequence pool
```

## Signature

```python
build_graph(
    pool: TrajectoryPool | SequencePool,
    *,
    allen: bool = True,
    reduce: bool = True,
    name: str | None = None,
) -> nx.MultiDiGraph
```

| Parameter | Description |
|---|---|
| `pool` | A `TrajectoryPool`, or one `EventSequencePool`, `IntervalSequencePool` or `StateSequencePool`. Anything else raises `TypeError`. |
| `allen` | Add Allen relation edges between the entities of each individual. `False`: membership edges only. |
| `reduce` | Drop the Allen edges that can be inferred from the others (lossless, see `allen.md`). Ignored when `allen=False`. |
| `name` | Pool name used for a single sequence pool. `None`: its kind (`"event"`, `"interval"` or `"state"`). Ignored for a `TrajectoryPool` (the names of `pool.sequence_pools` are used). |

## Graph encoding

Every node has two attributes:

- `labels`: tuple of label strings, the first one is the **primary label**;
- `properties`: dict of plain Python values (numpy scalars converted with
  `.item()`; `None`, `NaN`, `NaT` dropped).

Every edge has two attributes:

- `type`: the relationship type, also used as the multigraph key
  (`graph.has_edge(u, v, key="BEFORE")`);
- `properties`: dict (empty for all edges produced today).

Exporters rely only on these four attributes (see `cypher_export.md`).

## Nodes

| Node | Key | `labels` | `properties` |
|---|---|---|---|
| Trajectory | `traj:<id>` | `("Trajectory",)` | `id` + the trajectory static features |
| Sequence | `seq:<pool>:<id>` | `("Sequence",)` | `id`, `pool` (pool name), `kind` (`event` / `interval` / `state`) + static features in sequence-pool mode |
| Entity | `ent:<pool>:<id>:<k>` | `("Entity", "Event" \| "Interval" \| "State")` | entity features + `start`, `end`, `index` |

- `<id>` is the individual id (value of `settings.id_column`), `<pool>` the
  pool name, `<k>` the rank of the entity within its sequence, in the order of
  `pool.temporal_data()` (0-based; also stored as `index`).
- Entity features: `settings.entity_features` minus the id and temporal
  columns.
- `start` / `end`: original time values (datetime or timestep). For an event,
  `start == end == time`.
- **Trajectory mode:** one `Trajectory` node per id of `pool.unique_ids`, one
  `Sequence` node per (sequence pool, id). Sequence-level static features are
  **not** written (known gap, see `main.md`).
- **Sequence-pool mode:** no `Trajectory` node; the static features of the
  pool go to the `Sequence` nodes.

## Edges

| Edge | From | To | When |
|---|---|---|---|
| `BELONGS_TO` | Sequence | Trajectory | Trajectory mode, for each sequence. The target is `traj:<id>`: sequence ids are the trajectory ids. |
| `BELONGS_TO` | Entity | Sequence | Always, for each entity. |
| `BEFORE`, `MEETS`, `OVERLAPS`, `STARTS`, `DURING`, `FINISHES`, `EQUALS` | Entity | Entity | `allen=True`, between two entities of the same individual. |

Allen edges:

- are computed per individual over **all** its entities, all sequence pools
  together, so they can link entities of different sequences;
- in sequence-pool mode, the individual is the sequence;
- are oriented so that the relation is a forward one: `(a)-[:DURING]->(b)`
  means a is during b; an `EQUALS` edge goes from the entity listed first to
  the one listed second;
- compare time values as numbers: datetimes as nanoseconds since epoch,
  timesteps as `float64`. All sequences of a trajectory must therefore use the
  same time representation (TanaT already requires it).
- with `reduce=True`, the set of edges of an individual is the output of
  `allen_edges(starts, ends, reduce=True)` on its entities: every relation
  between two entities of the individual can be recovered by algebraic
  closure (`recover_relations`).

## Invariants (tested)

- Node counts: one `Trajectory` per individual, one `Sequence` per (pool,
  individual), one `Entity` per row of `temporal_data()` of each pool.
- Each `Sequence` has exactly one outgoing `BELONGS_TO` in trajectory mode,
  each `Entity` exactly one; a `Trajectory` has none.
- Allen edges only link entities of the same individual and only use the 7
  forward types.
- `reduce=False` gives n(n-1)/2 Allen edges for an individual with n
  entities; `reduce=True` gives at most that, and loses no relation.
- Consecutive states of a state sequence are linked by `MEETS`; a chain of
  events at distinct times gives `BEFORE` edges between consecutive events
  only.

## Example

Trajectory `p1` with events `A` (01-01), `B` (01-05), `A` (01-10) and a drug
`X` from 01-01 to 01-04:

```
(ent:events:p1:0 {event: A})-[:STARTS]->(ent:drugs:p1:0 {drug: X})
(ent:events:p1:0)-[:BEFORE]->(ent:events:p1:1 {event: B})
(ent:drugs:p1:0)-[:BEFORE]->(ent:events:p1:1)
(ent:events:p1:1)-[:BEFORE]->(ent:events:p1:2 {event: A})
```

Without reduction there are 6 Allen edges; the reduction drops the two edges
to the last `A` (`ent:events:p1:0` and `ent:drugs:p1:0` BEFORE
`ent:events:p1:2`), inferred through `B`. It keeps
`ent:events:p1:0 BEFORE ent:events:p1:1`, although it follows from `STARTS`
then `BEFORE`: this pair has the same span as `X`-`B` and is processed first
(lower index), so it cannot be inferred yet. The reduction is lossless, not
minimal (see `allen.md`).
