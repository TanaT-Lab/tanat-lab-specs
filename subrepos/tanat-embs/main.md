---
subrepo: tanat-embs
parent: TanaT Lab        # ../../main.md
status: draft            # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-10-26
updated: 2026-12-16
tags: [embeddings, deep-learning, pytorch, representation-learning, wip]
---

# tanat-embs - sub-repo spec

> Spec of the **tanat-embs** extension. This file places it in the ecosystem
> and records its decisions; the detailed contracts are in the files listed
> under "Specs in this folder".

## Purpose / role in the ecosystem

Bridge between TanaT pools and **PyTorch**: turns a `SequencePool` (event,
interval or state) into PyTorch datasets, encodes its categorical features as
numeric vectors, and provides encoder modules that learn **embeddings** of
entities and of whole sequences (self-supervised or supervised).

## Goal

Build vector representations (embeddings) of the entities and sequences of a
TanaT `SequencePool`, usable for downstream learning tasks (classification,
regression, clustering) and reusable on new pools.

- Feed TanaT data to standard PyTorch training loops (`Dataset`,
  `DataLoader`, `collate_fn`) without re-implementing TanaT's data model.
- Make every preprocessing step explicit and reversible (categorical
  encoding, temporal encoding, NaN handling).
- Offer a small family of encoders (entity level, sequence level) with a
  common interface, so that architectures can be compared.

`TrajectoryPool` inputs are planned, not supported yet (see "Next").

## Scope

- **In scope:**
  - PyTorch datasets over a `SequencePool` / `Sequence`: `EntityDataset`
    (one item per entity), `SequenceDataset` (one item per sequence), collate
    functions (`torch_datasets.md`);
  - categorical encoding and decoding of pool features: `CategoricalEncoder`,
    `CategoricalDecoder` (`torch_datasets.md`);
  - encoder modules: `EntityEncoder` and `SequenceEncoder` families, their
    training schemas (`encoders.md`), the entity autoencoder
    (`entity_autoencoder.md`), RNN and pooling sequence encoders
    (`sequence_encoder.md`);
  - example notebooks (`notebooks/`).
- **Out of scope:**
  - the data model, stores, criteria, zeroing, metrics (`tanat`);
  - graph representations of pools (`tanat-graphs`);
  - synthetic datasets (`tanat-synthea`);
  - pretrained model hubs, hyperparameter search, experiment tracking.

## Interfaces with other sub-repos

- **Depends on** `tanat` (`tanat>=0.10.3`, PyPI; written `TanaT>=0.10.3` in
  `pyproject.toml`), not pinned. Used API: `SequencePool`, `Sequence`, and on
  pools / sequences: `metadata` (`entity_features`, `static_features`,
  `feature_info()`, `time_index.is_datetime`), `settings` (`id_column`,
  `get_time_columns()`), `unique_ids`, `temporal_data()`, `static_data()`,
  `t0_data()`, `t0`. Some of these are imported from internal modules
  (see "Known issues"). A change of these in `tanat` must be reflected here.
- **Depends on** `tanat-utils` (imported directly for
  `check_latest_version`, only installed through `tanat`). **Should** use its
  `Registrable` mixin for the encoder families, as required by the
  constitution; not yet the case.
- Other runtime dependencies: `torch`, `polars`, `scikit-learn`, `numpy`.
- **Consumed by:** no other sub-repo yet. `tanat-graphs` notes that a graph ML
  export needs numeric feature encodings, to coordinate with
  `CategoricalEncoder` and the encoders of this repo.

## Code location

[TanaT-Lab/tanat-embs](https://github.com/TanaT-Lab/tanat-embs) (local
sibling: `../TanaT-embs`). Package `tanat_embs` under `src/`
(`datasets/`, `models/`), tests under `tests/`, notebooks under `notebooks/`,
packaging with hatchling + hatch-vcs (version from git tags).

## Public API

| Name | Module | Role | Spec |
|---|---|---|---|
| `EntityDataset` | `datasets/entity_dataset.py` | One item per entity row | `torch_datasets.md` |
| `SequenceDataset` | `datasets/sequence_dataset.py` | One item per sequence, optional padding | `torch_datasets.md` |
| `collate_sequences`, `collate_sequences_as_lists` | `datasets/sequence_dataset.py` | `collate_fn` for variable-length sequences | `torch_datasets.md` |
| `CategoricalEncoder`, `CategoricalDecoder` | `datasets/encoding.py` | Categorical columns to numeric vectors, and back | `torch_datasets.md` |
| `EntityEncoder`, `IdentityEntityEncoder` | `models/entity_encoder.py` | Abstract entity encoder, identity baseline | `encoders.md`, `sequence_encoder.md` |
| `MLPEntityEncoder`, `MLPEntityDecoder`, `EntityAutoencoder` | `models/entity_models.py` | Self-supervised entity embedding | `entity_autoencoder.md` |
| `SequenceEncoder`, `RNNSequenceEncoder`, `PoolingSequenceEncoder` | `models/sequence_encoder.py` | Sequence embedding | `encoders.md`, `sequence_encoder.md` |

## Current state (2026-12-16)

Datasets, categorical encoding and the encoder modules listed above are
implemented and tested (`tests/datasets/`, `tests/models/`); last code commit
2026-07-31, tags `v0.1.0` and `v0.1.1`. Three notebooks:
`example_encoding_tanat.ipynb`, `entity_autoencoder_example.ipynb`,
`sequence_classification_example.ipynb`. The code predates the adoption of the
TanaT constitution and does not comply with it yet (see "Known issues").

## Decisions and why

| Topic | Decision | Why |
|---|---|---|
| Data collection | Eager, at construction; no reference to the pool is kept. | Item access is O(1) and independent of the store; later changes of the pool are not reflected (documented). |
| Feature types | Datasets accept only numeric features (`Int*`, `Float*`, `Boolean`, fixed-size `Array(numeric, N)`); anything else raises `ValueError` suggesting `CategoricalEncoder`. | Encoding is an explicit, fitted, reversible step, not a hidden choice of the dataset. |
| Categorical encoding | `CategoricalEncoder` (sklearn-style `fit` / `__call__`), fitted once on the training pool and reused, never re-fitted, on new pools. | Same mapping at train and inference time; `CategoricalDecoder` reverses it. |
| Tensor dtypes | Every value tensor (`temporal`, `features`, `static`, `label`) is `float32`; `mask` is `bool`; `length` is `int` per item and `long` once batched. | One dtype for models; casting for a given loss is the caller's job. |
| Labels | A label is a scalar `float32` (`()` per item, `(B,)` per batch). `SequenceDataset` labels are static features only. | One convention for all heads (binary, multi-class via `.long()`, regression). |
| NaN | `fill_value=float('nan')` (default) raises on any NaN; a number fills silently. Padding is always 0. | Data quality issues are surfaced instead of propagated into training. |
| Temporal encoding | `'absolute'` (Unix seconds or raw timestep) or `'delay'` (signed offset from T0, seconds for datetimes). | Models get numbers; delay makes sequences aligned on T0 comparable. |
| Encoder construction | One `config: dict` per module; no factory. | Configs can be logged and serialized; to revisit against the constitution (`Registrable`), see "Open questions". |
| Static features in the autoencoder | Conditioning only, never a reconstruction target. | Keeps the reconstruction objective well defined. |
| Heads and decoders | Plain `nn.Module`s assembled by the caller, not part of the encoder families. | Encoders stay reusable across tasks. |
| Empty sequences | Produce an all-zero embedding. | Stable shapes in batches. |

## Decisions on the project

| Topic | Decision | Date |
|---|---|---|
| Rules | The TanaT constitution applies in full (with `review.md` and `testing.md`). | 2026-12-16 |
| Naming | The entity-level dataset is `EntityDataset` (no more `EventDataset`). | 2026-12-16 |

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
  - functional tests with pytest and syrupy snapshots for complex outputs.
- The data model and store rules of the constitution are respected by
  construction: tanat-embs only reads pools and never writes to a store
  (`CategoricalEncoder` returns a new pool).
- Tests: pytest, functional. The session-scoped autouse fixture `workspace`
  (`tests/conftest.py`) isolates the TanaT store in a temporary directory,
  never in `~/.tanat_workspace`. Data in `tests/data/` (`datetime/`,
  `timestep/`, `static/`).
- Formatting: black, line length 100; lint: pylint.

## Known issues / gaps

- **Constitution violations in the current code** (to fix, see "Next"):
  - em dashes in docstrings and comments (15 lines in `src/`);
  - no `Examples::` blocks on public classes (`collate_*` use `Usage::`);
  - loose typing: `config: dict`, `batch: list[dict]`, `-> dict`;
  - `tanat-utils` mixins not used (no registry of encoders);
  - no syrupy snapshots.
- **Leftovers of the old name `EventDataset`**: module docstrings of
  `entity_dataset.py` and `_utils.py`, and the error message of
  `SequenceDataset` for an entity `label_feature`.
- **Internal TanaT imports**: `tanat.zeroing.base._T0` (private),
  `tanat.sequence.base.*`, `tanat.metadata.*`. Fragile across TanaT releases.
- **Undeclared dependency**: `tanat_utils` is imported in
  `tanat_embs/__init__.py` but not listed in `pyproject.toml`.
- **Vector labels**: an `Array` entity feature used as label passes
  validation, then only its first value is kept. The spec requires a scalar
  label (`torch_datasets.md`); the code does not reject it yet.
- **Precision of absolute datetimes**: Unix seconds in `float32` have a
  resolution of about 2 minutes for current dates. Prefer
  `temporal_encoding='delay'` for datetime pools.

## Next (backlog, to prioritize)

1. Bring the current code in line with the constitution (Google docstrings
   with `Examples::`, typing, no em dashes, syrupy snapshots); no behavior
   change. Remove the `EventDataset` leftovers.
2. Reject non-scalar labels at construction.
3. Declare `tanat-utils` in `pyproject.toml`; replace internal TanaT imports
   by public API where it exists, otherwise request it in `tanat`.
4. Decide on `Registrable` for the encoder families (see "Open questions").
5. `TrajectoryDataset` over a `TrajectoryPool` (detailed spec first).

## Open questions

- `Registrable` registry of encoders (constitution) vs the "No factory"
  decision of `encoders.md`.
- `encoders.md` (design) and `sequence_encoder.md` (as implemented) both
  describe `IdentityEntityEncoder` and `RNNSequenceEncoder`: which one is
  authoritative, or merge them.
- Coordination with `tanat-graphs` for numeric encodings in graph ML exports.
- PyPI release of `tanat-embs`.

## Specs in this folder

- `torch_datasets.md` - PyTorch datasets, collate functions, categorical encoding
- `encoders.md` - design of the entity and sequence encoder families, training schemas
- `entity_autoencoder.md` - self-supervised entity encoder (MLP autoencoder)
- `sequence_encoder.md` - sequence encoders as implemented (RNN, pooling)
- `tasks/README.md` - task board

## Referenced specs

- `../../main.md` - global spec
- `../../architecture.md` - dependencies between sub-repos
- `../tanat/constitution.md` - TanaT rules (apply in full)
- `../tanat/review.md` - code review rules (apply)
- `../tanat/testing.md` - test strategy (applies, with this repo's fixtures)
