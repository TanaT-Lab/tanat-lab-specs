# Specification: graph representations and export formats

> Design space of the sub-project. Only the entries marked **implemented**
> exist in the code; the others are **proposed**: each must get its own
> detailed spec (like `graph_model.md`, `cypher_export.md`) and go through
> "Signatures First" before implementation.

## Objective

One objective of tanat-graphs is to offer a **wide range of alternatives to
represent pools as graphs**, so that users can pick the representation that
fits their downstream task, and compare representations. Two use cases drive
the choices:

| Use case | Needs | Typical targets |
|---|---|---|
| **Machine learning** | Fixed node / edge types, numeric features, one graph per individual (graph classification) or one large graph (node / link prediction), interchange formats read by graph ML libraries. | GraphML, PyTorch Geometric / DGL, edge lists |
| **Reasoning** | Standard vocabularies with formal semantics, explicit or rule-derivable temporal relations, interoperability with knowledge graphs and ontologies. | RDF (Turtle, N-Triples) with OWL-Time, rules (SWRL, Datalog) |
| Querying / exploration (current) | Rich properties, typed temporal values, a query language. | Neo4j (Cypher) |

## Two independent axes

A representation is a **graph model** (which nodes and edges are built from
the pool) serialized in a **format** (how it is written). The two axes stay
independent:

- **builders** turn a pool into an in-memory graph following the encoding of
  `graph_model.md` ("Graph encoding": `labels` / `properties` on nodes,
  `type` / `properties` on edges);
- **exporters** only depend on that encoding, never on TanaT, so any model can
  be written in any format the model's content allows.

## Graph models

| Id | Model | Status | Notes |
|---|---|---|---|
| M1 | **Entity graph with Allen edges**: Trajectory / Sequence / Entity nodes, `BELONGS_TO`, Allen relations between the entities of an individual, reduced or full. | implemented (`build_graph`) | `graph_model.md`, `allen.md`. |
| M2 | **Sequential entity graph**: entities linked by `NEXT` in time order (per sequence or per individual), no Allen edges. | proposed | Linear size; the usual input of sequence-oriented GNNs. |
| M3 | **Aggregated pool graph**: one node per entity type (e.g. feature value), edges weighted by the number of individuals or occurrences of each Allen relation between types. | proposed | One small graph for the whole pool (process-mining style); loses individuals. |
| M4 | **Time-explicit graph**: time instants as nodes, entities linked to their start / end instants. | proposed | Matches OWL-Time (`time:Instant`, `time:Interval`); relations derivable from instant order. |
| M5 | **Collection of per-individual graphs**: one graph per trajectory instead of one graph for the pool. | proposed | For graph classification; could be a view on M1 / M2 rather than a new builder. |

Variants common to several models: full vs reduced Allen edges, subset of
Allen relations, absolute vs T0-relative times, which features become node
properties.

## Formats

| Format | Target | Status | Notes |
|---|---|---|---|
| Cypher script | Neo4j 5 | implemented (`to_cypher`) | `cypher_export.md`. |
| GraphML | networkx, igraph, Gephi, ML pipelines | proposed | `networkx.write_graphml` rejects the current encoding (tuple `labels`, dict `properties`, datetimes; checked with networkx 3): needs a flattening step (labels as a string, one attribute per property, datetimes as ISO strings or numbers). |
| RDF (Turtle, N-Triples) | Reasoners, triple stores, SPARQL | proposed | Allen edges map to OWL-Time (`time:intervalBefore`, `time:intervalMeets`, `time:intervalOverlaps`, `time:intervalStarts`, `time:intervalDuring`, `time:intervalFinishes`, `time:intervalEquals`). OWL-Time defines them on proper intervals: events (points) and our tie-breaking convention (`allen.md`) need a documented mapping. Namespace and IRI scheme to define. |
| Inference rules (SWRL, Datalog) | Reasoners | proposed | The single-valued cells of the composition table, as rules, let a reasoner recover the edges removed by the reduction. |
| PyTorch Geometric `HeteroData` / DGL | Graph neural networks | proposed | Node types Trajectory / Sequence / Entity, one edge type per relation; needs numeric encoding of features (see `tanat-embs` encoders, to coordinate). |
| CSV for `neo4j-admin database import` | Large pools in Neo4j | proposed | Avoids building the whole Cypher script in memory. |

## Design rules

- Each exporter declares what it **preserves and loses** (labels, property
  types, datetimes, edge properties, reduced vs full relations) in its spec;
  the reduced graph is only lossless for consumers that can apply Allen
  composition.
- Builders and exporters with a common base class use the `Registrable` mixin
  of `tanat-utils` (constitution: "Mandatory Reuse"), so a format or model can
  be selected by name.
- Exporters that need a third-party library (e.g. `rdflib`, `torch_geometric`)
  live in their own module under `tanat_graphs/export/`, with the dependency
  as an optional extra (e.g. `tanat-graphs[rdf]`); the package `__init__` does
  not import them, so imports stay at the top of each module (constitution:
  no lazy imports).
- Every representation is tested on the shared fixtures, with syrupy
  snapshots for the produced files.

## Open questions

- Which model / format pairs to do first, and for which concrete ML and
  reasoning experiments.
- RDF: reuse an existing ontology for care pathways in addition to OWL-Time,
  or define a small tanat-graphs vocabulary.
- How representations are compared (size, information kept, performance on a
  downstream task): a benchmark protocol, possibly a separate spec.
