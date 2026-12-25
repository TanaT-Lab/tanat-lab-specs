# Specification: TanaT PyTorch Dataset Classes

## Overview

Two `torch.utils.data.Dataset` subclasses that wrap TanaT `SequencePool` or `Sequence` objects, enabling their use in PyTorch training pipelines.

| Class | Item granularity | Source |
|---|---|---|
| `EntityDataset` | One entity row | Any `SequencePool` or a single `Sequence` |
| `SequenceDataset` | One full sequence | Any `SequencePool` |

Both classes reside in `src/tanat_embs/datasets/` (`entity_dataset.py`, `sequence_dataset.py`).

The datasets only accept numeric features. `CategoricalEncoder` / `CategoricalDecoder` convert categorical features into numeric vector features beforehand (and back). These classes reside in `src/tanat_embs/datasets/encoding.py` (see [Categorical Encoding](#categorical-encoding-categoricalencoder--categoricaldecoder)).

### Tensor dtypes

All datasets and collate functions follow the same dtype convention:

| Key | Dtype |
|---|---|
| `'temporal'`, `'features'`, `'static'`, `'label'` | `torch.float32` |
| `'mask'` | `torch.bool` |
| `'length'` | Python `int` per item, `torch.long` once batched |
| `'id'` | Original type of the sequence ID (`int`, `str`, ...), a Python `list` once batched |

Casting to the dtype expected by a loss (e.g. `batch['label'].long()` for `cross_entropy`) is the caller's responsibility.


## `EntityDataset`

Each dataset item is a **single entity row** from the pool. The pool is flattened across all sequences: iterating the dataset visits every entity of every sequence, in pool order.

### Constructor

```python
EntityDataset(
    pool: SequencePool | Sequence,
    features: list[str] | None = None,
    static_features: list[str] | None = None,
    label_feature: str | None = None,
    fill_value: float = float('nan'),
    temporal_encoding: Literal['absolute', 'delay'] = 'absolute',
)
```

| Parameter | Description |
|---|---|
| `pool` | Any `SequencePool` (event, interval or state), or a single `Sequence`. |
| `features` | Entity feature columns to include. `None` = all entity features. `[]` raises `ValueError`. |
| `static_features` | Static feature columns to include. `None` = all static features. `[]` = no static features. |
| `label_feature` | Feature to extract as label. It is removed from `static_features` or `features` and placed under `'label'`. `None` = no label. |
| `fill_value` | Value used to replace `NaN` in numeric features. Default `float('nan')`: if any `NaN` is encountered at access time, a `ValueError` is raised instead of silently producing bad tensors. |
| `temporal_encoding` | How to encode temporal values: `'absolute'` (raw timestamp or timestep) or `'delay'` (signed delay from the sequence's T0). See [Temporal value encoding](#temporal-value-encoding). |

All selected features must be numeric. Otherwise a `ValueError` is raised at construction: it names the offending columns and suggests either selecting only numeric features or encoding the categorical ones with `CategoricalEncoder` first (see [Feature type handling](#feature-type-handling)).

`label_feature` is looked up first in the static features. In that case, every entity of a sequence gets the same label (the sequence's value). If `label_feature` is not a static feature, it is looked up in the entity features, and each entity has its own label. If it appears in neither, a `ValueError` is raised. If it appears in both, only the static feature is used.

The label must be a **scalar** numeric feature (`Int*`, `Float*`, `Boolean`); a vector feature (`Array`) is not a valid label and raises `ValueError` at construction.

### `__len__`

Returns the total number of entity rows across all sequences in the pool.

```python
len(dataset)  # == sum(len(pool[id]) for id in pool.unique_ids)
```

An internal index `[(seq_id, rank), ...]` is built at construction time to support O(1) item access.

### `__getitem__(idx: int) -> dict`

Returns a dict:

```python
{
    'temporal': Tensor,   # float32, shape ()   for event (scalar)
                          #          shape (2,) for interval/state [start, end]
    'features': Tensor,   # float32, shape (F,): entity feature values
    'static':   Tensor,   # float32, shape (S,): static feature values; absent if no static features
    'label':    Tensor,   # float32, shape ():   absent if label_feature is None
}
```

Temporal values are encoded according to `temporal_encoding` (see [Temporal value encoding](#temporal-value-encoding)).

### Usage Example

```python
from tanat_embs.datasets import EntityDataset
from torch.utils.data import DataLoader

dataset = EntityDataset(
    pool=event_pool,
    features=['heart_rate', 'blood_pressure'],
    static_features=['age', 'sex'],
    label_feature='outcome',
)

loader = DataLoader(dataset, batch_size=64, shuffle=True)

for batch in loader:
    # batch['temporal']  shape (64,)
    # batch['features']  shape (64, 2)
    # batch['static']    shape (64, 2)
    # batch['label']     shape (64,)
    ...
```


## `SequenceDataset`

Each dataset item is a **full sequence** (all entity rows for one ID). Variable-length sequences can be padded to a common length; a boolean mask then indicates valid positions.

### Constructor

```python
SequenceDataset(
    pool: SequencePool,
    features: list[str] | None = None,
    static_features: list[str] | None = None,
    label_feature: str | None = None,
    max_len: int | None = None,
    fill_value: float = float('nan'),
    temporal_encoding: Literal['absolute', 'delay'] = 'absolute',
)
```

| Parameter | Description |
|---|---|
| `pool` | Any `SequencePool` (event, interval or state). |
| `features` | Entity feature columns to include. `None` = all entity features. `[]` raises `ValueError`. |
| `static_features` | Static feature columns to include. `None` = all static features. `[]` = no static features. |
| `label_feature` | Static feature to extract as label (removed from `static_features`). `None` = no label. |
| `max_len` | If set, pad (with zeros) and truncate all sequences to exactly this length. `None` (default) = no padding; each item tensor has shape `(T,)` / `(T, *)` where `T` is the actual sequence length. |
| `fill_value` | Value used to replace `NaN` in numeric features. Default `float('nan')`: if any `NaN` is encountered at access time, a `ValueError` is raised instead of silently producing bad tensors. |
| `temporal_encoding` | How to encode temporal values: `'absolute'` (raw timestamp or timestep) or `'delay'` (signed delay from the sequence's T0). See [Temporal value encoding](#temporal-value-encoding). |

All selected features must be numeric. Otherwise a `ValueError` is raised at construction: it names the offending columns and suggests either selecting only numeric features or encoding the categorical ones with `CategoricalEncoder` first (see [Feature type handling](#feature-type-handling)).

`label_feature` can only be a scalar numeric static feature. If it is an entity feature, a `ValueError` is raised suggesting `EntityDataset` for per-entity labels; if it is not found at all, a `ValueError` is raised.

### `__len__`

Returns the number of sequences in the pool.

```python
len(dataset)  # == len(pool)
```

### `__getitem__(idx: int) -> dict`

Returns a dict whose tensor shapes depend on whether `max_len` is set:

**Without padding (`max_len=None`, default):**

```python
{
    'id':       Any,      # sequence ID value (original type: int, str, ...)
    'temporal': Tensor,   # float32, shape (T,)    for event
                          #          shape (T, 2)  for interval/state [start, end]
    'features': Tensor,   # float32, shape (T, F): entity feature values
    'static':   Tensor,   # float32, shape (S,);   absent if no static features
    'label':    Tensor,   # float32, shape ();     absent if label_feature is None
}
```

`T` is the actual length of the sequence. Use `collate_sequences` (padding) or `collate_sequences_as_lists` (heterogeneous lists) as the DataLoader `collate_fn`. See [Collate Functions](#collate-functions).

**With padding (`max_len=<int>`):**

```python
{
    'id':       Any,      # sequence ID value (original type: int, str, ...)
    'temporal': Tensor,   # float32, shape (max_len,)    for event
                          #          shape (max_len, 2)  for interval/state [start, end]
    'features': Tensor,   # float32, shape (max_len, F): entity features, zero-padded
    'mask':     Tensor,   # bool,    shape (max_len,):   True = valid position
    'length':   int,      # actual sequence length after truncation, before padding
    'static':   Tensor,   # float32, shape (S,);         absent if no static features
    'label':    Tensor,   # float32, shape ();           absent if label_feature is None
}
```

`mask` and `length` are **only present when `max_len` is set**.

**Padding rules (when `max_len` is set):**
- `features` and `temporal` are zero-padded beyond `length`.
- `mask[i] = True` for `i < length`, `False` for padded positions.
- Sequences longer than `max_len` are truncated from the end.

**Label extraction:** the label is a static feature, so it is the same scalar for the whole sequence.

### Usage Example

```python
from tanat_embs.datasets import SequenceDataset, collate_sequences
from torch.utils.data import DataLoader

# --- Without padding (default) ---
dataset = SequenceDataset(
    pool=state_pool,
    features=['severity'],
    static_features=['age'],
    label_feature='readmission',
)

loader = DataLoader(dataset, batch_size=32, shuffle=True, collate_fn=collate_sequences)

# --- With padding ---
dataset = SequenceDataset(
    pool=state_pool,
    features=['severity'],
    static_features=['age'],
    label_feature='readmission',
    max_len=64,
)

loader = DataLoader(dataset, batch_size=32, shuffle=True)

for batch in loader:
    # batch['temporal']  shape (32, 64, 2): [start, end] per step, zero-padded
    # batch['features']  shape (32, 64, 1): 1 entity feature, zero-padded
    # batch['mask']      shape (32, 64):    True where valid
    # batch['length']    shape (32,):       actual lengths (long)
    # batch['static']    shape (32, 1)
    # batch['label']     shape (32,)
    ...
```

## Collate Functions

Two ready-made `collate_fn` implementations are provided for use with `SequenceDataset`
when `max_len=None` (variable-length sequences). Both are importable from `tanat_embs.datasets`.

### `collate_sequences`

```python
collate_sequences(batch: list[dict]) -> dict
```

Pads `'temporal'` and `'features'` to the longest sequence in the batch (using
`torch.nn.utils.rnn.pad_sequence`). Adds `'mask'` and `'length'` tensors.

| Key | Type | Shape | Notes |
|---|---|---|---|
| `'id'` | `list` | `B` elements | Original sequence IDs |
| `'temporal'` | `Tensor` float32 | `(B, max_T)` or `(B, max_T, 2)` | Zero-padded |
| `'features'` | `Tensor` float32 | `(B, max_T, F)` | Zero-padded |
| `'mask'` | `Tensor` bool | `(B, max_T)` | `True` at valid positions |
| `'length'` | `Tensor` long | `(B,)` | Actual length of each sequence |
| `'static'` | `Tensor` float32 | `(B, S)` | Absent if no static features |
| `'label'` | `Tensor` float32 | `(B,)` | Absent if `label_feature=None` |

### `collate_sequences_as_lists`

```python
collate_sequences_as_lists(batch: list[dict]) -> dict
```

Returns `'temporal'` and `'features'` as plain Python lists of tensors with their
original (heterogeneous) lengths. Compatible with `torch.nn.utils.rnn.pack_sequence`
or any model that processes each sequence individually.

| Key | Type | Notes |
|---|---|---|
| `'id'` | `list` | Original sequence IDs |
| `'temporal'` | `list[Tensor]` float32 | Each tensor shape `(Ti,)` or `(Ti, 2)` |
| `'features'` | `list[Tensor]` float32 | Each tensor shape `(Ti, F)` |
| `'length'` | `Tensor` long `(B,)` | Actual length of each sequence |
| `'static'` | `Tensor` float32 `(B, S)` | Absent if no static features |
| `'label'` | `Tensor` float32 `(B,)` | Absent if `label_feature=None` |

### Usage Example

```python
from tanat_embs.datasets import SequenceDataset, collate_sequences, collate_sequences_as_lists
from torch.utils.data import DataLoader

dataset = SequenceDataset(pool=state_pool, features=['severity'], label_feature='readmission')

# Padded batches: fixed-size tensors with mask
loader = DataLoader(dataset, batch_size=32, collate_fn=collate_sequences)

# List batches: heterogeneous lengths preserved
loader = DataLoader(dataset, batch_size=32, collate_fn=collate_sequences_as_lists)
```


## Common Design Decisions

### Feature type handling

Four cases apply, determined at construction time by inspecting the pool metadata:

| Polars dtype | Behaviour |
|---|---|
| `Int*`, `Float*`, `Boolean` | Accepted; contributes **1 column** to the `features` tensor (cast to `float32`). |
| `Array(numeric, N)` (fixed size) | Accepted; contributes **N columns** (the vector is unpacked and concatenated). |
| `List(numeric)` (variable size) | **`ValueError`** at construction: use a fixed-size `Array(numeric, N)` column instead. |
| `Categorical`, `String`, `Enum`, or any other non-numeric | **`ValueError`** at construction naming the offending column(s) and suggesting `CategoricalEncoder`. |

The total feature dimension `F` is therefore the sum of the column widths of the selected features. The dataset exposes a `feature_dims` attribute that records the start and end column index of each named feature, so callers can recover individual feature slices:

```python
dataset.feature_dims
# {'heart_rate': (0, 1), 'embedding': (1, 17)}
# Each entry: (start_col_index, end_col_index)  [end exclusive]
```

Similarly, `static_feature_dims` exposes the layout of the static features, or `None` when no static feature is selected.

Categorical columns must be encoded **before** constructing the dataset, with `CategoricalEncoder`: `'label'` gives an `Int64` column (width 1), `'onehot'` an `Array(Float32, K)` column (width K). The encoder is fitted once on the training pool and then applied, without re-fitting, to any other pool. This keeps the datasets encoding-agnostic: the choice of the encoding is an explicit upstream decision.

```python
from tanat_embs.datasets import CategoricalEncoder, SequenceDataset

enc = CategoricalEncoder(columns=['icd_code'], encoder='onehot', drop_original=True)
encoded_pool = enc.fit_transform(pool)        # 'icd_code' -> 'icd_code_enc' (Array(Float32, K))
dataset = SequenceDataset(encoded_pool, features=['icd_code_enc', 'severity'])
dataset.feature_dims                          # {'icd_code_enc': (0, K), 'severity': (K, K + 1)}
```

### Temporal value encoding

The `temporal_encoding` parameter controls what the `'temporal'` tensor contains. Temporal values are converted to numbers with polars' conversion functions; datetimes and durations are expressed in **seconds** (polars time unit `'s'`). Other units may be offered later.

**`'absolute'` (default)**: raw temporal value cast to `float32`:
- `datetime` / `date`: Unix timestamp (seconds since epoch)
- `duration`: total seconds
- Numeric (`int`, `float`): as-is

Note: a `float32` Unix timestamp has a resolution of about 2 minutes for current dates. Prefer `'delay'` when finer resolution matters.

**`'delay'`**: signed delay between the entity time and the sequence's T0 (index date), cast to `float32`:
- For event sequences: `delay = event_time - T0` (scalar per entity)
- For interval/state sequences: `[start - T0, end - T0]` (2-element vector per entity)
- Positive values = after T0; negative values = before T0
- For `datetime` / `date` columns, the delay is expressed in seconds
- For numeric timestep columns, the delay is the raw numeric difference

**Error conditions for `'delay'`:**
- If `temporal_encoding='delay'` and a sequence has no T0 defined (`seq.t0 is None`), a `ValueError` is raised at `__getitem__` time, naming the sequence ID.
- At construction time, the pool is checked: if any sequence lacks a T0, a warning is emitted (not an error, as T0 may be set lazily).


### NaN handling

`NaN` values in numeric feature columns are handled according to `fill_value`:

- **`fill_value=float('nan')` (default)**: if a `NaN` is present in any feature value when building an item tensor, a `ValueError` is raised, naming the sequence ID and column. This makes data quality issues explicit rather than silently propagating `NaN` into training.
- **`fill_value=<number>`**: `NaN` values are replaced with the given constant before tensor construction (e.g. `fill_value=0.0`).

The check (and replacement) applies to entity features, static features and labels. It does **not** apply to padding positions added by `SequenceDataset`: those are always zero-filled regardless of `fill_value`.

### Null ends of states and intervals

Every state or interval must have an end. If an end is null (or a float `NaN`), both datasets raise a `ValueError` **at construction**. The message gives the end column, the number of null ends and the IDs of the sequences concerned (the first 5), and suggests `end_value`.

- The usual cause is a state pool built without `end_value`: TanaT then leaves the last end of each sequence null. Set it with `StateSequencePool.builder(end_value=...)` or `EventSequencePool.as_state(end_value=...)`. For ends read from a column (interval pools, or state pools with an `end_column`), fill the column in the source data.
- `fill_value` does not apply to ends: the error is raised whatever its value.
- The whole pool is checked, including entities that `max_len` would truncate.

This is a first step: a richer policy for states or intervals in progress is still open (see [Open Questions](#open-questions)).

### Index stability

The flat index (for `EntityDataset`) and the sequence-ID order (for `SequenceDataset`) are fixed at construction. Masks or other pool changes after construction are not reflected.
The dataset keeps neither a copy of nor a reference to the original pool: data is collected eagerly at construction.

---

## Categorical Encoding: `CategoricalEncoder` / `CategoricalDecoder`

A pair of classes that encode categorical and string columns of a pool into numeric columns (and back), making them compatible with the dataset classes. The encoder follows a sklearn-like fit/transform API; the decoder reverses the transformation.

Both classes reside in `src/tanat_embs/datasets/encoding.py`.

### `CategoricalEncoder`

#### Constructor

```python
CategoricalEncoder(
    columns: list[str] | None = None,
    encoder: Literal['onehot', 'label'] | BaseEstimator = 'onehot',
    drop_original: bool = False,
    suffix: str = '_enc',
    scope: Literal['entity', 'static', 'both'] = 'both',
)
```

| Parameter | Description |
|---|---|
| `columns` | Columns to encode. `None` = auto-detect all `Categorical`, `String` and `Enum` columns in the pool (within the selected `scope`). |
| `encoder` | Encoding strategy: `'onehot'` (sklearn `OneHotEncoder`) or `'label'` (sklearn `LabelEncoder`). A sklearn-compatible encoder instance can also be passed directly. |
| `drop_original` | If `True`, the original categorical columns are removed from the returned pool. |
| `suffix` | Suffix appended to the original column name to form the encoded column name. Default `'_enc'`. |
| `scope` | Which feature set to target: `'entity'` (entity features only), `'static'` (static features only) or `'both'`. Default `'both'`. |

#### Methods

| Method | Description |
|---|---|
| `fit(pool: SequencePool) -> CategoricalEncoder` | Fits the encoder on the pool's data (all visible rows for the selected columns and scope). Returns `self` for chaining. |
| `fit_transform(pool: SequencePool) -> SequencePool` | Fits and transforms in one call. Equivalent to `encoder.fit(pool)(pool)`. |
| `__call__(pool: SequencePool) -> SequencePool` | Applies the fitted encoding to the pool. Raises `RuntimeError` if not yet fitted. The input pool is not modified: a new pool is returned. |

#### Properties

| Property | Description |
|---|---|
| `is_fitted` (`bool`) | Whether `fit()` has been called. |
| `fitted_state` (`dict`) | The internal fitted state (category mappings, column metadata, sklearn encoder instances). Can be passed to `CategoricalDecoder` for serialization or decoupled usage. Raises `RuntimeError` if not fitted. |

#### Encoding strategies

| `encoder` | Output dtype | Output width | Example: `['A', 'B', 'A']` |
|---|---|---|---|
| `'label'` | `Int64` (scalar) | 1 | `[0, 1, 0]` |
| `'onehot'` | `Array(Float32, K)` (vector) | K = number of unique values | `[[1,0], [0,1], [1,0]]` |

Both outputs are accepted by the dataset classes. For `'onehot'`, the `Array` column is unpacked into K consecutive columns of the `features` (or `static`) tensor (see [Feature type handling](#feature-type-handling)).

#### Behaviour

1. `fit()` collects all visible values for the selected columns (within `scope`) and fits one sklearn encoder per column.
2. `__call__()` returns a new pool with the encoded column(s) added under `{original_name}{suffix}`.
3. If `drop_original=True`, the original columns are excluded from the returned pool.
4. Raises `ValueError` if a specified column does not exist or is not of a categorical/string type.
5. When `scope='both'`, a column name is searched first in entity features, then in static features. If the same name exists in both, both are encoded independently.

### `CategoricalDecoder`

Reverses the encoding performed by a `CategoricalEncoder`. Removes encoded columns and reconstructs the original categorical columns.

#### Constructor

```python
CategoricalDecoder(
    encoder: CategoricalEncoder | dict,
)
```

| Parameter | Description |
|---|---|
| `encoder` | A **fitted** `CategoricalEncoder` instance, or a `fitted_state` dict obtained from `encoder.fitted_state`. Raises `ValueError` if an unfitted encoder is passed. |

#### Methods

| Method | Description |
|---|---|
| `__call__(pool: SequencePool) -> SequencePool` | Applies the reverse transformation. Removes encoded columns (`{name}{suffix}`) and reconstructs the original categorical columns. The input pool is not modified: a new pool is returned. |

#### Decoding rules

| Encoding | Decoding strategy |
|---|---|
| `'label'` | Direct reverse mapping from integer index to original category. |
| `'onehot'` | **Best-effort argmax**: the index of the maximum value selects the category. Edge cases (all-zero rows from padding, several equal maxima) pick the first maximum; no error is raised. |

### Usage Examples

```python
from tanat_embs.datasets import CategoricalEncoder, CategoricalDecoder, SequenceDataset

# --- Encode and decode ---
enc = CategoricalEncoder(encoder='onehot', drop_original=True)
encoded_pool = enc.fit_transform(pool)
# 'icd_code'     -> removed
# 'icd_code_enc' -> Array(Float32, K) column added

dec = CategoricalDecoder(enc)
restored_pool = dec(encoded_pool)
# 'icd_code_enc' -> removed
# 'icd_code'     -> reconstructed from argmax

# --- Fit on training data, apply to test data ---
enc = CategoricalEncoder(
    columns=['icd_code', 'ward'],
    encoder='label',
    drop_original=False,
    suffix='_idx',
    scope='entity',
)
enc.fit(training_pool)
encoded_train = enc(training_pool)
encoded_test = enc(test_pool)
# 'icd_code_idx' and 'ward_idx' added as Int64 scalars

dataset = SequenceDataset(pool=encoded_train, features=['icd_code_idx', 'ward_idx', 'severity'])

# --- Decoder from fitted_state (e.g. after serialization) ---
state = enc.fitted_state
dec = CategoricalDecoder(state)
restored = dec(encoded_test)
```


## Open Questions

1. **Multi-pool / TrajectoryPool**: out of scope for now; only a single `SequencePool` is supported. A future `TrajectoryDataset` could wrap a `TrajectoryPool`.
2. **State or interval in progress at the end**: the datasets currently refuse null ends (see [Null ends of states and intervals](#null-ends-of-states-and-intervals)). Whether to offer another policy (cut at a given end of observation, with or without an "in progress" mark) is not decided: see point 12 of section 7 in `state_of_the_art.md`.
