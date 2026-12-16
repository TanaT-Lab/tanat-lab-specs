# Specification: Entity and Sequence Encoder Modules

> This document is the design/conception spec for the encoder family. For the
> as-implemented details of the `SequenceEncoder` family (exact config keys,
> pooling/packing behavior, zero-length-sequence handling, and the
> classification head convention), see `sequence_encoder.md`. The
> `EntityEncoder` family's implementation is detailed in
> `entity_autoencoder.md`.

## Overview

Two families of abstract PyTorch modules for learning representations from TanaT temporal data:

| Class | Granularity | Input | Output |
|---|---|---|---|
| `EntityEncoder` | One entity row | `(features, temporal[, static])` | embedding `(*, E)` |
| `SequenceEncoder` | One full sequence | `(features, temporal, mask[, static])` | embedding `(B, D)` |

Both families reside in `src/tanat_embs/models/`.

Each module is constructed with a `config: dict` containing all hyperparameters. This makes configs serialisable and reproducible without subclassing constructors.

---

## `EntityEncoder` (abstract)

An `EntityEncoder` maps a single entity row (its feature vector and temporal value(s), optionally conditioned on static features) to a fixed-size embedding vector.

### Constructor

```python
EntityEncoder(config: dict)
```

`config` must contain at least:

| Key | Type | Description |
|---|---|---|
| `'feature_dim'` | `int` | Dimensionality of the input feature vector `F`. |
| `'embedding_dim'` | `int` | Dimensionality of the output embedding `E`. |

Subclasses may add further keys.

### Abstract interface

```python
@abstractmethod
def forward(
    self,
    features: Tensor,          # (*, F): entity feature values
    temporal: Tensor,          # (*,) for event  or  (*, 2) for interval/state
    static:   Tensor | None = None,  # (*, S): optional static context
) -> Tensor:                   # (*, E)
    ...
```

`*` denotes any leading batch dimensions (single sample `()`, batch `(B,)`, or flattened sequence batch `(B·T,)`).

### Methods

| Method | Description |
|---|---|
| `freeze() -> None` | Sets `requires_grad_(False)` on all parameters. |
| `unfreeze() -> None` | Sets `requires_grad_(True)` on all parameters. |

### Properties

| Property | Type | Description |
|---|---|---|
| `embedding_dim` | `int` | Size of the output embedding (`config['embedding_dim']`). |
| `feature_dim` | `int` | Expected width of the input feature tensor (`config['feature_dim']`). |
| `is_frozen` | `bool` | True when all parameters have `requires_grad=False`. |

---

## `SequenceEncoder` (abstract)

A `SequenceEncoder` maps a variable-length sequence to a single fixed-size embedding. It owns an `EntityEncoder` that it applies event-by-event before aggregating the resulting sequence.

### Constructor

```python
SequenceEncoder(entity_encoder: EntityEncoder, config: dict)
```

`config` must contain at least:

| Key | Type | Description |
|---|---|---|
| `'embedding_dim'` | `int` | Dimensionality of the output sequence embedding `D`. |

### Abstract interface

```python
@abstractmethod
def forward(
    self,
    features: Tensor,          # (B, T, F)
    temporal: Tensor,          # (B, T) for event  or  (B, T, 2) for interval/state
    mask:     Tensor,          # (B, T): bool, True = valid position
    static:   Tensor | None = None,  # (B, S): optional static context
) -> Tensor:                   # (B, D)
    ...
```

### Sequence encoding pipeline (expected pattern)

1. **Flatten** temporal dimensions: reshape `features (B, T, F)` → `(B·T, F)` and `temporal (B, T, …)` → `(B·T, …)`.
2. **Apply entity encoder**: call `self.entity_encoder(features_flat, temporal_flat, static_broadcast)` → `(B·T, E)`. If static is provided and needed, broadcast it across the T dimension before flattening: `static (B, S)` → `(B·T, S)`.
3. **Reshape** back: `(B·T, E)` → `(B, T, E)`.
4. **Aggregate** the sequence using `mask` to ignore padded positions → `(B, D)`.

Subclasses are free to deviate from this pattern when the architecture demands it.

### Properties

| Property | Type | Description |
|---|---|---|
| `embedding_dim` | `int` | Size of the output embedding (`config['embedding_dim']`). |
| `entity_encoder` | `EntityEncoder` | The inner encoder for individual events. |

---

## Concrete Implementations

### `IdentityEntityEncoder`

The trivial entity encoder: returns the input features unchanged.

```python
IdentityEntityEncoder(config: dict)
```

| Config key | Type | Description |
|---|---|---|
| `'feature_dim'` | `int` | Input/output feature dimension. |

`embedding_dim` is automatically set equal to `feature_dim`. `temporal` and `static` inputs are accepted but **ignored**.

**Output**: `features` as-is, shape `(*, F)`.

**Use case**: baseline, debugging, and as the entity encoder when the sequence encoder should operate directly on raw features.

---

### `RNNSequenceEncoder`

A sequence encoder that processes events with the supplied `entity_encoder` and then runs an RNN to produce a fixed-size sequence embedding.

```python
RNNSequenceEncoder(entity_encoder: EntityEncoder, config: dict)
```

| Config key | Type | Default | Description |
|---|---|---|---|
| `'embedding_dim'` | `int` | required | Hidden (and output) dimension `D`. |
| `'rnn_type'` | `'gru'` \| `'lstm'` \| `'rnn'` | `'gru'` | RNN cell type. |
| `'num_layers'` | `int` | `1` | Number of stacked RNN layers. |
| `'dropout'` | `float` | `0.0` | Dropout applied between layers (`num_layers > 1`). |
| `'bidirectional'` | `bool` | `False` | If True, `embedding_dim` must be even; output is the concatenation of forward and backward final states, each of size `embedding_dim // 2`. |
| `'pooling'` | `'last'` \| `'mean'` | `'last'` | How to reduce the RNN output sequence to a single vector. `'last'` picks the last valid hidden state; `'mean'` averages over valid positions (respecting `mask`). |

**Forward pipeline**:
1. Flatten and apply `entity_encoder` → `(B, T, E)` where `E = entity_encoder.embedding_dim`.
2. Pack the sequence using `mask` (via `torch.nn.utils.rnn.pack_padded_sequence`) to avoid computing over padding.
3. Run the RNN.
4. Unpack and apply pooling strategy → `(B, D)`.

**Input to RNN**: entity embeddings of shape `(B, T, E)`.  
**Output**: `(B, D)` where `D = config['embedding_dim']`.

---

## Training Schemas

### Separated training

The entity encoder is trained first (or loaded from a checkpoint) and then frozen before the sequence encoder is trained.

```python
# Freeze the entity encoder
entity_encoder.freeze()

# Only sequence encoder parameters receive gradients
seq_encoder = RNNSequenceEncoder(entity_encoder, config)
optimizer = torch.optim.Adam(
    filter(lambda p: p.requires_grad, seq_encoder.parameters())
)
```

`entity_encoder.freeze()` sets `requires_grad=False` on all its parameters. Because `entity_encoder` is a submodule of `seq_encoder`, its parameters are included in `seq_encoder.parameters()`; the filter above ensures the optimiser only updates the RNN parameters.

### Joint training

Both the entity encoder and sequence encoder are trained end-to-end.

```python
entity_encoder.unfreeze()  # ensure gradients flow (default state)
seq_encoder = RNNSequenceEncoder(entity_encoder, config)
optimizer = torch.optim.Adam(seq_encoder.parameters())
```

---

## Usage Examples

The examples below assume the following imports:

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader

from tanat_embs.datasets import (
    EntityDataset, SequenceDataset,
    collate_sequences, CategoricalEncoder,
)
from tanat_embs.models import (
    IdentityEntityEncoder,
    RNNSequenceEncoder,
)
```

Categorical columns must be pre-encoded before constructing any dataset. The same fitted encoder is reused on new pools, never re-fitted:

```python
cat_enc = CategoricalEncoder(encoder='label', drop_original=True)
encoded_pool = cat_enc.fit_transform(pool)  # fit on training pool
```

### 1. Self-supervised training of an entity encoder

Entity encoders do not require a label. They are trained with self-supervised objectives, for example an autoencoder that reconstructs the input features from the embedding. The prediction head (decoder) is used only during training and discarded afterwards.

```python
# --- Dataset: no label_feature ---
entity_dataset = EntityDataset(
    pool=encoded_pool,
    features=['heart_rate', 'spo2'],    # F = 2, must be numeric
    static_features=[],                 # static not used for entity training
)
entity_loader = DataLoader(entity_dataset, batch_size=64, shuffle=True)

# --- Encoder + reconstruction decoder ---
entity_config = {'feature_dim': 2, 'embedding_dim': 16}
entity_encoder = IdentityEntityEncoder(entity_config)
# Replace IdentityEntityEncoder with a learned encoder (e.g. MLP-based)
# for a non-trivial self-supervised embedding.

decoder = nn.Linear(entity_encoder.embedding_dim, entity_config['feature_dim'])
optimizer = torch.optim.Adam(
    list(entity_encoder.parameters()) + list(decoder.parameters())
)

# --- Self-supervised training loop (autoencoder objective) ---
entity_encoder.train()
decoder.train()
for batch in entity_loader:
    # batch shapes: features (B, F), temporal (B,)
    emb = entity_encoder(batch['features'], batch['temporal'])  # (B, E)
    reconstruction = decoder(emb)                               # (B, F)
    loss = nn.functional.mse_loss(reconstruction, batch['features'])
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

# Decoder is discarded after training; entity_encoder is kept.
```

### 2. Training a sequence encoder: joint schema

The label is a static feature of the pool: every sequence has a single scalar target (e.g. a patient outcome, a membership group). `SequenceDataset` pulls it from the static features via `label_feature`.

```python
# --- Dataset: label comes from a static feature ---
seq_dataset = SequenceDataset(
    pool=encoded_pool,
    features=['heart_rate', 'spo2'],    # F = 2
    static_features=['age'],            # S = 1  (label excluded automatically)
    label_feature='readmission',        # static feature used as sequence label
)
seq_loader = DataLoader(
    seq_dataset, batch_size=32, shuffle=True, collate_fn=collate_sequences
)

# --- Build sequence encoder + prediction head ---
seq_config = {
    'embedding_dim': 64,
    'rnn_type': 'gru',
    'num_layers': 2,
    'dropout': 0.1,
    'bidirectional': False,
    'pooling': 'last',
}
seq_encoder = RNNSequenceEncoder(entity_encoder, seq_config)
head = nn.Linear(seq_encoder.embedding_dim, 1)

optimizer = torch.optim.Adam(
    list(seq_encoder.parameters()) + list(head.parameters())
)
loss_fn = nn.BCEWithLogitsLoss()

# --- Joint training loop ---
seq_encoder.train()
head.train()
for batch in seq_loader:
    # batch shapes (from collate_sequences):
    #   features  (B, T, F),  temporal (B, T),  mask (B, T)
    #   static    (B, S),     label    (B,)
    emb = seq_encoder(
        batch['features'],
        batch['temporal'],
        batch['mask'],
        batch.get('static'),
    )                                   # (B, D)
    loss = loss_fn(head(emb).squeeze(-1), batch['label'])
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

### 3. Training a sequence encoder: separated schema

The entity encoder is pre-trained (as in example 1) and then frozen. Only the RNN parameters are updated.

```python
entity_encoder.freeze()

seq_encoder = RNNSequenceEncoder(entity_encoder, seq_config)
head = nn.Linear(seq_encoder.embedding_dim, 1)

optimizer = torch.optim.Adam(
    list(filter(lambda p: p.requires_grad, seq_encoder.parameters()))
    + list(head.parameters())
)

seq_encoder.train()
head.train()
for batch in seq_loader:
    emb = seq_encoder(
        batch['features'], batch['temporal'], batch['mask'], batch.get('static')
    )
    loss = loss_fn(head(emb).squeeze(-1), batch['label'])
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

### 4. Applying a trained sequence encoder to a new pool

The new pool must expose the same feature columns as the training pool. The fitted `cat_enc` is applied (not re-fitted). No `label_feature` is needed for inference.

```python
# --- Prepare new pool with the training encoder ---
new_encoded_pool = cat_enc(new_pool)    # transform only, do not re-fit

new_dataset = SequenceDataset(
    pool=new_encoded_pool,
    features=['heart_rate', 'spo2'],
    static_features=['age'],
    # label_feature omitted: inference only
)
new_loader = DataLoader(
    new_dataset, batch_size=64, shuffle=False, collate_fn=collate_sequences
)

# --- Collect embeddings ---
seq_encoder.eval()
all_ids = []
all_embeddings = []

with torch.no_grad():
    for batch in new_loader:
        emb = seq_encoder(
            batch['features'],
            batch['temporal'],
            batch['mask'],
            batch.get('static'),
        )                               # (B, D)
        all_ids.extend(batch['id'])
        all_embeddings.append(emb.cpu())

embeddings = torch.cat(all_embeddings, dim=0)   # (N, D)
# embeddings[i] is the sequence embedding for all_ids[i]
```

---

## File Layout

```
src/tanat_embs/
    models/
        __init__.py          # exports public classes
        entity_encoder.py    # EntityEncoder (abstract) + IdentityEntityEncoder
        sequence_encoder.py  # SequenceEncoder (abstract) + RNNSequenceEncoder
```

---

## Design Decisions

### `config: dict` constructor

All hyperparameters are passed as a plain dict rather than keyword arguments. This makes configs first-class objects: they can be logged, serialised to JSON, and reproduced exactly. Each concrete class must document the keys it requires and their types.

### Static context is implementation-defined

The abstract interfaces accept `static` but impose no convention on how it is used. A concrete encoder might concatenate it to features, use it as an RNN initial hidden state, or ignore it entirely. The interface stays minimal.

### `embedding_dim` on `IdentityEntityEncoder`

Because the identity encoder outputs features unchanged, its `embedding_dim` equals `feature_dim`. The value is taken from `config['feature_dim']` and does **not** require a separate `'embedding_dim'` key.

### Masking and padding

`SequenceEncoder.forward` always receives a `mask` tensor. Implementations must use it to avoid computing over padded positions. The `SequenceDataset` with `max_len` set, or `collate_sequences`, both produce a compatible `mask`.

### No factory

Encoders are instantiated directly. If a config-driven factory becomes necessary later, it can be added as a standalone `build_entity_encoder(config)` / `build_sequence_encoder(entity_encoder, config)` function without changing the class interfaces.
