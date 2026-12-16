# Specification: Sequence Encoder Modules

## Overview

Implementation of the `SequenceEncoder` family designed in `encoders.md`,
plus `IdentityEntityEncoder`. A `SequenceEncoder` maps a variable-length
sequence (as returned by `SequenceDataset` / `collate_sequences`) to a
single fixed-size embedding, reusing an `EntityEncoder` (frozen or trained
jointly) to embed each event first.

All classes live in `src/tanat_embs/models/`:

| Class | Role | File |
|---|---|---|
| `EntityEncoder` | Abstract base (see `encoders.md`) | `entity_encoder.py` |
| `IdentityEntityEncoder` | Trivial entity encoder: returns features unchanged | `entity_encoder.py` |
| `SequenceEncoder` | Abstract base for sequence-level encoders | `sequence_encoder.py` |
| `RNNSequenceEncoder` | Sequence encoder: entity embeddings → RNN → pooled output | `sequence_encoder.py` |
| `PoolingSequenceEncoder` | Sequence encoder: entity embeddings → masked pooling, no RNN | `sequence_encoder.py` |

---

## `IdentityEntityEncoder`

```python
IdentityEntityEncoder(config: dict)
```

| Config key | Type | Description |
|---|---|---|
| `'feature_dim'` | `int` | Input/output feature dimension. |

`embedding_dim` is set equal to `feature_dim` automatically: do not pass an
`'embedding_dim'` key. `forward(features, temporal, static=None) -> features`:
`temporal` and `static` are accepted but ignored.

**`is_frozen`**: since `IdentityEntityEncoder` has no parameters, `is_frozen`
is `True` by vacuous truth (`all()` over an empty iterable). This is
intentional, not a bug: an encoder with nothing to freeze is trivially
"frozen". `freeze()`/`unfreeze()` remain no-ops.

**Use case**: baseline, debugging, and as the entity encoder when a
`SequenceEncoder` should operate directly on raw features.

---

## `SequenceEncoder` (abstract)

```python
SequenceEncoder(entity_encoder: EntityEncoder, config: dict)
```

| Config key | Type | Description |
|---|---|---|
| `'embedding_dim'` | `int` | Output sequence embedding width `D` (base class). |

`entity_encoder` is stored as a plain attribute (`self.entity_encoder = ...`),
which registers it as an `nn.Module` submodule, so its parameters
appear in `sequence_encoder.parameters()`. This is what makes the separated
training schema from `encoders.md` work: filtering on `requires_grad`
after `entity_encoder.freeze()` excludes exactly the entity encoder's
parameters.

### Abstract interface

```python
@abstractmethod
def forward(
    self,
    features: Tensor,          # (B, T, F)
    temporal: Tensor,          # (B, T) for event  or  (B, T, 2) for interval/state
    mask:     Tensor,          # (B, T): bool, True = valid position
    static:   Tensor | None = None,  # (B, S)
) -> Tensor:                   # (B, D)
    ...
```

### `encode_entities` (concrete helper, not abstract)

```python
def encode_entities(self, features, temporal, static=None) -> Tensor: ...  # (B, T, E)
```

Implements steps 1 to 3 of the pipeline described in `encoders.md`, shared
by every subclass:

1. Flatten `features (B,T,F)` → `(B·T, F)` and `temporal` → `(B·T,)` or
   `(B·T, 2)` depending on `temporal.dim()`.
2. If `static` is provided, broadcast `(B,S)` → `(B,T,S)` → `(B·T,S)` before
   flattening; otherwise pass `None` through unchanged.
3. Call `self.entity_encoder(features_flat, temporal_flat, static_flat)` →
   `(B·T, E)`, reshape back to `(B, T, E)`.

Subclasses call `encode_entities` at the start of `forward` and implement
only the aggregation step (step 4 of the pipeline).

### Properties

| Property | Type | Description |
|---|---|---|
| `embedding_dim` | `int` | `config['embedding_dim']`. |
| `entity_encoder` | `EntityEncoder` | The inner per-event encoder. |

---

## `RNNSequenceEncoder`

```python
RNNSequenceEncoder(entity_encoder: EntityEncoder, config: dict)
```

| Config key | Type | Default | Description |
|---|---|---|---|
| `'embedding_dim'` | `int` | required | Hidden (and output) dimension `D`. |
| `'rnn_type'` | `'gru'` \| `'lstm'` \| `'rnn'` | `'gru'` | RNN cell type. |
| `'num_layers'` | `int` | `1` | Number of stacked RNN layers. |
| `'dropout'` | `float` | `0.0` | Dropout between layers (ignored if `num_layers == 1`). |
| `'bidirectional'` | `bool` | `False` | If `True`, `embedding_dim` must be even; hidden size per direction is `embedding_dim // 2`. |
| `'pooling'` | `'last'` \| `'mean'` | `'last'` | Reduction over the time dimension. |

**Forward pipeline**:
1. `encode_entities(features, temporal, static)` → `(B, T, E)`.
2. `lengths = mask.sum(dim=1)`; pack with
   `pack_padded_sequence(..., lengths.clamp(min=1), enforce_sorted=False)`.
   Clamping avoids a `pack_padded_sequence` error on zero-length sequences
   (see *Zero-length sequences* below).
3. Run the RNN over the packed sequence.
4. Pool:
   - `'last'`: use the RNN's own final hidden state `h_n` (for `LSTM`, the
     `(h_n, c_n)` tuple's `h_n`), not a manual gather on the unpacked output.
     Because the input was packed, `h_n` already reflects each sequence's true
     last valid step regardless of padding. Bidirectional: concatenate the
     last layer's forward and backward states.
   - `'mean'`: unpack with `pad_packed_sequence`, then average over positions
     where `mask` is `True`, dividing by `lengths.clamp(min=1)`.
5. Zero out rows whose original `lengths == 0` (see below).

**Input to RNN**: entity embeddings `(B, T, E)` where `E = entity_encoder.embedding_dim`.
**Output**: `(B, D)`.

### Zero-length sequences

`pack_padded_sequence` raises if any length is `0`. `RNNSequenceEncoder`
clamps lengths to `1` for packing only (so the RNN processes one padding
step for such rows), then multiplies the pooled output by
`(lengths > 0)` before returning: a zero-length sequence therefore always
produces an all-zero embedding, without special-casing the RNN call itself.

---

## `PoolingSequenceEncoder`

A sequence encoder with no learnable parameters of its own: a baseline
against `RNNSequenceEncoder`. All learning happens in the wrapped
`entity_encoder`.

```python
PoolingSequenceEncoder(entity_encoder: EntityEncoder, config: dict)
```

| Config key | Type | Default | Description |
|---|---|---|---|
| `'embedding_dim'` | `int` | `entity_encoder.embedding_dim` | Optional; if provided it **must** equal `entity_encoder.embedding_dim`, since pooling does not change the embedding width. Raises `ValueError` otherwise. |
| `'pooling'` | `'mean'` \| `'max'` \| `'sum'` | `'mean'` | Reduction over the time dimension. |

**Forward**: `encode_entities` → `(B, T, E)`, then masked reduction over `T`:
- `'sum'`: `(features * mask).sum(dim=1)`.
- `'mean'`: same, divided by `lengths.clamp(min=1)`.
- `'max'`: masked positions filled with `-inf` before `amax`; rows with
  `lengths == 0` are zeroed afterwards (an all-`-inf` row would otherwise
  produce `-inf`, not `0`).

**Output**: `(B, E)`.

---

## Training Schemas

Unchanged from `encoders.md`: both `RNNSequenceEncoder` and
`PoolingSequenceEncoder` follow the same separated/joint schemas, since both
register `entity_encoder` as a submodule.

### Separated training

```python
entity_encoder.freeze()
seq_encoder = RNNSequenceEncoder(entity_encoder, config)
optimizer = torch.optim.Adam(
    filter(lambda p: p.requires_grad, seq_encoder.parameters())
)
```

### Joint training

```python
entity_encoder.unfreeze()  # default state
seq_encoder = RNNSequenceEncoder(entity_encoder, config)
optimizer = torch.optim.Adam(seq_encoder.parameters())
```

---

## Classification head and label convention

There is no `SequenceClassifier` or `MLPHead` class: a prediction head is a
plain `nn.Linear` (or any `nn.Module`) assembled by the caller alongside the
sequence encoder, mirroring how `MLPEntityDecoder` is *not* wired into
`EntityEncoder`. This keeps `SequenceEncoder` reusable across regression,
binary, and multi-class heads without a task-specific abstraction.

`SequenceDataset`'s `'label'` is always a `float32` scalar: shape `()` per
item, `(B,)` once batched (see "Tensor dtypes" in `torch_datasets.md`). Casting to the right shape/dtype for
the loss is the caller's responsibility:

```python
emb = seq_encoder(batch['features'], batch['temporal'], batch['mask'], batch.get('static'))

# Binary classification
head = nn.Linear(seq_encoder.embedding_dim, 1)
loss = F.binary_cross_entropy_with_logits(head(emb).squeeze(-1), batch['label'])

# Multi-class classification (C classes)
head = nn.Linear(seq_encoder.embedding_dim, C)
loss = F.cross_entropy(head(emb), batch['label'].long())

# Regression
head = nn.Linear(seq_encoder.embedding_dim, 1)
loss = F.mse_loss(head(emb).squeeze(-1), batch['label'])
```

---

## Usage Example

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader

from tanat_embs.datasets import SequenceDataset, collate_sequences
from tanat_embs.models import MLPEntityEncoder, RNNSequenceEncoder

# --- Dataset: label is a static feature ---
train_dataset = SequenceDataset(
    train_pool,
    features=['heart_rate', 'spo2'],
    static_features=['age'],
    label_feature='readmission',
)
train_loader = DataLoader(
    train_dataset, batch_size=32, shuffle=True, collate_fn=collate_sequences
)

# --- Build entity encoder + sequence encoder + head ---
entity_encoder = MLPEntityEncoder({'feature_dim': 2, 'embedding_dim': 16, 'static_dim': 1})
seq_encoder = RNNSequenceEncoder(entity_encoder, {
    'embedding_dim': 32, 'rnn_type': 'gru', 'num_layers': 1, 'pooling': 'last',
})
head = nn.Linear(seq_encoder.embedding_dim, 1)

optimizer = torch.optim.Adam(
    list(seq_encoder.parameters()) + list(head.parameters())
)

# --- Joint training loop ---
seq_encoder.train()
head.train()
for batch in train_loader:
    emb = seq_encoder(
        batch['features'], batch['temporal'], batch['mask'], batch.get('static')
    )
    loss = F.binary_cross_entropy_with_logits(head(emb).squeeze(-1), batch['label'])
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

See `notebooks/sequence_classification_example.ipynb` for a full walkthrough,
including a train/held-out split, joint vs. separated training, and a
`PoolingSequenceEncoder` baseline comparison.

---

## Design Decisions

### `encode_entities` is concrete, not abstract

Every `SequenceEncoder` subclass needs the same flatten/embed/reshape steps;
only the aggregation over time differs. Making `encode_entities` a concrete
method on the base class avoids duplicating that logic in
`RNNSequenceEncoder` and `PoolingSequenceEncoder`, while `forward` stays
abstract so subclasses fully control the aggregation and the final `(B, D)`
shape.

### `pooling='last'` uses the RNN's own `h_n`

An alternative would be to unpack the RNN output and `gather` the row at
index `length - 1` per sequence. Using `h_n` directly is simpler and
equivalent by construction: `pack_padded_sequence` with `enforce_sorted=False`
guarantees `h_n` is each sequence's true last hidden state, already
excluding padded steps.

### No classifier/head class

See *Classification head and label convention* above. It mirrors the decision
already made for `MLPEntityDecoder` in `entity_autoencoder.md` (a
training-time-only component is a plain `nn.Module`, not part of the encoder
family).

### `PoolingSequenceEncoder`'s `embedding_dim` is derived, not chosen

Unlike `RNNSequenceEncoder`, pooling cannot change the embedding width, so
allowing an independent `'embedding_dim'` config value would let it silently
disagree with `entity_encoder.embedding_dim`. Requiring them to match (or
omitting the key) makes the constraint explicit at construction time instead
of failing later with a shape mismatch.

### Zero-length sequences produce a zero embedding

Rather than rejecting empty sequences, both encoders return an all-zero
embedding for `mask.sum(dim=1) == 0` rows, keeping shapes/batch composition
stable when a batch happens to include one (see *Zero-length sequences*
above and `PoolingSequenceEncoder`'s `'max'` handling).

---

## File Layout

```
src/tanat_embs/
    models/
        __init__.py          # exports public classes
        entity_encoder.py    # EntityEncoder (abstract), IdentityEntityEncoder
        entity_models.py     # MLPEntityEncoder, MLPEntityDecoder, EntityAutoencoder
        sequence_encoder.py  # SequenceEncoder (abstract), RNNSequenceEncoder,
                              # PoolingSequenceEncoder
```
