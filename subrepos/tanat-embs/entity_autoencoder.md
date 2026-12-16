# Specification: Entity Autoencoder

## Overview

A self-supervised entity encoder trained by reconstruction, built on the
`EntityEncoder` abstraction defined in `encoders.md`. It consumes
items straight from `EntityDataset` (`src/tanat_embs/datasets/entity_dataset.py`):
`'features'` `(*, F)` and, optionally, `'static'` `(*, S)`. It learns a
fixed-size embedding by reconstructing `'features'` from it. `'temporal'`
is accepted (to satisfy the `EntityEncoder.forward` signature) but is not
used at this stage.

All classes live in `src/tanat_embs/models/`:

| Class | Role | File |
|---|---|---|
| `EntityEncoder` | Abstract base (see `encoders.md`) | `entity_encoder.py` |
| `MLPEntityEncoder` | Learned encoder: MLP over features (+ optional static) | `entity_models.py` |
| `MLPEntityDecoder` | Reconstructs features from an embedding | `entity_models.py` |
| `EntityAutoencoder` | Composes an encoder + decoder for training | `entity_models.py` |

---

## `EntityEncoder` (abstract)

Unchanged from `encoders.md`: see that document for the full
constructor/`forward`/`freeze`/`unfreeze`/properties contract. It now lives
in `src/tanat_embs/models/entity_encoder.py`.

---

## `MLPEntityEncoder`

A learned `EntityEncoder`: features (optionally concatenated with static
context) pass through an MLP to produce the embedding.

```python
MLPEntityEncoder(config: dict)
```

| Config key | Type | Default | Description |
|---|---|---|---|
| `'feature_dim'` | `int` | required | Input feature width `F` (base class). |
| `'embedding_dim'` | `int` | required | Output embedding width `E` (base class). |
| `'static_dim'` | `int` | `0` | Width of the static context `S`. `0` = no static conditioning; `static` is then accepted but ignored, even if passed. `> 0` = `static` is required and concatenated to `features` before the MLP. |
| `'hidden_dims'` | `list[int]` | `[128]` | Hidden layer widths. |
| `'activation'` | `'relu'`\|`'tanh'`\|`'gelu'` | `'relu'` | Activation after each hidden layer. |
| `'dropout'` | `float` | `0.0` | Dropout applied after each hidden activation. |

**Architecture**: `Linear(F + S, hidden_dims[0])` → activation → \[dropout\]
→ ... → `Linear(hidden_dims[-1], E)`. No activation on the output layer.

**`forward(features, temporal, static=None) -> Tensor (*, E)`**: `temporal`
is accepted and ignored. Raises `ValueError` if `static_dim > 0` and
`static is None`.

---

## `MLPEntityDecoder`

A plain `nn.Module`, not part of the `EntityEncoder` family, since
decoders are training-time-only components discarded after training.

```python
MLPEntityDecoder(config: dict)
```

| Config key | Type | Default | Description |
|---|---|---|---|
| `'embedding_dim'` | `int` | required | Input embedding width `E`. |
| `'feature_dim'` | `int` | required | Output (reconstructed) feature width `F`. |
| `'hidden_dims'` | `list[int]` | `[128]` | Hidden layer widths. |
| `'activation'` | `'relu'`\|`'tanh'`\|`'gelu'` | `'relu'` | Activation after each hidden layer. |
| `'dropout'` | `float` | `0.0` | Dropout applied after each hidden activation. |

**`forward(embedding) -> Tensor (*, F)`**: reconstructs entity features
only. Static features, if used by the encoder, are never a reconstruction
target (see Design Decisions below).

---

## `EntityAutoencoder`

Composes an `EntityEncoder` and a decoder for self-supervised training.

```python
EntityAutoencoder(encoder: EntityEncoder, decoder: nn.Module)
```

No config dict: direct composition of two already-configured modules
(no factory, per `encoders.md`'s "No factory" decision).

**`forward(features, temporal, static=None) -> dict`**:

```python
{
    'embedding':      Tensor (*, E),  # encoder(features, temporal, static)
    'reconstruction': Tensor (*, F),  # decoder(embedding)
}
```

After training, `.encoder` can be kept as a standalone embedding model and
`.decoder` discarded, following the train-then-discard pattern documented in
`encoders.md`'s self-supervised training example.

---

## Design Decisions

### Static is conditioning-only

`static_dim > 0` lets `MLPEntityEncoder` use static context to inform the
embedding, but `MLPEntityDecoder` only ever reconstructs `features`. This
mirrors `encoders.md`'s usage example 1 (reconstruction target is
`batch['features']`) and keeps the reconstruction objective well-defined
regardless of how many static columns are configured.

### Decoder is not an `EntityEncoder`

`MLPEntityDecoder` is a plain `nn.Module`. It has no notion of a "feature
dimension to embed" (it goes the other direction), so it does not belong
to the `EntityEncoder` family and does not need `freeze`/`unfreeze`.

### `temporal` is accepted but unused

`MLPEntityEncoder.forward` keeps the full `EntityEncoder` signature
(`features, temporal, static=None`) for interface compatibility with the
rest of the `EntityEncoder`/`SequenceEncoder` family, even though the
current architecture ignores `temporal`. A future encoder could use it
without changing the call sites in `EntityAutoencoder`.

---

## Usage Example

```python
import torch
import torch.nn.functional as F
from torch.utils.data import DataLoader

from tanat_embs.datasets import EntityDataset
from tanat_embs.models import MLPEntityEncoder, MLPEntityDecoder, EntityAutoencoder

# --- Dataset: no label_feature, self-supervised ---
dataset = EntityDataset(pool, features=['heart_rate', 'spo2'], static_features=['age'])
loader = DataLoader(dataset, batch_size=64, shuffle=True)

# --- Build encoder + decoder + autoencoder ---
encoder = MLPEntityEncoder({
    'feature_dim': 2, 'embedding_dim': 16, 'static_dim': 1, 'hidden_dims': [64],
})
decoder = MLPEntityDecoder({'embedding_dim': 16, 'feature_dim': 2, 'hidden_dims': [64]})
autoencoder = EntityAutoencoder(encoder, decoder)
optimizer = torch.optim.Adam(autoencoder.parameters())

# --- Train ---
autoencoder.train()
for batch in loader:
    out = autoencoder(batch['features'], batch['temporal'], batch.get('static'))
    loss = F.mse_loss(out['reconstruction'], batch['features'])
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

# --- Discard the decoder; keep the encoder for embedding new entities ---
encoder.eval()
with torch.no_grad():
    for batch in DataLoader(dataset, batch_size=64, shuffle=False):
        embeddings = encoder(batch['features'], batch['temporal'], batch.get('static'))
```

See `notebooks/entity_autoencoder_example.ipynb` for a full walkthrough,
including a train/held-out split and encoding held-out entities with the
trained model.

---

## File Layout

```
src/tanat_embs/
    models/
        __init__.py          # exports public classes
        entity_encoder.py    # EntityEncoder (abstract)
        entity_models.py     # MLPEntityEncoder, MLPEntityDecoder, EntityAutoencoder
```
