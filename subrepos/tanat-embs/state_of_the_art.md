---
subrepo: tanat-embs
parent: TanaT Lab        # ../../main.md
status: draft            # draft | active | completed | archived
version: 0.0.1
owner: TanaT-Lab
task: TASK-001
created: 2026-12-25
updated: 2026-12-25
tags: [embeddings, survey, state-of-the-art, sequence-encoders, wip]
---

# tanat-embs - state of the art of sequence encoding methods

> Deliverable of TASK-001 (`tasks/TASK-001-state-of-the-art.md`). **Complete draft,
> waiting for the human's review.** Quick reading: section 8 (synthesis), section 9
> (shortlist) and section 7 (decisions to take). The 57 cards of section 4 are the
> evidence behind them, to be opened when needed.

## Purpose

Draw a sourced picture of the methods that encode temporal sequences, and
trajectories made of several sequences, as vectors, and state for each one how it
connects to the current tanat-embs backbone (`EntityDataset` / `SequenceDataset`,
then `EntityEncoder`, then `SequenceEncoder`; see `encoders.md`,
`sequence_encoder.md`). This document
describes and maps. It does not propose a new architecture (TASK-002) and does
not specify an implementation (TASK-003).

## 1. Scope

Search date: **2026-12-25**.

The human gave no extra references and no domain other than care pathways, so
the following are **proposed defaults, to be corrected by the human**:

| Item | Proposed default |
|---|---|
| Domain priority | Care pathways first (claims, EHR, prescriptions). Transferable general methods second: life course, transaction and event streams, irregular time series. |
| Included | Methods that map a sequence (event, interval or state) or a trajectory (several sequences of one individual), possibly with static context, to a vector or to per-entity contextual vectors; shallow and distance-based baselines (A8). |
| Excluded | Pure forecasting or anomaly-detection models with no usable representation; LLM-based systems on clinical text (Ren et al. treat them as a separate dimension); image, audio and video models; graph-only representations of pools (`tanat-graphs`); pretrained model hubs. |
| Inclusion criteria | (1) a reference that was opened; (2) the method can be described on the axes A1 to A8; (3) a way to relate it to the backbone; (4) no restriction on year, but methods from before 2015 are included only as foundations. |
| Size | 57 cards (decided by the human, 2026-12-25): the 49 candidates agreed first, and 8 on interval and state sequences. Breadth before depth. See section 7, point 11. |
| Depth | Full read of the method section for every card, except where the text is closed (M-50, M-52). |

What "checked" means in this document:

- **yes (full)**: the method section of the paper was read (all the cards of
  section 4).
- **yes (record)**: the paper's record (arXiv API, author or publisher PDF) was
  opened and title, authors and year match. The method has not been read.
- **unverified**: the reference could not be opened. It must not be used to
  justify a priority.

## 2. Axes

The axes A1 to A8 of the task contract were stabilized against four surveys that
were opened in this session (abstract and structure, not the full text of each):

- Shukla and Marlin, *A Survey on Principles, Models and Methods for Learning
  from Irregularly Sampled Time Series*, 2020,
  [arXiv:2012.00168](https://arxiv.org/abs/2012.00168). Structure read through
  its section headings: series-based, vector-based and set-based
  representations; discretization, interpolation, recurrence, attention,
  structural invariance.
- Ren et al., *A Systematic Survey of Electronic Health Record Modeling: From
  Deep Learning Approaches to Large Language Models*, 2025,
  [arXiv:2507.12774](https://arxiv.org/abs/2507.12774). Taxonomy read on the
  first third of the text (data embedding, temporal modeling with implicit or
  explicit handling of irregular sampling, architectures, pretraining
  objectives).
- Zhang et al., *Self-Supervised Learning for Time Series Analysis: Taxonomy,
  Progress, and Prospects*,
  [arXiv:2306.10125](https://arxiv.org/abs/2306.10125). Taxonomy read: generative
  (autoregressive, autoencoder, diffusion), contrastive (sampling, prediction,
  augmentation, prototype, expert knowledge), adversarial.
- Shchur et al., *Neural Temporal Point Processes: A Review*, IJCAI 2021,
  [arXiv:2104.03528](https://arxiv.org/abs/2104.03528). Structure read through
  its section headings (representing events as feature vectors, history
  encoders, predicting the time of the next event, continuous-time state
  evolution).

**Result: the eight axes stand.** None of the surveys contradicts them. Four
refinements are made; A7 is also renamed and widened on the human's proposal:

| Change | Why (source) |
|---|---|
| A1 gets two sub-labels: **A1a** how time enters (position, timestamp, delay, duration) and **A1b** the irregularity strategy (discretize, interpolate, decay, continuous-time, set). | Shukla and Marlin list the modeling techniques as discretization, interpolation, recurrence, attention, structural invariance. Ren et al. separate implicit from explicit handling of irregular sampling. One label for both would hide the difference between "how t is encoded" and "what the architecture does with gaps". |
| A7 "Learning objective" becomes **"Learning strategy"**, with four parts (see below): **A7a** windows and examples, **A7b** objective, **A7c** schedule, **A7d** separation of training and test data. | Proposed by the human (2026-12-25). The first three cards confirm it: each one combines a way to draw examples, a loss and a training schedule, which the word "objective" hides. |
| A7b is organised as: generative (reconstruction, forecasting, masked, next event), contrastive, point process, supervised. Adversarial is dropped. | Zhang et al. (generative / contrastive / adversarial) and Shchur et al. (point processes). Adversarial methods serve generation and imputation in Zhang et al. and are not representation encoders for tanat-embs. |
| A5 is split in two: **A5a** several features per entity, **A5b** several sequences per individual, that is TanaT **trajectories** (see below). | Pointed out by the human (2026-12-25): "multidimensional" denotes trajectories first, and the first draft did not treat them. |
| A5a gets an explicit attribute **token granularity**: one token per entity row, or one token per observation (feature value). | Shukla and Marlin's set-based representation and the STraTS card. It is the property that the backbone depends on most (see card M-02). |
| A8 is unchanged and **not covered by any of the four surveys**. It stays as given in the task leads, completed by distance-based methods (sequence analysis, M-09 and M-46). | None of the opened surveys treats shallow or training-free representations. |

Every card also states a cross-cutting attribute, not an axis: the **sequence
type** (event, interval, state) it was designed for, and what the paper says,
or does not say, about the other types (the task requires an explicit treatment
of interval and state sequences).

| Axis | Question |
|---|---|
| A1 | Time and delays (A1a time entry, A1b irregularity strategy) |
| A2 | Entity features: categorical, numeric, multi-label, missing |
| A3 | Sequence backbone: how entities are put in context |
| A4 | Aggregation: how a sequence becomes one vector |
| A5 | Multidimensional (A5a several features per entity, with token granularity; A5b several sequences per individual: trajectories) |
| A6 | Static context |
| A7 | Learning strategy (A7a windows and examples, A7b objective, A7c schedule, A7d separation of training and test data) |
| A8 | Shallow or training-free |

### A5b in detail: encoding trajectories

A **trajectory** combines several sequences of one individual, possibly of
different types (events, intervals, states) and with different features, plus
static features (TanaT constitution). For example, drug deliveries (events),
hospital stays (intervals) and a care status (states) of the same patient. The
sequences are **asynchronous**: they have their own dates and lengths.

**How the literature fuses the sequences.** Six strategies, from the earliest to
the latest fusion:

| Strategy | Principle | Found in | Keeps exact times | Limits (own analysis unless stated) |
|---|---|---|---|---|
| T1. Common grid | Cut time in bins, put all features side by side, use a model for regular series | `TrajectoryPool.to_tensor` in TanaT, shape `(N, bins, features)` | No | TransEHR notes that binning may lose temporal information; bin size to choose |
| T2. Merged stream | One entity encoder **per sequence**, all giving the same width; add an embedding of the sequence of origin; sort all entities by time; one sequence encoder | SOHET (one encoder per event type, type and time embeddings, transformer); HE-LSTM (one LSTM, gates driven by event type and time) | Yes | Long sequences; a dense sequence can dominate the others |
| T3. Late fusion | One sequence encoder per sequence, then concatenate the vectors | TransEHR (one encoder for the series, one for the events); MBD benchmark (one GRU per source) | Yes (but the public code of TransEHR bins the series, see M-04) | Relations between entities of different sequences are not seen by the encoders |
| T4. Cross-attention | One encoder per sequence, then each attends to the others | CAAT-EHR; CrossTransformer as used in the MBD benchmark | Possible; CAAT-EHR first puts the modalities on a common time axis (M-07) | Heavier; number of pairs grows with the number of sequences |
| T5. Decision fusion | One model per sequence, average the predictions | "Blending" in the MBD benchmark | Yes | Gives no embedding of the trajectory |
| T6. Distance level | Combine the distances computed per sequence | `AggregationTrajectoryMetric` in TanaT; multidomain sequence analysis (Ritschard et al. 2023) | Depends on the metric | Ritschard et al. show that additive procedures assume independence between domains |

The one comparison found, the MBD benchmark (Table 5, read on the page image),
does not include T1, T2 or T6, and the encoders change with the strategy. Late
fusion has the best score on its two datasets (tied with cross-attention for
transactions with dialogues), but with different encoders: GRU on the first,
TabGPT on the second. There, late fusion with GRU comes last (0.703), behind
cross-attention (0.735), decision fusion (0.756) and late fusion with TabGPT
(0.766). Decision fusion is the lowest in one of the three comparisons only,
although the text of the paper says that it always is.

Two properties of trajectories need care whatever the strategy: a sequence may be
**absent** for some individuals (the MBD authors report that many clients do not
have all sources), and trajectories offer their own learning strategy (A7),
matching two sequences of the same individual (contrastive, MBD benchmark).

**Decided by the human (2026-12-25).** The trajectory is the general input of the
framework, and a single sequence is the special case of a trajectory with one
sequence. Late fusion (T3) comes first; the order of the other strategies is
open.

**Does the current backbone support trajectories? No** (tested on 2026-12-25
with a pool of one event and one interval sequence):

| Element | Situation |
|---|---|
| `SequenceDataset`, `EntityDataset` | Reject a `TrajectoryPool` with a `TypeError` |
| `EntityEncoder` | One `feature_dim`, one kind of time: a different encoder is needed per sequence |
| `SequenceEncoder` | Owns a single `entity_encoder` and receives a single `(B, T, F)` tensor |
| Static features | Held by the trajectory, not visible from its sequence pools |
| Absent sequences | A trajectory pool keeps the union of the individuals; a sequence pool only lists those who have the sequence, so batches of different sequences are not aligned |

By strategy: **T1** needs only a dataset around `to_tensor`. **T3** can reuse
today's encoders unchanged, one per sequence, if a dataset aligns individuals
and marks absent sequences, and if a module joins the vectors. **T2** needs a
sequence encoder that accepts entities already encoded, with their time and
origin. **T4** also needs an output per entity `(B, T, D)`. **T6** needs no
encoder.

**What TanaT already provides.** `train_test_split` on a trajectory pool
separates individuals consistently in all sequences (tested), and
`TrajectoryPool.set_t0(..., on=<sequence>)` sets T0 from one sequence for the
whole trajectory. This suits case-crossover well: the event of interest is
found in one sequence, and the windows are cut in all of them.

### A7 in detail: learning strategy

| Part | Question | Values met so far |
|---|---|---|
| A7a. Windows and examples | How are examples created from raw sequences (which windows, with which label), and what is each one compared with? | Whole sequence (T-LSTM); observation window and forecast window (STraTS); random slices, compared **between individuals** (CoLES); windows around an index event (EBCL); windows compared **within an individual** (case-crossover, below) |
| A7b. Objective | Which loss, on which target? | Generative, contrastive, point process, supervised |
| A7c. Schedule | In which order are the parts trained? | One stage; pretraining then frozen encoder; pretraining then fine-tuning; joint training |
| A7d. Separation | Which data are kept apart to select and to evaluate the model? | By individual (STraTS, CoLES, EBCL), by time, by site, with a buffer (below) |

The parts are largely independent: the same windows can feed several losses, and
the same loss several schedules. One order is imposed: A7d comes **before** A7a
(see "Separation of training and test data").

#### Case-crossover strategy (proposed by the human)

**Origin.** An epidemiological design by Maclure, *The Case-Crossover Design: A
Method for Studying Transient Effects on the Risk of Acute Events*, Am. J.
Epidemiol. 133(2), 144-153, 1991,
[doi:10.1093/oxfordjournals.aje.a115853](https://doi.org/10.1093/oxfordjournals.aje.a115853)
(abstract read). It uses only cases, that is individuals who had the event, and
each case is its own control.

**In the literature on sequence representation: not found.** Three web searches
and three arXiv queries (2026-12-25) returned no method that learns sequence
embeddings with this design. This is a search outcome, not proof of absence.
A second search, reported in card M-43, had the same outcome. The nearest methods
found are:

| Method | What is shared | What differs |
|---|---|---|
| NSCCS, Zhang et al., CHIL 2020, [PMC7718770](https://pmc.ncbi.nlm.nih.gov/articles/PMC7718770/) (read, card M-16) | Deep learning with a self-controlled design, robust to time-invariant confounding | Self-controlled case series, not case-crossover; the aim is adverse drug reaction discovery, not a sequence embedding |
| EBCL, Jeong et al., MLHC 2024, [arXiv:2312.10308](https://arxiv.org/abs/2312.10308) (read, card M-15) | Windows before and after an index event | The two windows of one event form the **positive** pair; negatives come from other patients |
| OCP, Agrawal et al. 2022, as described in EBCL, Appendix A (original not opened) | Positive and negative examples come from the **same** patient | The contrast is the order of two windows (original or swapped), not the proximity of an event |

**Transposition to sequence encoding (defined by the human, 2026-12-25; not
from a paper).** The aim is to build a dataset for a discriminant task from raw
sequences:

```
 individual with the event of interest at time t0

 ----|<---- control window ---->|<----- case window ----->|*----> time
              negative                    positive        t0
```

- **Positive example**: the window just before an occurrence of the event.
- **Negative example**: the window of the same individual that precedes the
  positive one.
- **The event is absent everywhere before t0** in the span used: control window,
  case window, and any gap between them or before t0 (decided by the human,
  2026-12-25). Consequences (ours): a repeated event gives an example only if the
  previous occurrence is earlier than the start of the control window, and the
  individual must be observed over the whole span, otherwise an absence of event
  may only be an absence of data.
- Individuals without the event give no example.
- Objective (A7b): discriminate the two kinds of windows. **Both tasks are to be
  offered** (decided by the human, 2026-12-25). *Pooled*: binary classification
  over all windows, which ignores that windows come in pairs. *Matched*: rank the case window above the control
  window(s) of the same individual. With one case window, this conditional
  logistic likelihood is a softmax over the windows of the individual, that is
  a contrastive loss with within-individual negatives, and it stays closest to
  the self-matching of the original design.
- Schedule (A7c): usable alone, or as pretraining before another task.

Parameters to set: window length, gap between the case window and the event
(prediction horizon), gap between the two windows, number of control windows,
first or all occurrences of the event, minimum content of a window.

**Why it is interesting here (own analysis).** Stable characteristics of the
individual are controlled by design (fully in the matched task), so the
embedding is pushed towards what **changes** before the event. This is the
opposite of CoLES, which pulls the slices of one individual together and so
favours what is **stable**.

**Points to watch (own analysis, unless a source is given).**

- **Time can reveal the label.** If T0 is the event, `temporal_encoding='delay'`
  gives values close to 0 in positive windows and further from 0 in negative
  ones: any model that uses time can read the class from it. Time must be expressed relative
  to the window (its start or its end), not to the event.
- The negative window always comes first, so age, calendar time and record
  length also differ systematically between the classes.
- **Temporal bias.** Yuan et al., *Temporal bias in case-control design*, Nat.
  Commun. 12, 1107, 2021
  ([PMC7889612](https://pmc.ncbi.nlm.nih.gov/articles/PMC7889612/), read) show
  that windows placed relative to the event over-weight what happens near it,
  and that good results on such windows can collapse in prospective use, when
  the date of the event is unknown. They study case-control designs; the same
  mechanism applies here because windows are also placed relative to the event.
  Their remedies: random lookback times, several windows per individual over
  person-time, or a baseline date that can be defined in real time.
- Static features are identical in all windows of an individual: they only
  matter through interactions with the sequence (link with A6).
- The design targets transient effects and acute events (Maclure). Shahn, Hernan
  and Robins ([arXiv:2005.00221](https://arxiv.org/abs/2005.00221), abstract
  read) call for extra caution when it is used to estimate causal effects: an
  embedding learned this way must not be read as one.
- Interval and state sequences: an entity that spans a window boundary must be
  cut or assigned to one window. Cutting at the event is needed to avoid using
  information from after it.

**Connection to the backbone.** The encoders can be used unchanged (model side:
fits). What is missing is upstream: `SequenceDataset` gives one item per
sequence, with no windows and no link between the windows of one individual.
TanaT helps in part: T0 can mark the event (`query` zeroing), and
`RankCriterion(relative=True)` keeps entities by **rank** around T0. The bounds
of `TimeCriterion` are absolute, so a window of a given **duration** before T0
is not directly available.

#### Separation of training and test data (A7d)

**The unit of separation follows from the intended use.** Saeb et al., *The need
to approximate the use-case in clinical machine learning*, GigaScience 2017
([PMC5441397](https://pmc.ncbi.nlm.nih.gov/articles/PMC5441397/), read): to
apply a model to new subjects, split by subject; to predict the future of known
subjects, split by time; to move to another site, split across sites.

| Strategy | Question answered | Used or described in | Limits |
|---|---|---|---|
| By example (record-wise) | None that is useful when an individual gives several examples | Compared by Saeb et al. | The same individual is on both sides: accuracy is massively overestimated (Saeb et al.) |
| **By individual** | Does it work on new individuals? | STraTS (patients, 64:16:20), CoLES (10% of persons for test), EBCL (80/10/10, no patient overlap), FoMoH ([arXiv:2505.16941](https://arxiv.org/abs/2505.16941), fixed patient split); OHDSI option `subject` | Training and test cover the same calendar period: changes of practice over time are not seen |
| **By time** | Does it work later? | Steinberg et al. ([arXiv:2001.05295](https://arxiv.org/abs/2001.05295), Section 2.2.1), who prefer it because EHR data may be non-stationary; OHDSI option `time` | The same individual may be on both sides, at different prediction times |
| By individual and time | Does it work later, on new individuals? | Combination of the two above (ours) | Discards data |
| By site, or external data | Does it work elsewhere? | Saeb et al. (principle); Reps et al. 2021a (two external databases) | Needs several sources |
| By blocks, with a buffer | Are neighbouring examples too similar? | Roberts et al., Ecography 2017 ([doi:10.1111/ecog.02881](https://doi.org/10.1111/ecog.02881)); `gap` of scikit-learn `TimeSeriesSplit` | Buffer length to choose; may force extrapolation |

OHDSI options: `createDefaultSplitSetting` of the R package
[PatientLevelPrediction](https://cran.r-project.org/package=PatientLevelPrediction).
T-LSTM reports 70/30 splits repeated 10 times, without stating the unit.

**Single split or cross-validation.** Reps, Ryan and Rijnbeek (2021a, BMJ Open,
[doi:10.1136/bmjopen-2021-050146](https://doi.org/10.1136/bmjopen-2021-050146),
abstract read) compared eight designs on about 500,000 patients: all those with
some validation behaved similarly, only the one without was clearly worse. This
was measured on LASSO models and large data; on small cohorts, repeated or
cross-validated splits remain useful to see the variability (own analysis).

**Stratification.** The separation should offer it as an option (decided by the
human, 2026-12-25). It must keep individuals together: `StratifiedGroupKFold` in
scikit-learn does both. The OHDSI option `stratified` keeps the outcome rate
constant but assigns each data point separately, so by itself it does not
protect against an individual being on both sides. What to stratify on depends on
the task (ours):

- one label per individual: the label;
- case-crossover: the label is useless, since each individual gives both classes.
  Candidates are a static feature (site, sex, age class), having the event or
  not (for the evaluation on dates independent of the event), or the number of
  examples per individual.

**Rules that window sampling and pretraining add.**

1. **Separate first, cut windows second.** All windows of an individual must fall
   on the same side. A 2026 review of medical imaging models
   ([arXiv:2603.14271](https://arxiv.org/abs/2603.14271), Section 6.3) states the
   same rule: split at the highest level of dependency before generating crops.
2. **The separation covers pretraining.** Individuals of the test set must not be
   used to pretrain the encoder. If they are, even without labels, the same
   review asks to report it as a transductive or semi-supervised setting.
3. **Everything that is fitted is fitted on the training set**: category
   vocabularies, scaling, imputation. Hyperparameters use a validation set,
   separated by the same rule.
4. **The test set may follow another sampling than the training set.** Balanced
   windows placed relative to the event are convenient for training, but do not
   represent use. Reps et al. (2021b, J. Big Data,
   [doi:10.1186/s40537-021-00501-2](https://doi.org/10.1186/s40537-021-00501-2),
   abstract read) find poor calibration for case-control models, and recommend
   validating them on a cohort design and recalibrating them.

**Consequence for case-crossover (ours).** Two evaluations answer two questions,
both on individuals never seen in training: (a) on case and control windows, to
check that the contrast is learned; (b) on windows placed at dates that do not
depend on the event, including individuals who never have it, to measure the
predictive value. Only (b) supports a claim about prediction.

**State of our tools (checked on 2026-12-25).**

- `SequencePool` and `TrajectoryPool` have `train_test_split`, which separates by
  sequence ID, at random or in ID order. There is no stratification, no
  cross-validation, no split by time, and a validation set needs a second call.
- If each window became a sequence with its own ID, calling `train_test_split`
  after cutting would put windows of one individual on both sides.
- Both training notebooks fit `CategoricalEncoder` on the full pool before
  splitting, which contradicts the decision of `main.md` (fitted on the training
  pool). They justify it by the small size of the demo data. The leak is limited
  to the list of categories, but the example should not be copied as is.

## 3. Card template

A card is written from the paper (method section read) and from the code of the
backbone. One card, one method.

| Field | Content |
|---|---|
| **Id, name, family** | Stable `M-xx` used by TASK-002 and TASK-003; short name; family in one phrase. |
| **Reference** | Full reference and a link that was opened. |
| **Implementation** | Reference implementation (link) and its licence read from the repository. "No licence file" is said explicitly. |
| **Data assumed** | Sequence type (event, interval, state), regular or irregular, univariate or multivariate, categorical or numeric, static context. |
| **Axes** | The choice made on each of A1 to A8, or "none described". A5 is given in two parts (A5a, A5b) and A7 in four (A7a to A7d). |
| **Objective, supervision, cost** | Training objective, supervision level, cost in the sequence length. |
| **Reported strengths and limits** | What the authors report, attributed to the section or table. Kept apart from our own analysis. |
| **Own analysis** | Our reading, labelled as such. |
| **Backbone mapping** | **Two statuses**, each justified against the **current** code of `src/tanat_embs/`, not against the future design. **Model** covers the encoders and their input. **Training** covers the learning strategy A7: windows and examples, objective, schedule, separation. Values: **fits** = implementable as a subclass, no interface change (for Training: usable with the current datasets, one item per whole sequence, the loss and the decoder being written by the caller). **extends** = needs an addition, which is named. **breaks** = contradicts a current assumption, which is named. **out** = not relevant for tanat-embs, with the reason. |
| **Trajectories** | Does the method handle several sequences per individual, with which strategy (T1 to T6), and what happens when a sequence is absent. "Paper silent" is a valid answer. |
| **Interval and state** | What the paper says about interval and state sequences, and what a tanat-embs adaptation would have to decide. |
| **Sources opened** | What was actually read. A card written without the full text is marked "abstract only" (M-50 and M-52, whose full text is closed; M-57 is itself a one-page abstract). |

Backbone facts used for the mappings (checked in `src/tanat_embs/models/` on
2026-12-25): `SequenceEncoder.forward(features (B,T,F), temporal (B,T) or
(B,T,2), mask (B,T), static (B,S) | None) -> (B,D)`; `encode_entities`
flattens `(B,T)` before the entity encoder, so an `EntityEncoder` sees one row
at a time and no neighbour; `RNNSequenceEncoder` wraps `nn.GRU` / `nn.LSTM` /
`nn.RNN` on packed sequences; `temporal_encoding` is `'absolute'` or `'delay'`
from T0; features are one dense `float32` tensor with no missingness mask;
padding is 0; the training objective is left to the caller. For Training:
`SequenceDataset` takes a sequence pool and gives one item per sequence, with at
most one scalar label, which must be a static feature; it cuts no windows, and
`max_len` keeps the first entities; `EntityAutoencoder` is the only training
module; `train_test_split`, in TanaT, separates by sequence ID.

## 4. Cards

### M-01 - T-LSTM (time-aware LSTM)

**Family**: recurrent cell with time decay of the memory, trained as a sequence
autoencoder.

**Reference**: Baytas, Xiao, Zhang, Wang, Jain, Zhou. *Patient Subtyping via
Time-Aware LSTM Networks*. KDD 2017, pp. 65-74,
DOI 10.1145/3097983.3097997. Opened copy:
[par.nsf.gov/servlets/purl/10026428](https://par.nsf.gov/servlets/purl/10026428).

**Implementation**: [illidanlab/T-LSTM](https://github.com/illidanlab/T-LSTM)
(linked from the paper, TensorFlow per the paper; last push 2019-06-13).
Licence: **GPL-3.0** (read from the repository licence endpoint). To weigh if
code were ever reused: copyleft.

**Data assumed**: records of one patient as a sequence of vectors (the paper
uses visit-level records); **irregular** elapsed times between records (1 to 26
months in the real dataset), multivariate numeric input (the real dataset is
preprocessed by a cited prior work: imputed, categorical values one-hot). No
static context. Event-like (point records); intervals are not discussed.

**Axes**:

- A1a: the elapsed time between consecutive records, as a scalar `Δt`, enters
  the cell only through a weight `g(Δt)`. A1b: **decay**. The previous cell
  memory is split in a short-term part `C^S = tanh(W_d C + b_d)` (learned) and a
  long-term part `C - C^S`; only the short-term part is multiplied by `g(Δt)`,
  `g` a heuristic non-increasing function (`1/Δt` for small gaps, `1/(e + Δt)`
  for large ones, `Δt` converted to a common unit such as days).
  **Paper and code differ**: the paper prints `1/(e + Δt)`, the authors' code
  computes `1/log(e + Δt)` (`TLSTM.py`, `map_elapse_time`), which decays much
  more slowly.
- A2: none (the input vector is given).
- A3: LSTM with the modified memory (two-layer in the experiments).
- A4: last hidden state of the encoder.
- A5a: early fusion, one multivariate vector per step. A5b: none, a single
  sequence per patient.
- A6: none.
- A7a: whole sequence, no comparison between examples. A7c: one stage, then
  k-means on the frozen representation. A7d: 70/30 splits repeated 10 times, unit
  not stated (Section 4.2.1).
- A7b: generative, **sequence autoencoder**: a T-LSTM decoder, initialised with
  the encoder state, reconstructs the sequence in reverse; squared error. The
  representation is then clustered with k-means (subtyping). On the real
  dataset the decoder generates a separate **target** sequence instead of the
  input (Section 4.2.2), so that representation is not purely unsupervised.
- A8: none.

**Objective, supervision, cost**: unsupervised (reconstruction); supervised
target prediction is also run. Cost: linear in the length `T`, strictly
sequential over time (own analysis: the cell is custom, so no cuDNN kernel).

**Reported strengths and limits** (source: the paper):

- Synthetic data, 4 clusters, random removal of elements to create irregular
  gaps (Section 4.1, Table 1): mean Rand index over 10 runs of **0.96** for
  T-LSTM against 0.90 for LSTM and 0.85 for FG-T-LSTM (which applies the decay
  to the forget gate), and the authors state the T-LSTM representation gives
  more compact clusters.
- PPMI (654 patients, 15,636 records, Section 4.2, Table 3 caption): T-LSTM and
  FG-T-LSTM give lower MSE than the standard LSTM for target sequence
  prediction in the presence of unstructured time gaps (mean over 10 splits:
  0.57, 0.59 and 0.64).
- Design argument: adjusting the cell memory rather than the forget gate keeps
  the effect of the current input intact (Section 3.1.2).
- Stated limit: the conclusion only announces tests on further real datasets.

**Own analysis**: the evidence is one synthetic set and one real cohort; the
choice of `g` and of the time unit is a hyperparameter with no learned
alternative in the paper. Absolute time is not used, only the gap to the
previous record.

**Backbone mapping**:

- **Model: fits.** `SequenceEncoder.forward` already receives `temporal` and
  `mask`, so a subclass can compute `Δt` between consecutive valid steps and run
  its own cell loop; no interface change. Points to handle in the implementation
  (not interface changes): (1) with `temporal_encoding='delay'` the values are
  offsets from T0 (seconds for datetime pools), so `Δt` is a first difference
  that needs a unit conversion for `g`, and absolute datetimes lose precision in
  `float32` (known issue in `main.md`); (2) padded steps are 0, so `Δt` must be
  masked; (3) a custom cell cannot reuse the packed-sequence path of
  `RNNSequenceEncoder`. The `Δt` derivation will be repeated by every time-aware
  recurrent model (see Notes for TASK-002).
- **Training: fits.** Whole sequences, one item each. The sequence autoencoder
  objective needs a decoder module and a loss, which the backbone leaves to the
  caller by design (`sequence_encoder.md`, "Classification head").

**Trajectories**: not handled, one sequence per patient. Absent sequences: paper
silent.

**Interval and state**: the paper is silent. For `temporal (B,T,2)` an
adaptation must choose the elapsed time: gap between the previous end and the
current start, difference of starts, or the duration as an additional input.
With the first option the gap is always zero for contiguous state sequences,
and time no longer carries information: `g(0)` is a constant (`1/e` with the
printed formula, `1` with the code's) and is undefined for `1/Δt`. This choice
is ours, not the paper's.

**Sources opened**: paper PDF (abstract, Sections 2, 3.1, 3.2, 4.1, 4.2,
conclusion); repository page, licence endpoint and `TLSTM.py`.

### M-02 - STraTS (one token per observation)

**Family**: Transformer on a set of observation triplets, forecasting
pretraining.

**Reference**: Tipirneni, Reddy. *Self-Supervised Transformer for Sparse and
Irregularly Sampled Multivariate Clinical Time-Series*. ACM Trans. Knowl.
Discov. Data, 2022. [arXiv:2107.14293](https://arxiv.org/abs/2107.14293) (v2).

**Implementation**: [sindhura97/STraTS](https://github.com/sindhura97/STraTS)
(linked in the abstract; last push 2024-08-03). Licence: **MIT**.

**Data assumed**: sparse, **irregular**, multivariate numeric clinical time
series (ICU stays), written as a set of triplets `(t, f, v)` with `t >= 0`,
variable `f` from a finite set and `v` real; a demographics vector `d`. Event
(instantaneous measurements). For PhysioNet-2012 the paper adds mean imputation and missingness indicators
for two demographic variables; the series itself is not imputed. Intervals and
states are not discussed.

**Axes**:

- A1a: continuous time embedding by a one-to-many feed-forward network
  `FFN_t(t) = U tanh(W t + b)` (one input, hidden size `floor(sqrt(d))`,
  `d` outputs), learned, not sinusoidal. A1b: **set**: no grid, no
  interpolation, no aggregation; missing values simply have no token.
- A2: variable name through a lookup table; value through a learned continuous
  value embedding `FFN_v(v)`; the three embeddings (feature, value, time) are
  **summed** into one token.
- A3: Transformer encoder (`M` blocks, `h` heads, residual connections and
  layer norm) over the tokens.
- A4: attention-weighted fusion of the contextual token embeddings (one
  learned scalar score per token, softmax), not a CLS token.
- A5a: **one token per observation** (token granularity: observation); all
  variables share one sequence of tokens. A5b: not discussed as such, but
  merging asynchronous variables in one set is close to strategy T2, for
  numeric measurements only.
- A6: demographics through a separate two-layer FFN, concatenated with the
  series embedding before the prediction head. The authors tried demographics
  as triplets with a default time and report that the separate path performed
  better.
- A7a: pairs of an observation window and the 2 hours that follow it, several
  per stay. A7c: pretraining, then fine-tuning. A7d: by patient, 64:16:20, on
  MIMIC-III; predefined sets on PhysioNet-2012 (Section 4.1).
- A7b: generative, **forecasting pretext**: from an observation window, predict
  the value of each variable in the next 2 hours with a masked MSE (the mask
  marks variables observed in the forecast window); then fine-tune on
  in-hospital mortality (binary cross-entropy). The authors tried masking and
  forecasting and report that forecasting improved the target task.
- A8: none.

**Objective, supervision, cost**: self-supervised pretraining plus supervised
fine-tuning. Cost: self-attention, quadratic in the number of observations `n`
(not in the number of time steps). The authors state that attention matrices
can become large and infeasible for longer series and list efficiency as
future work (Section 5).

**Reported strengths and limits** (source: the paper):

- Mortality prediction on MIMIC-III and PhysioNet-2012 (Section 4.5): best on
  all metrics, with PR-AUC higher by 3.2% and 3.5% over the best baseline.
  Protocol, same section: every model is trained on 50% of the labeled data
  (10 random samplings); STraTS is in addition pretrained on the entire labeled
  data and on unlabeled data when available, which the baselines do not use.
- Baselines include GRU, TCN, SaND, GRU-D, InterpNet and SeFT. Authors report
  better generalization with scarce labels and more robustness to noise
  (Section 4 and conclusion).
- An interpretable variant (I-STraTS) gives contribution scores per
  observation. With self-supervision it outperforms STraTS without
  self-supervision on all metrics on MIMIC-III, but only on PR-AUC on
  PhysioNet-2012 (Section 3.3; ablation in Section 4.6, Table 5).
- Stated limit: long series (above).

**Own analysis**: the whole evaluation is mortality on ICU stays over 24 to 48
hours; transfer to long care pathways with categorical events is untested. A
categorical event would need to become a variable with a value, or an extra
token type.

**Backbone mapping**: **Model: extends** (additions 1 to 3), **Training:
extends** (addition 4). The additions that are needed:

1. **An observation mask.** The datasets reject NaN or fill it
   (`fill_value`), and produce no missingness mask, whereas STraTS keeps
   unobserved cells out of the token set. Without a mask, a dense `(B,T,F)`
   gives `T*F` tokens, and filled cells would become false observations.
2. **Column-to-variable identity.** The encoder must know which columns are
   independent numeric variables. `feature_dims` exists in the datasets but
   "the encoders do not receive it" (task contract, observed 2026-12-24).
   One-hot columns would otherwise become separate variables.
3. **Sub-entity tokens.** The token is one feature value, below the entity
   row. The entity encoder (one row to one vector) and the sequence encoder
   split of the backbone does not apply: contextualization happens over
   triplets, so the module would be a `SequenceEncoder` that ignores its
   `entity_encoder` (for example an identity). This is a design question for
   TASK-002, not a break of an interface.
4. **Windowed targets.** The forecasting pretext needs observation and
   prediction windows cut from each series, with a forecast mask. Datasets
   produce one item per sequence with no windowing.

The static fusion at the end (concatenation after pooling) fits the existing
`static` argument; it differs from the backbone's broadcast of static to every
entity (`encode_entities`), which is a choice inside the subclass.

**Trajectories**: not discussed as such. Merging asynchronous variables in one set
is close to T2, for numeric measurements only. An absent variable has no token.

**Interval and state**: the paper is silent. An interval observation has a
start and an end; a token would need a duration embedding next to the time
embedding, or one token for the start and one for the end. Not defined by the
paper.

**Sources opened**: arXiv PDF v2 (abstract, Sections 1, 3.1 to 3.3, 4.1, 4.2,
4.5, 5); repository page and licence endpoint.

### M-03 - CoLES (contrastive learning on event sequences)

**Family**: contrastive self-supervised pretraining with a GRU encoder.

**Reference**: Babaev, Ovsov, Kireev, Ivanova, Gusev, Nazarov, Tuzhilin.
*CoLES: Contrastive Learning for Event Sequences with Self-Supervision*.
SIGMOD 2022, DOI 10.1145/3514221.3526129.
[arXiv:2002.08232](https://arxiv.org/abs/2002.08232) (v3).

**Implementation**: [dllllb/coles-paper](https://github.com/dllllb/coles-paper)
(linked in the paper; last push 2024-02-20). **No licence file** at the root of
the repository and the licence endpoint answers "Not Found": the code cannot be
assumed reusable. A library whose repository description is "building
embeddings on discrete event sequences using self-supervision",
[pytorch-lifestream/pytorch-lifestream](https://github.com/pytorch-lifestream/pytorch-lifestream),
is Apache-2.0 (licence endpoint). Its README lists CoLES among the implemented
methods and links this paper, so a licensed implementation exists. That it
reproduces the paper's exact experiments was not checked.

**Data assumed**: **discrete event sequences** of an entity (person or
organization) with numerical, categorical and textual fields per event;
transactions, gameplay events, purchases. Irregular in time but timestamps are
not modelled in the method section (see A1). No static context in the method.
Intervals and states are not discussed.

**Axes**:

- A1: **none described** in the method section (Section 3). Datasets have
  date, timestamp or time-since-start attributes (Section 4.0.1), which are
  event attributes like the others. Searching the text for timestamp, elapsed
  time and time interval found no dedicated time encoding.
- A2: event encoder `phi_evt`: linear layers (embedding) for one-hot
  categorical attributes, batch normalization for numerical attributes,
  outputs concatenated.
- A3: sequence encoder `phi_seq`, **GRU** by default; LSTM and Transformer
  were compared (Section 4.2.1, Table 3).
- A4: last state `c_T`; the encoder output is restricted to unit-norm vectors.
- A5a: early fusion at event level, by concatenation. A5b: none, a single
  sequence per entity.
- A6: none described.
- A7a: random slices compared **between individuals**. A7c: pretraining, then
  frozen encoder or fine-tuning. A7d: 10% of the labeled persons for test, 5-fold
  cross-validation on the rest (Section 4.0.3).
- A7b: **contrastive**. Positive pairs are two **random slices** (contiguous
  sub-sequences, uniform length and start, Algorithm 1) of the same sequence;
  negatives are slices of different entities in the batch. Contrastive loss
  (margin form) on Euclidean distance; other losses and negative sampling
  strategies were compared (Tables 4 and 5). Pretrained embeddings are used as
  features (Phase 2a) or the encoder is fine-tuned (Phase 2b).
- A8: hand-crafted aggregate features with LightGBM are the baseline, not part
  of the method.

**Objective, supervision, cost**: self-supervised, then optional supervised
fine-tuning. Cost of the encoder is linear in the slice length (GRU). The loss
needs pairwise dot products between embeddings in the batch (Section 3.3).

**Reported strengths and limits** (source: the paper):

- On five public datasets with LightGBM on top of frozen embeddings
  (Section 4.2.2, Table 6): embeddings are on par with, and sometimes better
  than, hand-crafted features, and better than other self-supervised baselines
  (CPC and others) on four of five datasets. Fine-tuned (Section 4.2.3,
  Table 7): best on all five. Semi-supervised (Section 4.2.4): the gain
  over supervised-only training grows as labels decrease.
- Random slices beat two alternative sampling strategies (Section 4.2.1,
  Table 2). The authors note that a better contrastive objective does not
  always give better downstream results.
- The method rests on an assumption stated by the authors: the sequences show
  **repeatability and periodicity** (Sections 3.2 and 4.0.2, checked with a
  KL-divergence comparison between slice samples).
- Application: deployment at a financial services company, with reported
  financial gains (Section 4.3).

**Own analysis**: the positive-pair construction treats any two slices of one
sequence as the same entity. For care pathways that evolve (disease stages,
ageing), slices from distant periods may differ systematically, so the
repeatability assumption has to be tested on the target data before the method
is trusted. The absence of a time encoding is a gap against A1, which makes
CoLES a natural host for a time-aware entity encoder.

**Backbone mapping**:

- **Model: fits.** `MLPEntityEncoder` (or a variant with batch normalization)
  followed by `RNNSequenceEncoder(rnn_type='gru', pooling='last')`, plus an L2
  normalization of the output, which the caller adds. No interface change. Two
  points to handle in the implementation: (1) **batch normalization and
  padding**: `encode_entities` flattens `(B,T)` and gives the entity encoder no
  mask, so padded rows would enter the batch statistics, unless the subclass
  overrides that step; (2) the paper's GRU starts from a learned initial state,
  `RNNSequenceEncoder` from zeros.
- **Training: extends.** What the paper contributes beyond the model is outside
  the encoders: the **slice sampler** (positive pairs from one sequence) and the
  **contrastive loss with in-batch negatives**. The backbone leaves objectives to
  the caller, and `SequenceDataset` produces one fixed item per sequence, so the
  slicing has to live in a dataset wrapper or a `collate_fn`; the backbone does
  not forbid it but offers no support. Whether the framework should provide
  objectives and augmentations is a question for the human (see Points to
  arbitrate).

**Trajectories**: not handled, one sequence per entity. The MBD benchmark (M-08)
applies CoLES to each source, then fuses. Absent sequences: paper silent.

**Interval and state**: the paper is silent. A slice of a state sequence is a
contiguous run of states; cutting inside a state changes its duration, which is
an augmentation choice with no counterpart in the paper.

**Sources opened**: arXiv PDF v3 (abstract, Sections 1 to 4.2.4, 5);
repository root listing, licence endpoints of both repositories, README of
pytorch-lifestream.

### M-04 - TransEHR (one Transformer for the series, one for the events)

**Family**: two Transformer encoders fused late, three pretext tasks.

**Reference**: Xu, Xu, Ramprassad, Tumanov, Zhang. *TransEHR: Self-Supervised
Transformer for Clinical Time Series Data*. ML4H 2023,
[PMLR 225:623-635](https://proceedings.mlr.press/v225/xu23a.html). Opened copy:
[par.nsf.gov/servlets/purl/10510191](https://par.nsf.gov/servlets/purl/10510191).

**Implementation**: [SigmaTsing/TransEHR](https://github.com/SigmaTsing/TransEHR)
(PyTorch, last push 2023-11-16). **No licence file.**

**Data assumed**: per ICU stay, one **irregular numeric series** (triplets of
observation indicator, values, time), one **event** sequence, and static age and
gender.

**Axes**:

- A1a: trigonometric embedding of the time value. A1b: set of irregular points,
  no grid according to the paper (see the difference with the code below).
- A2: a linear projection of the values (0 when missing), an embedding of the
  indicator vector and an embedding of the events, summed.
- A3: two Transformer encoders of the same architecture. A4: the paper only says
  that the row vectors of the output are concatenated; the code takes the
  maximum over time (mean as an option).
- A5a: early fusion, one token per time point. A5b: **T3**.
- A6: static vector concatenated just before the final MLP.
- A7a: whole stay, first 48 hours for mortality. A7b: (1) reconstruction of
  masked values, (2) detection of replaced values with a generator and a
  discriminator, as in ELECTRA, (3) time to the next event with a Transformer
  Hawkes process; the losses are added. A7c: pretraining on the same dataset
  ("Self") or on the two others ("Transferred"), then fine-tuning.
- A7d: 64:16:20 (PhysioNet-2012, AmsterdamUMCdb), test and validation carved out
  of MIMIC-III (85:15, then 80:20). Counted in ICU stays. The paper **does not
  say that patients are kept together**, although MIMIC-III has 61,532 stays for
  46,476 patients.
- A8: none.

**Objective, supervision, cost**: self-supervised, then supervised. Quadratic in
the length of each sequence.

**Reported strengths and limits** (source: the paper):

- Mortality, AU-ROC / AU-PRC (Table 1): transferred 87.1 / 53.8 on
  PhysioNet-2012, 87.8 / 52.8 on MIMIC-III, 81.5 / 53.4 on AmsterdamUMCdb. STraTS
  gives 86.5 / 54.0, 86.7 / 50.5 and 81.0 / 50.6: the best AU-PRC on
  PhysioNet-2012 is that of STraTS.
- The three pretext tasks together do best (Section 4.5.1). Fine-tuning only the
  MLP costs about 6% of AU-ROC and 13% of AU-PRC (Figure 4).
- Stated limit: the availability of public datasets for pretraining.

**Own analysis**: transfer from other datasets beats pretraining on the same one
in 5 of the 6 columns of Table 1, but often within one standard deviation.
**Paper and code differ**: `preprocess_event.py` resamples the series to 1-hour
means and the series encoder adds a position encoding by **rank**, whereas the
paper claims to avoid binning; the missingness indicator is not given to that
encoder. Only the event encoder uses real times.

**Backbone mapping**:

- **Model: extends.** One encoder per sequence and a module that joins them, a
  dataset for trajectories, a missingness mask, and an output per entity for the
  pretext tasks. Each branch alone is a `SequenceEncoder` subclass.
- **Training: extends.** Masked and replaced values, next-event times as targets,
  a stage that loads pretrained weights. `EntityAutoencoder` covers none of them.

**Trajectories**: yes, two sequences, strategy T3. Absent sequence: paper silent.

**Interval and state**: paper silent; the two encoders take points only.

**Sources opened**: paper PDF (Sections 1, 3 to 5, Appendices A to D, Tables 1
to 3 on the page image); `preprocess_event.py`, model and data files.

### M-05 - SOHET (one tabular encoder per event type)

**Family**: merged stream of heterogeneous events, Transformer, next-event
pretraining.

**Reference**: de Vries, Radha, de Jong. *SOHET: Sequence Of Heterogeneous Events
Transformer with Self-Supervised Pre-Training*. 2026 preprint.
[arXiv:2606.21356](https://arxiv.org/abs/2606.21356) (v1).

**Implementation**: none linked in the paper, none found by a GitHub search
(2026-12-25). Code not compared.

**Data assumed**: **event** sequences, irregular, where each event type has its
own table schema (categorical and numeric fields). No static context described.

**Axes**:

- A1a: two delays per event, since the previous event and since the first one,
  each with a piecewise linear embedding over 14 bins from 1 second to 520 weeks,
  concatenated. A1b: time as input, no decay.
- A2: one FT-Transformer **per event type**, whose CLS output is projected in a
  shared space; constant imputation, quantile transform, rare categories merged.
- A3: ModernBERT layers, bidirectional, or causal for predictions at each event.
- A4: masked mean, or the output of each event.
- A5a: tokens inside the event encoder, one vector per event outside. A5b:
  **T2**; the event vector is the sum of time, type and feature embeddings.
- A6: none described.
- A7a: whole sequences up to 1,024 events. A7b: sum of three next-event losses:
  type (with an end-of-sequence class), log delay (regression), and a contrastive
  one that must find the features of the next event among the next 10 events of
  the **same** sequence. A7c: pretraining then fine-tuning, or from scratch.
- A7d: fraud data: **test split by time**, then 80/20 for training and validation
  (unit not stated). Public data: the splits of the EBES benchmark, 15% of the
  training set for validation.
- A8: none.

**Objective, supervision, cost**: self-supervised and supervised. Quadratic in
the total number of events; 79 million parameters against 11 million or fewer
for the baselines.

**Reported strengths and limits** (source: the paper):

- Fraud detection, proprietary data with 17 event types: average precision 0.452
  from scratch (best baseline 0.427) and 0.464 with pretraining (best baseline
  0.440); the best validation score is reached 2.4 times faster with pretraining.
- EBES benchmark (homogeneous events): equal to or above the best baseline on 6
  of 8 datasets, below it on PhysioNet-2012 (0.818 against 0.846).
- Stated limits: no ablation of the components, proprietary data, no sharing of
  parameters between types with similar schemas.

**Own analysis**: it is the most literal match with a TanaT trajectory made of
event sequences, but its evidence on heterogeneous data is one private dataset,
and the model is much larger than those it is compared with.

**Backbone mapping**:

- **Model: extends.** Several entity encoders selected by the sequence of origin;
  a merged and sorted input that keeps that origin; the delay to the previous
  event, which an `EntityEncoder` cannot compute because it sees one row; an
  output per entity.
- **Training: extends.** Targets taken from the following entities; negatives
  drawn in the same sequence.

**Trajectories**: yes, strategy T2 for event types with different features. An
absent type simply gives no token; the paper does not discuss it.

**Interval and state**: paper silent. In a merged stream, an interval would need
its duration as a feature, or two tokens (start, end). Ours.

**Sources opened**: arXiv PDF v1 (full text and appendices).

### M-06 - HE-LSTM (gates driven by event type and time)

**Family**: recurrent cell on a merged stream of heterogeneous events.

**Reference**: Liu, Shen, Zhang, Wang, Tang. *Learning the Joint Representation of
Heterogeneous Temporal Events for Clinical Endpoint Prediction*. AAAI 2018,
[doi:10.1609/aaai.v32i1.11307](https://doi.org/10.1609/aaai.v32i1.11307).
[arXiv:1803.04837](https://arxiv.org/abs/1803.04837) (v4).

**Implementation**: [jhshen95/HELSTM](https://github.com/jhshen95/HELSTM) (Python
2, Theano and Lasagne; last push 2018-11-15). **No licence file.**

**Data assumed**: **events** `(type, value, time)` with categorical and numeric
values, thousands of types, irregular and with very different rates.

**Axes**:

- A1a: the timestamp drives a gate, it is not an input. A1b: **event-based
  gating**, as in Phased LSTM: each unit opens periodically in time.
- A2: type embedding + linear map of the categorical value + `tanh` of a linear
  map of the numeric value, summed.
- A3: LSTM whose update is multiplied by a gate, the product of an **event
  filter** (computed from the type) and of the **phase gate** (from the time).
  When the gate is closed, the memory is copied.
- A4: last hidden state.
- A5a: early fusion. A5b: **T2**, with one encoder shared by all types.
- A6: none.
- A7a: the **24 hours of record that end 24 hours before the target date**, up to
  1,000 events; several examples per patient in the laboratory test task. A7b:
  supervised, cross-entropy. A7c: one stage.
- A7d: fixed proportions 70/10/20, **unit not stated**; the split script is not
  in the repository.
- A8: none.

**Objective, supervision, cost**: supervised. Linear in the number of events,
sequential.

**Reported strengths and limits** (source: the paper, MIMIC-III):

- AUC / AP (Table 3): death 0.952 / 0.769, laboratory test result 0.799 / 0.391.
  An LSTM with the same event embeddings gives 0.947 / 0.745 and 0.723 / 0.302.
- One independent LSTM per event type, averaged (limited to 25 types): 0.877 /
  0.557 and 0.720 / 0.297.
- On death, the event filter alone does as well as the full gate (Table 4); the
  phase gate matters on the second task and speeds up convergence.
- The initial periods of the gate influence the result (Figure 4).

**Own analysis**: the gain over a plain LSTM is small on one task and clear on the
other. The comparison with independent LSTMs suggests that interactions between
types matter, but that baseline sees only 25 types.
**Paper and code differ**: the event filter uses a leaky ReLU where the paper
prints `tanh`; a numeric value is the product of a feature embedding and of a
scaled `tanh`, with at most 3 values per event; the leak of the closed gate is
set to 0 at test time, which the paper does not say.

**Backbone mapping**:

- **Model: extends.** The cell itself is a `SequenceEncoder` subclass, since
  `temporal` and `mask` are available. What is missing is the merged stream and
  the event type, which must reach the cell separately from the values.
- **Training: extends.** Windows placed before a target date, several per
  individual.

**Trajectories**: yes, strategy T2, one encoder for all types. Absent types give
no event; not discussed.

**Interval and state**: paper silent.

**Sources opened**: arXiv PDF v4 (full text), LaTeX source for the gate equations;
`HELSTM.py`, `MergeEmbedding.py`.

### M-07 - CAAT-EHR (cross-attention between modalities)

**Family**: one self-attention encoder per modality, pairwise cross-attention,
forecasting pretraining.

**Reference**: Al Olaimat, Chowdhury, Bozdag. *CAAT-EHR: Cross-Attentional
Autoregressive Transformer for Multimodal Electronic Health Record Embeddings*.
2025 preprint. [arXiv:2501.18891](https://arxiv.org/abs/2501.18891) (v2).

**Implementation**: [bozdaglab/CAAT-EHR](https://github.com/bozdaglab/CAAT-EHR)
(TensorFlow notebooks, last push 2026-01-20). Licence: **CC BY-NC 4.0**,
non-commercial, so not reusable in an MIT library.

**Data assumed**: several modalities of one patient **aligned on the same time
points**: numeric, categorical one-hot and notes (TF-IDF) on MIMIC-III;
cognitive, imaging and methylation features on ADNI.

**Axes**:

- A1a: sinusoidal encoding of the **rank**; the elapsed time is not used. A1b:
  none, the modalities are brought to a common axis.
- A2: linear projection of each modality. Missing values: last value carried
  forward, or a normal value; stays with a feature never observed are excluded.
- A3: Transformer encoder per modality, then cross-attention from each modality
  to each other one. A4: **none**: the embedding is one vector per time step,
  read by a downstream LSTM.
- A5a: early fusion in a modality. A5b: **T1 then T4**: a common grid is a
  prerequisite of the cross-attention.
- A6: none.
- A7a: whole stay, the 200 most recent time points. A7b: a decoder predicts the
  last two time points from the previous ones (squared error), then it is
  dropped. A7c: pretraining, then frozen encoder.
- A7d: **by patient**: 70% of MIMIC-III (40% of ADNI) to train the embedding, the
  rest for the downstream task, itself split 70/30, stratified and repeated.
- A8: none.

**Objective, supervision, cost**: self-supervised, then a supervised model on the
embedding. Quadratic in the length; `K(K-1)` cross-attentions for `K` modalities.

**Reported strengths and limits** (source: the paper):

- LSTM on embeddings against LSTM on raw data, F1 / AUC: length of stay 0.657 /
  0.704 against 0.548 / 0.607; mortality 0.607 / 0.691 against 0.538 / 0.623.
- The gain depends on the downstream model: a random forest does better on raw
  data for length of stay (0.650 against 0.609).
- Without cross-attention, the AUC falls to 0.665 (length of stay) and 0.658
  (mortality). The categorical modality **alone** nearly equals the full model:
  0.693 and 0.683 (Table 4).

**Own analysis**: the last result weakens the case for fusion on these data. The
separation is one of the clearest of the cards: the individuals who train the
embedding are not those who evaluate it.
**Paper and code differ** (notebook read, not run): the padding mask is computed
**after** the position encoding is added, so most padded steps are not masked;
the decoder receives the target values without the shift described in the paper,
so each step can see the value it must predict; a dense layer is added after the
concatenation.

**Backbone mapping**:

- **Model: extends.** Several encoders, an output per entity, a dataset aligned on
  a common axis (`TrajectoryPool.to_tensor` is close to it).
- **Training: extends.** Last time points as targets, frozen-encoder stage.

**Trajectories**: yes, T4 on a T1 grid, so exact times are lost. Absent modality:
paper silent.

**Interval and state**: paper silent.

**Sources opened**: arXiv PDF v2 (full text) and LaTeX source; notebook
`CAAT-EHR.ipynb`, licence file.

### M-08 - MBD benchmark (fusion baselines on several sources)

**Family**: benchmark: known encoders, one per source, with three fusions.

**Reference**: Mollaev et al. *Multimodal Banking Dataset: Understanding Client
Needs through Event Sequences*. 2024 preprint.
[arXiv:2409.17587](https://arxiv.org/abs/2409.17587) (v2).

**Implementation**: [Dzhambo/MBD](https://github.com/Dzhambo/MBD) (PyTorch, last
push 2025-03-03). **No licence file.** The cross-attention model is not in it.

**Data assumed**: three asynchronous **event** sequences per client (bank
transactions, geolocation, dialogues given as embeddings), 2.2 million clients;
a second dataset, Datafusion, with transactions and clicks (22,000 clients).

**Axes**:

- A1: time as one feature among others. A2: categorical embeddings and numeric
  values per event.
- A3 and A4: GRU with last state (supervised, or CoLES); TabBERT and TabGPT with
  four poolings (min, max, mean, standard deviation); hand-crafted aggregates;
  mean or last vector for dialogues.
- A5a: early fusion. A5b: **T5** ("blending", weighted sum of predictions),
  **T3** ("late", concatenated vectors) and **T4** ("early", CrossTransformer).
- A6: none.
- A7a: the history before a month predicts the purchases of that month. A7b:
  supervised, or a pretraining per source, plus a **matching** task: find, from
  the sequence of one source, the client's sequence in another source
  (contrastive InfoNCE on two GRU, the two sources of a client being the positive
  pair). A7c: frozen encoders with boosting, or joint supervised training.
- A7d: **by client**, 5 folds.
- A8: aggregates with gradient boosting, a strong baseline.

**Objective, supervision, cost**: the cost is that of the chosen encoders, linear
for GRU.

**Reported strengths and limits** (source: the paper):

- Fusion gains are small. Supervised GRU, transactions alone 0.819, with the two
  other sources 0.824; TabGPT 0.802, then 0.808 (Table 3). None on Datafusion
  with GRU (0.712, then 0.703).
- Fusion compared (Table 5): see section 2, A5b.
- Matching (Table 4): recall at 100 of 0.303 from transactions to geolocation,
  almost 0 with dialogues.
- The authors report that some sources are missing for many clients (46% of them
  have dialogues).

**Own analysis**: the benchmark says more about the encoders than about the
fusion, since the encoder changes the ranking of the strategies. The text claims
that blending is always the lowest, which its Table 5 contradicts.
**What the paper does not say, seen in the code**: an absent source becomes a
**vector of zeros**, with no indicator (`late_fusion.py`: outer join, then zeros
in place of missing values).

**Backbone mapping**:

- **Model: extends.** `RNNSequenceEncoder` fits for each source; missing are the
  set of encoders, the joining module, the alignment of individuals and the mark
  for absent sources. The current encoders already return zeros for a sequence of
  length 0, which reproduces the behaviour of this code.
- **Training: extends.** Matching needs two sequences of one individual in one
  item, and in-batch negatives. The supervised part needs only a loss.

**Trajectories**: yes, T3, T4 and T5 compared. Absent sequences: frequent, zeros
in the code.

**Interval and state**: paper silent.

**Sources opened**: arXiv PDF v2 (full text; Table 5 on the page image), LaTeX
source; `late_fusion.py`, `mm_supervised.py`, datasets and configurations.

### M-09 - Multidomain sequence analysis (joint typologies)

**Family**: training-free, distance-based; no encoder.

**Reference**: Ritschard, Liao, Struffolino. *Strategies for Multidomain Sequence
Analysis in Social Research*. Sociological Methodology 53(2), 288-322, 2023,
[doi:10.1177/00811750231163833](https://doi.org/10.1177/00811750231163833).
Opened copy: [Geneva archive](https://archive-ouverte.unige.ch/unige:168320).

**Implementation**: R package [TraMineR](https://cran.r-project.org/package=TraMineR)
(GPL-2 or GPL-3), and WeightedCluster. Code not compared.

**Data assumed**: several **state** sequences per individual (domains such as
work, family, housing) on the **same regular** time grid.

**Axes**:

- A1: position on the grid; durations count through the alignment costs of the
  chosen distance. A2: one categorical state per position and domain; a missing
  state is a state of its own.
- A3, A4, A6: none.
- A5b: four strategies. **IDCD**: cross the states of all domains in one alphabet
  (T1 in our terms). **CAT**: derive the costs of that alphabet by adding the
  costs of the domains. **DAT**: add the distances of the domains (**T6**; TanaT
  has it in `AggregationTrajectoryMetric`). **CombT**: cluster each domain, then
  cross and merge the clusters.
- A7: nothing is learned, hence no separation of data; clusterings are compared
  on the whole sample.
- A8: this is the method: distances between trajectories, then clustering.

**Objective, supervision, cost**: unsupervised. `n(n-1)/2` distances, 1.8 million
for the 1,903 individuals of the example, computed in less than a minute.

**Reported strengths and limits** (source: the paper):

- CAT assumes that the domains are independent state by state, DAT that they are
  independent as trajectories. The simulated distortion of additive costs grows
  with the association between domains, from 0.2 to 11.7 (Appendix C).
- On Swiss life courses (ages 11 to 61; housing, work, civil status), CAT and DAT
  are almost identical (correlation 0.99) and differ from IDCD; the Rand index
  between 4-cluster partitions is 0.79 for IDCD and CAT, 0.63 for IDCD and DAT.
- The authors recommend IDCD unless the domains are independent. Its alphabet
  grows quickly: 229 combined states observed for 3 domains.

**Own analysis**: it is the only card designed for several state sequences, and it
gives a warning that applies to T3 as well: a fusion that only adds separate
domain contributions does not see their association. Vectors can be derived from
the distances by principal coordinates, but have no formula for a new individual
without an extra step.

**Backbone mapping**:

- **Model: out.** No encoder: the method works on distances, which TanaT metrics
  provide. It stays useful as an A8 baseline and to compare typologies.
- **Training: out.** Nothing is trained.

**Trajectories**: yes, this is its subject: T1 (IDCD, CAT), T6 (DAT), and
clustering per domain (CombT). Absent domain: not discussed; individuals with
fewer than 36 valid states were dropped.

**Interval and state**: **state** sequences are the native input. Intervals that
overlap or leave gaps would need extra states.

**Sources opened**: paper PDF (full text, Appendices C and D); CRAN page of
TraMineR.

### M-10 - RETAIN (reverse time attention)

**Family**: interpretable attention over visits, two recurrent networks.

**Reference**: Choi, Bahadori, Kulas, Schuetz, Stewart, Sun. *RETAIN: An
Interpretable Predictive Model for Healthcare using Reverse Time Attention
Mechanism*. NIPS 2016. [arXiv:1608.05745](https://arxiv.org/abs/1608.05745) (v4).

**Implementation**: [mp2893/retain](https://github.com/mp2893/retain) (Theano, last
push 2017-11-04). Licence: **BSD-3-Clause**.

**Data assumed**: **event** sequence of visits, each a multi-hot vector of codes
(diagnoses, medications, procedures).

**Axes**:

- A1a: none in the main model, only the order of the visits. Appendix A adds the
  log of the days since the first visit to the input of the recurrent networks.
  A1b: none.
- A2: linear embedding of the multi-hot vector (sum of code embeddings).
- A3: two GRU that read the visits **from the last to the first** and give one
  scalar weight per visit (softmax) and one weight per dimension (`tanh`). The
  visit embeddings themselves are not contextualised.
- A4: **weighted sum** of the visit embeddings with these two weights.
- A5a: early fusion in the multi-hot vector. A5b: none, all code types are put in
  the visit. A6: none.
- A7a: the 18 months **before the diagnosis date** of cases; about 10 controls
  per case, matched on sex, age and location, cut at the date of their case. A7b:
  supervised, cross-entropy; a second task predicts the codes of the next visit
  at every step. A7c: one stage.
- A7d: **by patient**, 75/10/15.
- A8: none.

**Objective, supervision, cost**: supervised. Linear for one prediction per
sequence; for one prediction per visit, the reversed pass is redone at each step.

**Reported strengths and limits** (source: the paper):

- Heart failure, 263,683 patients (Table 2): AUC 0.8705 against 0.8706 for a GRU
  and 0.7900 for logistic regression. The aim is interpretability at equal
  accuracy.
- The score before the final softmax splits into one contribution per code and
  per visit (Equation 5).
- The timestamp input adds only about 0.003 of AUC (Appendix A).
- For the codes of the next visit, the plain GRU is slightly better, and an MLP on
  the last ten visits comes close (Appendix C, Table 4).

**Own analysis**: an aggregation that is worth having for care pathways, since it
explains the vector it produces. The training set is a matched case-control one
with windows placed relative to the event, the situation in which Yuan et al.
describe a temporal bias (section 2).
**Paper and code differ**: the code multiplies the output of both GRU by 0.5
before computing the weights, and its default split is 70/10/20.

**Backbone mapping**:

- **Model: fits.** A `SequenceEncoder` subclass with a linear entity encoder and
  its own `forward`. The reversal must keep the padding at the end, and the
  weights need another way out than the return value.
- **Training: extends.** The loss is the caller's, but the 18-month window, the
  date given to controls and the matching have no support.

**Trajectories**: not handled. Several kinds of codes are flattened in the visit.
Absent sequences: paper silent.

**Interval and state**: paper silent; visits are points.

**Sources opened**: arXiv PDF v4 (Sections 2 to 4, Appendices A to C) and LaTeX
source; `retain.py`.

### M-11 - Med2Vec (code and visit embeddings)

**Family**: shallow embeddings of entities learned from their neighbours.

**Reference**: Choi, Bahadori, Searles, Coffey, Sun. *Multi-layer Representation
Learning for Medical Concepts*. KDD 2016, pp. 1495-1504,
[doi:10.1145/2939672.2939823](https://doi.org/10.1145/2939672.2939823).
[arXiv:1602.05568](https://arxiv.org/abs/1602.05568) (v1).

**Implementation**: [mp2893/med2vec](https://github.com/mp2893/med2vec) (Theano,
last push 2018-04-21). Licence: **BSD-3-Clause**.

**Data assumed**: ordered **event** sequence of visits, each a set of codes, and
demographic features.

**Axes**:

- A1: none, only the order of the visits.
- A2: `ReLU` of a linear map of the multi-hot vector; the code embeddings are kept
  non-negative, so that each dimension can be read.
- A3 and A4: **none**. The output is one vector per visit, not per sequence.
- A5a: early fusion. A5b: none.
- A6: demographics concatenated **inside the visit encoder**, before its second
  layer.
- A7a: each visit with its neighbours in a window of at most 5 visits; patients
  with fewer than 2 visits are excluded. A7b: two losses added: predict the codes
  of the neighbouring visits, and predict codes of the same visit from one
  another (Skip-gram). A7c: one joint stage, then frozen embeddings.
- A7d: 4 parts to learn the embeddings, 1 part held out for evaluation, itself
  split 4:1. **Unit not stated.**
- A8: close to it: two layers, no sequence model.

**Objective, supervision, cost**: self-supervised. Linear in the number of
visits, quadratic in the number of codes per visit.

**Reported strengths and limits** (source: the paper; 550,339 patients of a
children's hospital):

- Best recall for the codes of the next visit, and robust to hyperparameters
  (Section 4).
- For grouping codes in known categories, GloVe is clearly better: normalised
  mutual information 0.42 against 0.23 on diagnoses, same order for medications
  and procedures (Table 3).
- Medications are less well represented, according to the experts consulted.

**Own analysis**: it shows that an entity encoder can be pretrained from context,
where `EntityAutoencoder` only uses the entity itself.
**Paper and code**: same model; the code adds an L2 penalty.

**Backbone mapping**:

- **Model: fits.** An `EntityEncoder` subclass; `MLPEntityEncoder` is close, but
  ends with a linear layer, without the final `ReLU`, and adds the static
  features at its input.
- **Training: extends.** `EntityDataset` gives isolated rows. The loss needs the
  neighbours of an entity in its own sequence, and pairs of codes in a row.

**Trajectories**: not handled; code types are mixed in the visit. Paper silent on
absent sequences.

**Interval and state**: paper silent. Neighbour prediction only needs an order,
so it carries over to intervals and states (ours).

**Sources opened**: arXiv PDF v1 (full text) and LaTeX source; `med2vec.py`.

### M-12 - BEHRT (BERT on diagnoses)

**Family**: Transformer encoder, masked pretraining.

**Reference**: Li, Rao, Solares, Hassaine, Ramakrishnan, Canoy, Zhu, Rahimi,
Salimi-Khorshidi. *BEHRT: Transformer for Electronic Health Records*. Scientific
Reports 10, 7155, 2020,
[doi:10.1038/s41598-020-62922-y](https://doi.org/10.1038/s41598-020-62922-y).
Read copy: [arXiv:1907.09538](https://arxiv.org/abs/1907.09538) (v1).

**Implementation**: [deepmedicine/BEHRT](https://github.com/deepmedicine/BEHRT)
(PyTorch, last push 2023-04-06). Licence: **MIT**.

**Data assumed**: **event** sequence of diagnosis codes grouped in visits (301
codes, primary care and hospital records merged), age at each visit.

**Axes**:

- A1a: **age** embedding and rank of the visit (sinusoidal). A1b: none, the gap
  between visits is only visible through age.
- A2: one token per diagnosis, plus CLS and SEP tokens.
- A3: Transformer encoder, 6 layers, 12 heads, width 288.
- A4: the first token (CLS).
- A5a: diagnosis, age, visit rank and an alternating visit segment (A or B), all
  **summed**. A5b: none. A6: none.
- A7a: **one random cut per patient**: the visits before it are the input, what
  follows gives the labels (next visit, 6 months, 12 months); patients without
  enough follow-up are excluded. A7b: masked codes, then supervised multi-label.
  A7c: pretraining, then fine-tuning.
- A7d: **by patient**, 80/10/10. Whether test patients were removed from the
  pretraining data is **not stated**.
- A8: none.

**Objective, supervision, cost**: self-supervised then supervised. Quadratic in
the number of tokens.

**Reported strengths and limits** (source: the paper; 1.6 million patients of
CPRD):

- Average precision for the next visit, 6 and 12 months: 0.462, 0.525 and 0.506,
  against 0.360, 0.393 and 0.393 for Deepr and 0.382, 0.417 and 0.413 for RETAIN.
- The authors present the sum of embeddings as extensible to other concepts
  (medications, tests).

**Own analysis**: the reference design for care pathways, but time is reduced to
age and rank.
**Paper and code differ**: in the code, masking applies to all tokens, CLS and SEP
included, and random replacements are drawn from the whole vocabulary, special
symbols included. The code keeps the **most recent** tokens of long records.

**Backbone mapping**:

- **Model: extends.** For the sequence vector, a `SequenceEncoder` subclass is
  enough: visit rank and segment can be derived from equal timestamps, age from
  T0 set at birth, the CLS token is internal. Masked pretraining needs an output
  per entity, which the interface does not give.
- **Training: extends.** Masked targets; random cut and future window as labels;
  multi-label targets (`SequenceDataset` gives one static label). `max_len` keeps
  the **start** of the sequence, the opposite of BEHRT.

**Trajectories**: not handled as such. The authors' extension would be a merged
stream (T2). Absent sequences: paper silent.

**Interval and state**: paper silent.

**Sources opened**: arXiv PDF v1 (methods and results) and LaTeX source; model,
masking and dataset files, pretraining notebook.

### M-13 - CEHR-BERT (time tokens between visits)

**Family**: Transformer encoder, time as tokens and as embeddings.

**Reference**: Pang, Jiang, Kalluri, Spotnitz, Chen, Perotte, Natarajan.
*CEHR-BERT: Incorporating temporal information from structured EHR data to improve
prediction tasks*. ML4H 2021,
[PMLR 158:239-260](https://proceedings.mlr.press/v158/pang21a.html).
[arXiv:2111.08585](https://arxiv.org/abs/2111.08585) (v1).

**Implementation**: [cumc-dbmi/cehrbert](https://github.com/cumc-dbmi/cehrbert)
(PyTorch, active). Licence: **MIT**.

**Data assumed**: **event** sequence of codes (conditions, procedures,
medications) grouped in visits, in the OMOP format.

**Axes**:

- A1a: three ways at once. (1) A **time token** between two visits: `W0` to `W3`
  for weeks under 28 days, `M1` to `M11` for months under a year, `LT` beyond;
  (2) a sine embedding of the calendar date; (3) the same for age (after
  Time2Vec). A1b: discretized gap.
- A2: one token per code; `VS` and `VE` tokens mark the start and end of a visit.
- A3: Transformer encoder, 5 layers, 8 heads, width 128.
- A4: a bidirectional LSTM on top of the outputs, for prediction.
- A5a: concatenation of code, date and age, then a linear layer; visit segment
  added. A5b: none. A6: none (age is given per token).
- A7a: a random slice of 300 tokens for pretraining; for prediction, an
  observation window, a hold-off window and a prediction window around an index
  event. A7b: masked codes, plus prediction of masked **visit types** by a small
  decoder. A7c: pretraining, then fine-tuning.
- A7d: 4 folds, 75/10/15. **Unit not stated**, nor whether test patients were
  removed from the 2.4 million used for pretraining.
- A8: none.

**Objective, supervision, cost**: self-supervised then supervised. Quadratic, and
the added tokens lengthen the sequence.

**Reported strengths and limits** (source: the paper):

- Best of seven models on four tasks (Table 3): for heart failure
  after diabetes, AUC 80.7 and PR-AUC 32.3, against 77.5 and 27.1 for BEHRT.
- Ablations on that task (Table 4): PR-AUC 30.6 with the BEHRT representation (separator
  instead of time tokens), 28.2 without date and age. Summing the embeddings
  instead of concatenating them is worse on the four tasks.
- Not uniform: on readmission, the model without date and age is slightly better.
- Limit stated: added tokens push old records out of the context window.

**Own analysis**: time tokens need no change to the attention and carry over to
any Transformer. Their bins are a hyperparameter tied to the domain.
**Paper and code differ** (current version of the repository, later than the
paper): a rank embedding is concatenated with date and age, the segment is added
after the linear layer rather than before, and no visit type prediction was found
in the PyTorch model.

**Backbone mapping**:

- **Model: extends.** Time tokens can be inserted inside a subclass, from
  `temporal`. Masked pretraining needs an output per entity. The visit must be
  recovered from equal dates or given as a feature.
- **Training: extends.** Masked targets, random slices, three-window labelling.

**Trajectories**: not handled: the three domains are merged in one stream (T2
without an embedding of the origin). Absent sequences: paper silent.

**Interval and state**: a visit has a start and an end token, a way to write an
interval in a stream of events, but its duration is not encoded.

**Sources opened**: arXiv LaTeX source (full text, appendix on tasks);
`hf_cehrbert.py`, data collator, README.

### M-14 - MOTOR (time-to-event pretraining)

**Family**: causal Transformer pretrained on thousands of survival tasks.

**Reference**: Steinberg, Fries, Xu, Shah. *MOTOR: A Time-To-Event Foundation Model
For Structured Medical Records*. 2023.
[arXiv:2301.03150](https://arxiv.org/abs/2301.03150) (v4).

**Implementation**: [som-shahlab/femr](https://github.com/som-shahlab/femr)
(PyTorch, active). Licence: **Apache-2.0**. Pretrained weights exist, under a
research-only agreement.

**Data assumed**: **event** sequence of codes with timestamps (diagnoses,
laboratory tests, medications, procedures, visits).

**Axes**:

- A1a: **rotary position embedding computed on the age in days** instead of the
  rank. A1b: continuous time in the attention.
- A2: one embedding per code.
- A3: causal Transformer with local attention (512 tokens), sequences up to
  16,384 events, 143 million parameters.
- A4: none: one vector per event, which summarises the past; the vector at the
  prediction date is the representation.
- A5a: one token per code. A5b: none. A6: demographics are not described as a
  separate input.
- A7a: whole record; every event is a prediction date. For evaluation, one date
  per patient: the end of a random visit after a year of history. A7b:
  **survival**: time to the next occurrence of each of 8,192 codes, with a
  piecewise exponential likelihood that handles **censoring**; codes chosen by
  conditional entropy. A7c: pretraining, then a linear probe or fine-tuning.
- A7d: **by patient**, 70/15/15 with a **hash of the identifier**, common to
  pretraining and evaluation; plus a test on later data and one on another site.
- A8: none.

**Objective, supervision, cost**: self-supervised. Local attention avoids the
quadratic cost; sparse targets keep the 8,192 tasks tractable. Up to two GPU
weeks.

**Reported strengths and limits** (source: the paper):

- C statistic on six target diseases (Table 1): 0.80 to 0.89 on EHR
  data, against 0.73 to 0.84 for random survival forests, the strongest baseline
  there. Best on the 6 tasks of both databases.
- Survival pretraining beats next-code prediction on the 6 tasks, significantly
  on 4 (Table 2). Without pretraining, the model falls below the baselines on some tasks.
- With 5% of the target labels, little is lost; with less pretraining data, much.
- All models lose accuracy on later data, MOTOR less (Appendix).
- Stated limits: cost, subsampled censored cases, death treated as censoring.

**Own analysis**: the most careful separation of the cards. Its objective fits
care pathways, where individuals are followed for unequal durations.
**Paper and code differ** (current version of the repository, later than the
paper): one layer out of two is recurrent, not attention; age and delay since the
previous event, normalised, can also overwrite some hidden dimensions (option
`use_normed_ages`, off by default, on in the MOTOR tutorial).

**Backbone mapping**:

- **Model: extends.** An output per entity. Time is available in `temporal` with
  T0 at birth; the rest is internal to a subclass.
- **Training: extends.** Targets are times to future events per entity, with
  censoring, which no dataset produces.

**Trajectories**: not handled: all codes are merged in one stream. The authors
note that missing data simply gives no code.

**Interval and state**: visits **overlap** in their data, so they give up visit
segments and write visits as events. Durations are not discussed.

**Sources opened**: arXiv LaTeX source v4 (full text, appendices); `transformer.py`,
`tasks.py`, `processor.py`, `splits.py`, tokenizers.

### M-15 - EBCL (contrast around an index event)

**Family**: contrastive pretraining of a Transformer on observation triplets.

**Reference**: Jeong, Oufattole, McDermott, Balagopalan, Jangeesingh, Ghassemi,
Stultz. *Event-Based Contrastive Learning for Medical Time Series*. MLHC 2024,
PMLR 252. [arXiv:2312.10308](https://arxiv.org/abs/2312.10308) (v4).

**Implementation**: [mit-ccrg/EBCL](https://github.com/mit-ccrg/EBCL) (PyTorch, last
push 2024-02-08). Licence: **MIT**.

**Data assumed**: irregular **events** `(time, variable, value)`, numeric or
categorical; at least one index event per individual.

**Axes**:

- A1a: learned embedding of the time **relative to the index event**, in days,
  divided by its standard deviation. A1b: set of observations.
- A2: variable name, and numeric or categorical value; the embeddings are summed.
- A3: Transformer encoder, 2 layers, width 32. A4: attention-weighted sum, then a
  linear layer.
- A5a: **one token per observation**, as in STraTS (M-02). A5b and A6: none.
- A7a: up to 512 observations **before** and 512 **after** an index event
  (admission, hypotension, ventilation), at least 16 on each side. A7b:
  **contrastive** (CLIP loss): the windows before and after the same event attract
  each other, those of other events repel. A7c: pretraining, then fine-tuning or
  linear probe; the classifier receives one or both window vectors.
- A7d: **by patient**, 80/10/10. Outcomes must occur at least one day after the
  window.
- A8: none.

**Objective, supervision, cost**: self-supervised, then supervised. Quadratic in
the window length.

**Reported strengths and limits** (source: the paper):

- Heart failure cohort, 107,268 patients, AUC (Table 3): readmission
  71.7, one-year mortality 82.4, length of stay 91.0; the same model without
  pretraining gives 70.3, 81.5 and 88.7.
- With frozen embeddings, the gap with order-based contrast is small on
  readmission (65.4 against 65.0) and large on length of stay (71.7 against 58.8; Table 4).
- The event matters: outpatient visits as index, or windows moved away from the
  event, lose 0.5 to 1.3 points (Table 7).
- On MIMIC-IV, the best scores are not marked significant for ventilation.
- Stated limit: choosing the event needs domain knowledge.

**Own analysis**: the closest published method to the windows of case-crossover,
with the opposite contrast (section 2). In Table 5, two baselines (OCP and
STraTS) have identical figures for ventilation, which looks like a copy error.
**Paper and code differ**: the paper puts the index event in the window **after**,
the code in the window **before** (`date <=`); the code keeps data up to one day
after discharge, the paper says before discharge. By default the code draws all
admissions, so two admissions of one patient can be negatives of each other,
while Appendix A describes negatives as coming from other patients.

**Backbone mapping**:

- **Model: fits**, if the pool holds one row per observation, with the variable as
  a categorical feature: a token is then an entity, and the model is a
  `SequenceEncoder` subclass called on each window. With one column per variable,
  the additions 1 to 3 of M-02 apply.
- **Training: extends.** Windows bounded by an index event, returned in pairs, and
  in-batch negatives. T0 can mark the event.

**Trajectories**: not handled: laboratory tests, diagnoses and medications share
one stream. The index event could come from another sequence (ours). Absent
sequences: paper silent.

**Interval and state**: ventilation is an interval, used only through its start.
Paper silent otherwise.

**Sources opened**: LaTeX source of the arXiv version (full text, appendices);
`ebcl_model.py`, `triplet_transformer.py`, `ebcl_dataloader.py`.

### M-16 - NSCCS (neural self-controlled case series)

**Family**: within-individual comparison, conditional likelihood of a point
process.

**Reference**: Zhang, Kuang, Peissig, Page. *Adverse drug reaction discovery from
electronic health records with deep neural networks*. ACM CHIL 2020,
[doi:10.1145/3368555.3384459](https://doi.org/10.1145/3368555.3384459). Opened
copy: [PMC7718770](https://pmc.ncbi.nlm.nih.gov/articles/PMC7718770/).

**Implementation**: none linked in the paper, none found by a GitHub search
(2026-12-25). Code not compared.

**Data assumed**: per individual, dated **outcomes** and drug prescriptions turned
into **drug eras**, that is **intervals** of exposure. At each date, a binary
vector says which of the 10 drug classes are active: a **state** sequence,
constant by pieces.

**Axes**:

- A1a: durations: each constant piece weighs by its length. A1b: exact piecewise
  integral, no grid.
- A2: binary exposure vector. A3: **none**: a feed-forward network (1 to 3 layers,
  `tanh`) reads the current exposure, not the history; the authors say that a
  sequence model could replace it. A4: none, no sequence vector.
- A5a: early fusion of the drugs. A5b: exposures to all drugs merged in one state
  (exact version of T1). A6: useless by design, see below.
- A7a: **cases only**, all the pieces of an individual, extended by a risk window
  (0 to 6 months, or lasting). A7b: the rate of an outcome is
  `exp(alpha_p + f(exposure))`, with `alpha_p` specific to the individual.
  Replacing `alpha_p` by its best value removes it: what remains compares **when**
  the outcomes of one individual occur, given their number. A7c: one stage.
- A7d: 10,000 patients kept for early stopping; no test individuals, since the
  evaluation ranks drug and outcome **pairs** against a reference list. The best
  settings are chosen by leaving one outcome out.
- A8: none.

**Objective, supervision, cost**: supervised by the outcomes. Linear in the number
of pieces of the cases.

**Reported strengths and limits** (source: the paper; 327,842 patients, 53 pairs):

- Median AUC 0.70, best 0.77 over 60 settings (Section 4.2.5), significantly above
  the linear self-controlled model. The **same network without individual
  baselines is much lower** (Figure 2).
- The length of the risk window matters: best at 6 months, worse when the effect
  is assumed to last.
- Cutting a record at gaps of 2 years, each part with its own baseline, improves
  the best AUC to 0.83.
- Stated limit: confounders that vary over time are not controlled.

**Own analysis**: with one outcome per individual, the loss is a softmax over the
pieces of his record, weighted by their durations: the same form as the
**matched** task of case-crossover (section 2), with the whole record as control
instead of one earlier window. It therefore also uses time after the outcome,
which case-crossover does not.

**Backbone mapping**:

- **Model: fits.** The network is an `MLPEntityEncoder` applied to a state
  sequence, or any `SequenceEncoder` as `f`. The method gives no embedding by
  itself.
- **Training: extends.** The loss needs all the pieces of an individual together,
  their durations and the outcomes in each. Overlapping drug eras must first be
  cut in constant pieces.

**Trajectories**: two sequences (exposures, outcomes) with different roles: input
and target. Not a fusion. Absent sequences: an individual without outcome is left
out, by design.

**Interval and state**: **yes, native**: intervals with overlaps become a state
sequence, and durations enter the loss.

**Sources opened**: full text through the PMC service (XML; equations read in it),
no page image.

### M-17 - ZiMM (French claims, attention in the day, then LSTM)

**Family**: attention over the codes of a day, recurrent encoder, specific output
model.

**Reference**: Kabeshova, Yu, Lukacs, Bacry, Gaiffas. *ZiMM: a deep learning model
for long term and blurry relapses with non-clinical claims data*. J. Biomed.
Inform. 110, 103531, 2020,
[doi:10.1016/j.jbi.2020.103531](https://doi.org/10.1016/j.jbi.2020.103531). Read
copy: [arXiv:1911.05346](https://arxiv.org/abs/1911.05346) (v3).

**Implementation**: the repository named in the paper
(`github.com/stephanegaiffas/zimm`) no longer exists (404 on 2026-12-25). Code not
compared, licence unknown.

**Data assumed**: French claims (SNIIRAM): drugs, diagnoses and procedures, each
with a code, a **start and an end** (equal, except for hospital stays); several
codes per day, irregular days.

**Axes**:

- A1a: two integers in days, each with a learned embedding: the **distance to the
  index date** (the surgery) and the **duration** of the stay. A1b: none, only
  days with events are kept.
- A2: one embedding table per kind of code (codes seen at least 50 times), then
  **attention over the codes of a day**, insensitive to their order.
- A3: LSTM, 64 units (GRU and others compared). A4: one vector for the sequence.
- A5a: concatenation of the vectors of a day. A5b: **T1 without loss**: three
  kinds of codes encoded apart, then aligned day by day.
- A6: age at surgery, embedded and concatenated **after** the LSTM.
- A7a: up to 50 days with events before the surgery; the target covers the next 18
  months. A7b: supervised: counts of relapse signs in 18 buckets, with a
  zero-inflated mixture of multinomial distributions. A7c: one stage.
- A7d: **by patient**, random 70/15/15; the authors checked that the labels and
  main codes are distributed alike.
- A8: none.

**Objective, supervision, cost**: supervised. Linear in the number of days.

**Reported strengths and limits** (source: the paper; 138,976 men):

- Mean average precision over the buckets 0.306, against 0.25 for boosting on
  counts per 60 days and 0.21 for a plain LSTM (Table 2).
- Ablations (Table 5, test values): Transformer encoder 0.287, convolution 0.234, mean
  instead of attention 0.297, no time and duration embeddings 0.300, default
  0.304. Records of 100 days do not help (0.300).
- Announced extension: several kinds of relapse, clinical data.

**Own analysis**: most ablations differ by less than 0.01 and no variability over
seeds is given, so the value of the duration embedding is not established. The
cohort keeps only patients alive and followed for 18 months, a condition on the
future.

**Backbone mapping**:

- **Model: extends.** Three groups of codes with their own tables and attention:
  the entity encoder needs the column groups (`feature_dims`), or a trajectory
  input aligned by day. The LSTM with late static features is a subclass.
- **Training: extends.** Window before an index date; a target that is a vector of
  counts, whereas `SequenceDataset` gives one scalar label.

**Trajectories**: in effect yes, three sequences aligned on the exact day. An
absent kind of code gives an empty set; the paper does not discuss it.

**Interval and state**: the only card where the **duration of an interval** is
embedded, next to its start. Overlapping stays are not discussed; states neither.

**Sources opened**: arXiv LaTeX source v3 (full text).

### M-18 - TMAE (Transformer autoencoder on claims)

**Family**: sequence autoencoder with a Transformer, used for stratification.

**Reference**: Zeng, Lin, Liu. *Transformer-based unsupervised patient
representation learning based on medical claims for risk stratification and
analysis*. 2021. [arXiv:2106.12658](https://arxiv.org/abs/2106.12658) (v1).

**Implementation**: [2g-XzenG/TMAE-](https://github.com/2g-XzenG/TMAE-) (the
address of the paper, moved; TensorFlow 2, last push 2021-04-26). **No licence
file.**

**Data assumed**: **event** sequence of claims over one year: diagnosis, procedure
and drug codes, kind of claim (inpatient, outpatient, pharmacy), cost, date; age
and sex.

**Axes**:

- A1a: day of the year, as an embedding. A1b: none.
- A2: code embedding with the embedding of its **category**, to help rare codes;
  cost cut in 100 bins; all embeddings of a claim are max-pooled.
- A3: one Transformer layer. A4: the output of the **first token**, which carries
  age and sex: the static context plays the role of a CLS token.
- A5a: early fusion in a claim. A5b: **T2**: the three kinds of claims are merged,
  the kind being embedded. A6: through that first token.
- A7a: whole year. A7b: **sequence autoencoder**: from the patient vector, the
  date and the kind of each claim, rebuild its codes (cross-entropy) and its cost
  (absolute error). A7c: code embeddings pretrained with Med2Vec, then one stage,
  then clustering.
- A7d: **not stated**. The code keeps 20% of patients for early stopping and then
  embeds everyone: no held-out evaluation.
- A8: none.

**Objective, supervision, cost**: unsupervised. Quadratic in the number of claims.

**Reported strengths and limits** (source: the paper; more than 600,000 children
in the source data):

- Separation of four diseases, Calinski-Harabasz index (Table 1): 34.2, against
  12.1 for the T-LSTM autoencoder and 18.9 for the best baseline. Separation of
  three cost levels: 64.2 against 31.2 for PCA, the best baseline.
- Modelling time gives no clear gain on these tasks, according to the authors.
- The variant without the cost loss is better on diseases (36.5).
- Stated limits: no ground truth for the groups, no confidence measure, no
  interpretation.

**Own analysis**: the evaluation measures the compactness of groups defined from
codes or costs that are also inputs. It does not show that the vectors predict
anything.
**Paper and code differ**: the code sums the code embeddings and adds the others,
without max-pooling; it bins costs in about 50 parts of equal **total** cost;
pretrains with Word2Vec, not Med2Vec; and applies the factor `2e-6` to the cost
loss, whereas the printed formula applies it to the code loss. It keeps the first
30 claims.

**Backbone mapping**:

- **Model: fits.** One merged pool, an entity encoder on the claim, a
  `SequenceEncoder` subclass that puts `static` in a first token.
- **Training: fits.** Whole sequences, no window; the decoder and the two losses
  are the caller's, as for M-01. The targets are the input features.

**Trajectories**: yes in substance, strategy T2 on claims that share one schema.
Absent kind of claim: no token; paper silent.

**Interval and state**: paper silent; an inpatient stay is reduced to a date.

**Sources opened**: arXiv PDF v1 (full text; page 6 on the page image);
`TMAE.py`, `train.py`, `DataGenerator.py`.

### M-19 - Time2Vec (learned periodic time vector)

**Family**: time encoding, a component to plug in another model.

**Reference**: Kazemi, Goel, Eghbali, Ramanan, Sahota, Thakur, Wu, Smyth, Poupart,
Brubaker. *Time2Vec: Learning a Vector Representation of Time*. 2019.
[arXiv:1907.05321](https://arxiv.org/abs/1907.05321) (v1).

**Implementation**: the address given in the paper (`borealisai/Time2Vec`) returns
404. Unofficial:
[ojus1/Time2Vec-PyTorch](https://github.com/ojus1/Time2Vec-PyTorch) (last push
2023-02-12). Licence: **MIT**.

**Data assumed**: a scalar time `t` per entity: absolute, since the start, or
since the last event. Tested on **event** sequences (one type per event).

**Axes**:

- A1a: a vector of size k+1: one **linear** term `w0 t + p0`, then k **sines**
  `sin(wi t + pi)`. Frequencies and phases are learned. A1b: none.
- A2: none described; the vector replaces the raw time as an **input**, next to
  the other features.
- A3, A4: those of the host model (LSTM, or two time-aware LSTMs, TLSTM1 and
  TLSTM3).
- A5a: concatenation. A5b, A6: none.
- A7a: whole sequence. A7b: that of the host: classification, or type of the next
  event given its date. A7c: one stage. A7d: 75/25 on the synthetic set; unit
  **not stated** for the others.
- A8: none.

**Objective, supervision, cost**: supervised. Negligible cost, linear in length.

**Reported strengths and limits** (source: the paper; results are given in figures
only, there is no table of scores to quote):

- Against the raw time in an LSTM, on five datasets: better "in most cases" and
  never worse (Figure "Comparing LSTM+T and LSTM+Time2Vec").
- Sine beats sigmoid, tanh, ReLU, mod and triangle; learned frequencies beat fixed
  ones and the positional encoding (both on Event-MNIST).
- The linear term helps with TLSTM3 on CiteULike, not on Event-MNIST.
- On a synthetic set, the period of 7 days is recovered, and 14 when the unit of
  time changes: the model class is invariant to rescaling.
- Optimizing sines is known to be hard; the authors met the problem only on the
  synthetic set.

**Own analysis**: the most reusable brick of axis A1a: M-13 and M-24 use close
forms. Invariance concerns what the model **can** represent, not the training:
with times in seconds since 1970, a frequency drawn around 1 turns the sine into
noise. Rescaling, or the initialization of M-20, is needed. A periodic term is
useful only if the calendar matters (season, day of the week): then the time must
be absolute, not counted from T0.
**Paper and code**: not assessed, no code by the authors. The unofficial
layer has the same formula and draws all weights from a standard normal law.

**Backbone mapping**:

- **Model: fits.** A time layer inside an `EntityEncoder` subclass: `temporal` is
  given for each row, and `(*, 2)` can encode start and end. The scale of time is
  a key of `config`.
- **Training: fits.** No strategy of its own. The next-event tasks of the paper
  are those of M-20 and M-21.

**Trajectories**: paper silent. One shared time layer gives the same meaning to a
date in all sequences, which T2 and T4 need (ours).

**Interval and state**: paper silent. To decide: encode start and end, or start
and duration, with one layer or two.

**Sources opened**: arXiv LaTeX source (full text, appendix); the unofficial layer
(`periodic_activations.py`).

### M-20 - Functional time representation (time kernels for self-attention)

**Family**: time encoding derived from a kernel, with a causal Transformer.

**Reference**: Xu, Ruan, Kumar, Korpeoglu, Achan. *Self-attention with Functional
Time Representation Learning*. NeurIPS 2019.
[arXiv:1911.12864](https://arxiv.org/abs/1911.12864) (v1).

**Implementation**: not linked in the paper; the authors' repository is
[StatsDLMathsRecomSys/Self-attention-with-Functional-Time-Representation-Learning](https://github.com/StatsDLMathsRecomSys/Self-attention-with-Functional-Time-Representation-Learning)
(TensorFlow 1, last push 2023-03-24). **No licence file.**

**Data assumed**: **event** sequences, one type per event, irregular dates.

**Axes**:

- A1a: the similarity of two dates is a kernel of their **difference**, written as
  a product of two time vectors. Two families: **Bochner** (cosines and sines
  whose frequencies are sampled from a learned law, or are free parameters,
  "non-para") and **Mercer** (for each frequency, a short Fourier series with
  learned coefficients). A1b: through the kernel, in attention.
- A2: embedding of the type.
- A3: causal self-attention (one or two blocks, one head). A4: the last position.
- A5a: time vector **concatenated** with the event vector, so that queries and
  keys mix both. A5b, A6: none.
- A7a: histories; times are counted **back from the date of the target event**.
  A7b: type of the next event. A7c: one stage.
- A7d: by user 80/10/10 (Stack Overflow); last rating of each user as test
  (MovieLens); by date of the session (Walmart).
- A8: none.

**Objective, supervision, cost**: next event (cross-entropy, negative sampling).
Quadratic in length; 1.5 s per epoch against 17.7 s for an RNN (appendix).

**Reported strengths and limits** (source: the paper, Table 3):

- Stack Overflow, accuracy: Mercer 46.83, Bochner non-para 46.27, TimeJoint (M-21)
  46.30, LSTM 46.03, positional encoding 44.03. The two Bochner variants with a
  learned law are **below** the LSTM (44.89 and 44.67).
- MovieLens, Hit@10: Mercer 82.92, non-para 82.86, positional encoding 82.45.
  Walmart, Hit@10: 14.94, 13.16 and 12.49.
- Frequencies must be initialized on a geometric scale that covers the smallest
  and the largest gaps of the data; random or even spacing is worse (appendix).

**Own analysis**: the non-para variant is Time2Vec without the linear term. The
gains over a good baseline are small on two datasets of three. The initialization
rule is the most useful result for us: it gives a data-driven scale of time. The
date of the target must be known when the vector is computed: acceptable to rank
candidates at a given date, not for a general embedding; the reference date (T0,
end of the window) can replace it.
**Paper and code differ**: periods are initialized from 1 to 10^8 time units on
every dataset, not from the observed gaps; in the Bochner layer, sines and cosines
have separate frequencies and weights; on MovieLens, times are counted from the
first event, not back from the target.

**Backbone mapping**:

- **Model: fits.** The time layer goes in an `EntityEncoder` subclass, the
  attention in a `SequenceEncoder` subclass that returns the last position.
  Training at every position at once would need an output per entity.
- **Training: extends.** One example per prefix, with the next entity as target
  and its date as reference.

**Trajectories**: not handled. An action (view, cart) is concatenated as a
feature. Absent sequences: paper silent.

**Interval and state**: paper silent.

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v1;
`modules.py`, `model.py`, `sampler.py`, `run_so.py`, `util.py`.

### M-21 - Time-dependent event representation (duration changes the token)

**Family**: event embedding conditioned by a duration, with an LSTM.

**Reference**: Li, Du, Bengio. *Time-Dependent Representation for Neural Event
Sequence Prediction*. 2017. [arXiv:1708.00065](https://arxiv.org/abs/1708.00065)
(v4).

**Implementation**: none by the authors found. Unofficial:
[iLampard/time_dependent_rnn](https://github.com/iLampard/time_dependent_rnn)
(TensorFlow 1, last push 2020-02-01). Licence: **Apache-2.0**.

**Data assumed**: **event** sequences with a type and a **duration**, thus close
to **intervals**. Gap and duration are unified: the gap between two events is the
duration of an **idle event** inserted between them.

**Axes**:

- A1a: two ways to mix duration and type. **TimeMask**: an MLP of the log duration
  gives a mask between 0 and 1 that multiplies the event embedding. **TimeJoint**:
  the duration is projected on 30 soft bins (softmax), each bin has an embedding,
  and the result is averaged with the event embedding. A1b: idle event, or the gap
  used as a duration.
- A2: embedding of the type. A3: LSTM. A4: the current state.
- A5a: multiplication or average. A5b, A6: none.
- A7a: whole sequences, or examples of 40 events (music). A7b: next type, plus the
  **next duration as a regularizer** (Gaussian likelihood, or cross-entropy
  between soft bins). A7c: one stage.
- A7d: **by user** 80/10/10 (applications); **by example** (music), so one user
  can be on both sides.
- A8: none.

**Objective, supervision, cost**: next event. Linear in the number of events; idle
events lengthen the sequence.

**Reported strengths and limits** (source: the paper):

- Next application (Table 1), precision at 1: 30.29 without time, 31.03 with raw
  time concatenated, 31.29 TimeMask, 31.30 TimeJoint, 31.53 with the soft-bin
  regularizer. Precision at 5 hardly moves (12.9 to 13.15).
- Next song (Table 2), MAP@5: 11.59 without time, **11.41 with raw time**, 11.82
  TimeJoint, 12.02 with the regularizer.
- TimeJoint is the best on Stack Overflow and on financial data; on MIMIC II no
  use of time helps (figure).

**Own analysis**: gains are small but the lesson is clear: a raw duration
concatenated to the features can hurt, soft bins are safer. The bins are learned,
unlike the time tokens of M-13 and M-32. The idle event is the only treatment met
so far that gives gaps and durations **one** meaning. It suits intervals without
overlap; for contiguous states it adds nothing.
**Paper and code**: not assessed, no code by the authors.

**Backbone mapping**:

- **Model: fits.** With `temporal` in `(B, T, 2)`, the duration is known row by
  row: TimeMask and TimeJoint are `EntityEncoder` subclasses, before
  `RNNSequenceEncoder`. For point events the gap needs the neighbour, so the layer
  goes in the sequence encoder. Idle events are rows added before the encoder.
- **Training: extends.** The type and the duration of the next entity are targets,
  for each prefix or at each position (then with an output per entity).

**Trajectories**: not handled. Idle time has no clear meaning once several
sequences are merged (T2): one sequence can be idle while another is active
(ours). Absent sequences: paper silent.

**Interval and state**: the closest of the A1 methods: durations are the input.
Not said: overlapping intervals, and an event still in progress at the end.

**Sources opened**: arXiv LaTeX source (full text); model file of the unofficial
code (`rnn.py`).

### M-22 - GRU-D (decay towards the mean for missing values)

**Family**: recurrent network made for missing values.

**Reference**: Che, Purushotham, Cho, Sontag, Liu. *Recurrent Neural Networks for
Multivariate Time Series with Missing Values*. Scientific Reports 8, 6085, 2018,
[doi:10.1038/s41598-018-24271-9](https://doi.org/10.1038/s41598-018-24271-9). Read
copy: [arXiv:1606.01865](https://arxiv.org/abs/1606.01865) (v2).

**Implementation**: [PeterChe1990/GRU-D](https://github.com/PeterChe1990/GRU-D)
(first author, presented as a re-implementation; Keras 2, archived, last push
2022-07-25). Licence: **MIT**.

**Data assumed**: irregular **numeric** series, one column per variable, most
values missing (rates of 0.82 on PhysioNet and 0.96 on MIMIC-III).

**Axes**:

- A1a: none. A1b: **decay**. For each variable, `d` is the time since it was last
  observed, and `g = exp(-max(0, W d + b))`. A missing value slides from its last
  observation to the mean of the variable; the hidden state is also multiplied by
  a decay before each update.
- A2: value, **missingness mask** (also fed to the gates) and `d`, per variable.
- A3: GRU. A4: last state.
- A5a: one vector per time point. A5b: four sources of MIMIC-III put side by side
  as variables. A6: paper silent.
- A7a: first 48 hours. A7b: supervised, one or several labels. A7c: one stage.
- A7d: 5-fold cross-validation; unit **not stated** (patient or stay).
- A8: none.

**Objective, supervision, cost**: classification. Linear in length, sequential.

**Reported strengths and limits** (source: the paper):

- Mortality, AUC (Table 2): 0.8527 on MIMIC-III and 0.8424 on PhysioNet, against
  0.8294 for the best non-recurrent baseline on MIMIC-III (random forest) and
  0.8277 on PhysioNet (SVM). GRU fed with mask and gaps: 0.8380 and 0.8155.
- Several labels (Table 1): 0.7123 against 0.7105 (20 diagnosis groups) and 0.8370
  against 0.8249; with 20 groups it wins on 11.
- Ablation (Table 5): input decay alone 0.8345 and 0.8328, state decay alone
  0.8425 and 0.8241.
- The gain needs missingness that is **informative** (tests on synthetic data).

**Own analysis**: later papers do not agree on its rank (see section 6). Two ideas
outlive the cell: the mask as an input, and a delay **per variable** rather than
per entity. Its cost: the mean of each variable, computed on the training part, is
a parameter of the model.
**Paper and code differ**: in the shipped model (`create_grud_model`), the
candidate state goes through a sigmoid (`activation='sigmoid'`; the paper has
tanh), and the last update mixes the new state with the previous state **before**
decay, whereas the paper uses the decayed one.

**Backbone mapping**:

- **Model: extends.** A `SequenceEncoder` subclass, but it needs a mask per
  variable: today a missing value raises an error or is filled without a trace.
  Delays per variable then follow from `temporal` and this mask. Means go in
  `config`. Indicator columns added by the user would be a workaround.
- **Training: fits.** One label per sequence, if the pool is already cut at 48
  hours.

**Trajectories**: by a merged time axis, close to T1 without bins: each source is
a set of columns, missing at the dates of the others. An absent source is then a
variable never observed, which decays to its mean: a natural treatment, but the
paper does not discuss it.

**Interval and state**: paper silent. A state lasts until the next one, so decay
towards a mean would be wrong for it (ours).

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v2;
`grud_layers.py`, `models.py`, `data_handler.py`, README.

### M-23 - Phased LSTM (gates that open by rhythm)

**Family**: recurrent network whose units are updated at their own frequency.

**Reference**: Neil, Pfeiffer, Liu. *Phased LSTM: Accelerating Recurrent Network
Training for Long or Event-based Sequences*. NIPS 2016.
[arXiv:1610.09513](https://arxiv.org/abs/1610.09513) (v1).

**Implementation**:
[dannyneil/public_plstm](https://github.com/dannyneil/public_plstm) (first author;
Theano and Lasagne, last push 2021-05-28). Licence: **Apache-2.0**.

**Data assumed**: long series, regular or not, or streams of sensor **events**
(which pixel changed, when). Dates in continuous time.

**Axes**:

- A1a: the date enters **only through a time gate**. Each unit has a period, a
  phase and an open ratio; the gate rises, falls, then stays closed. A1b: closed
  units keep their state **unchanged**, whatever the number of entities received,
  so the memory does not decay with length.
- A2: numeric vector, or embedding of the pixel.
- A3: LSTM whose cell and output are mixed with the previous ones by the gate. A4:
  last state.
- A5a: early fusion. A5b: audio and video, each at its own rate, have **one
  recurrent layer each, then two shared layers** (between T2 and T3). A6: none.
- A7a: whole sequence. A7b: supervised. A7c: one stage. A7d: random 90/10 for lip
  reading, unit **not stated** (utterance or speaker).
- A8: none.

**Objective, supervision, cost**: classification. Linear and sequential; with an
open ratio of 5%, few units are updated at each step. The saving is counted in
updates; a standard implementation still computes everything.

**Reported strengths and limits** (source: the paper):

- N-MNIST (Table 1), accuracy: 97.28, against 96.93 for a batch-normalized LSTM
  and 95.02 for a CNN; after **one** epoch, 90.32 against 40.87 and 73.81. When
  events are dropped at test time (40% kept instead of 75%): 95.11 against 94.79.
- 159 updates per unit instead of 3153 (Table 1).
- Frequency tasks: for the same number of epochs, the plain LSTM falls near chance
  when the sampling is ten times denser, the Phased LSTM does not (figures).
- Lip reading from video alone, with a network trained on both and with modalities
  hidden at random during training: 81.15% at best.

**Own analysis**: an elegant answer to long and dense sequences, but the gate
knows the **date**, not the gap, and depends on the origin of time: shifting T0
changes the phase of every unit. The range of periods must match the unit of time,
as for M-19. Care pathways, with tens of irregular events, are far from its best
case; M-24 nevertheless finds it above GRU-D on hospital data. Hiding a modality
at random during training is a simple way to get an encoder that accepts absent
sequences.
**Paper and code**: no difference found in the layer (`plstm.py`): leak of 0.001
in training, 0 at test, open ratio 0.05, as in the paper.

**Backbone mapping**:

- **Model: fits.** A `SequenceEncoder` subclass; `temporal` and `mask` are enough.
  The cell must be written step by step, since `nn.LSTM` cannot take a time gate.
  The range of periods is a key of `config`.
- **Training: fits.** Whole sequences, one label.

**Trajectories**: yes on two real streams of different rates, fused in the middle
of the network. The shared layers read both at any date, which requires merging
the time axes: the backbone has no module for it. Absent sequence: zeros, learned
by hiding modalities during training.

**Interval and state**: paper silent.

**Sources opened**: arXiv LaTeX source (full text); `plstm.py`, README.

### M-24 - mTAN (attention from reference dates)

**Family**: attention over time as a learned interpolation, then a recurrent
network.

**Reference**: Shukla, Marlin. *Multi-Time Attention Networks for Irregularly
Sampled Time Series*. ICLR 2021.
[arXiv:2101.10318](https://arxiv.org/abs/2101.10318) (v2).

**Implementation**: [reml-lab/mTAN](https://github.com/reml-lab/mTAN) (PyTorch,
last push 2021-06-08). Licence: **MIT**.

**Data assumed**: irregular **numeric** series, several variables observed at
different dates.

**Axes**:

- A1a: several learned time vectors, each a linear term plus sines (the form of
  M-19). A1b: **attention over reference dates**. The query is a reference date,
  the keys are the dates of observation, the values are the observations. Weights
  depend on time only, and each variable is averaged over **its own** observed
  points.
- A2: values scaled to [0, 1]; missing values are left out of the softmax.
- A3: attention, then a GRU on the regular sequence obtained. A4: last state of
  the GRU (mTAND-Enc). mTAND-Full is a variational autoencoder with one latent
  vector per reference date.
- A5a: one weight per variable, then a linear mix. A5b, A6: none.
- A7a: whole record. A7b: classification, plus reconstruction for the Full
  version. A7c: one stage, with a weight between the two losses.
- A7d: random 80/20, with a fifth of the training part for validation, **by
  record**; patients are not mentioned.
- A8: none.

**Objective, supervision, cost**: supervised, or joint. Length times the number of
reference dates (128 for classification), in parallel.

**Reported strengths and limits** (source: the paper, Tables 1 to 3):

- AUC (Table 2): PhysioNet 0.858 (Full) and 0.854 (Enc), against 0.836 for Phased
  LSTM, 0.833 for ODE-RNN and 0.818 for GRU-D. MIMIC-III: 0.8544 and 0.8419,
  against **0.8561** for ODE-RNN (difference not significant).
- 0.2 minute per epoch against 16.5 for ODE-RNN (Table 2).
- Interpolation error with half of the points (Table 1): 4.139 against 6.721.
- Learned time vectors against fixed ones: 0.858 against 0.845, and 0.854 against
  0.843 (Table 3).

**Own analysis**: a good compromise between exact dates and a regular grid: the
output has a fixed length whatever the sampling. A weight that ignores the values
suits measurements; for coded events, where the content decides, it is a poor fit.
Reference dates cover [0, 1]: rescaling each record by its own length would lose
durations, so a common scale is needed.
**Paper and code differ**: the code concatenates the missingness mask to the
values, as extra variables read with the same attention; since only observed
points are averaged, these channels only say whether a variable was observed at
all. The scripts use fixed time vectors unless `--learn-emb` is given; the
commands of the README give it.

**Backbone mapping**:

- **Model: extends.** A `SequenceEncoder` subclass that needs a mask per variable.
  Its first stage, `(B, T, F)` to `(B, K, D)`, is a reusable block. The Full
  version also returns the latent sequence.
- **Training: fits.** One label per sequence; the reconstruction targets of the
  Full version are the inputs.

**Trajectories**: not handled, but suited to them (ours): one mTAN per sequence,
all with the **same reference dates**, gives aligned regular sequences, that is T1
without bins, ready for concatenation or for T4. A variable never observed gives
zeros in the code; the paper gives it the global mean on MIMIC-III.

**Interval and state**: paper silent. Averaging between dates makes no sense for a
state, which lasts until the next one (ours).

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v2;
`models.py`, `tan_classification.py`, `utils.py` (splits), README.

### M-25 - Neural CDE (a path that drives the hidden state)

**Family**: continuous-time network, controlled differential equation.

**Reference**: Kidger, Morrill, Foster, Lyons. *Neural Controlled Differential
Equations for Irregular Time Series*. NeurIPS 2020.
[arXiv:2005.08926](https://arxiv.org/abs/2005.08926) (v2).

**Implementation**:
[patrick-kidger/NeuralCDE](https://github.com/patrick-kidger/NeuralCDE)
(experiments, last push 2022-10-22) and the library
[torchcde](https://github.com/patrick-kidger/torchcde) (active; its author now
recommends Diffrax, in JAX). Licence of both: **Apache-2.0**.

**Data assumed**: irregular **numeric** series, partially observed; static
features.

**Axes**:

- A1a: time is **one of the channels** of the path; without it the model does not
  see speed. A1b: **continuous time**. A natural cubic spline goes through the
  observations, and the hidden state follows `dz = f(z) dX`.
- A2: each variable is interpolated on its own observations. Optional counters of
  observations, one per variable ("observational intensity").
- A3: ODE solver; `f` is an MLP ended by a tanh. A4: final state.
- A5a: one channel per variable. A5b: none. A6: the **initial state** is computed
  from the static features.
- A7a: whole series, or the first 72 hours. A7b: supervised. A7c: one stage.
- A7d: 70/15/15 by series, stratified on the label in the code.
- A8: none.

**Objective, supervision, cost**: supervised. Memory does not grow with the number
of solver steps (adjoint method). About five times slower than recurrent networks,
according to the authors, who blame the implementation.

**Reported strengths and limits** (source: the paper):

- CharacterTrajectories with 30, 50 or 70% of points dropped (Table 1): 98.7, 98.8
  and 98.6, against 95.4, 96.0 and 95.3 for ODE-RNN; 1.3 MB against 14.8 MB.
- Sepsis (Table 2), AUC: 0.880 with the counters, against 0.878 for GRU with gaps.
  **Without** the counters it falls to 0.776, below GRU-D (0.850).
- Speech Commands (Table 3): 89.8, with more stable training than the baselines,
  whose best runs reach the same score.
- Stated limits: the spline is **not causal** (the path at a date depends on later
  observations), so no real-time use; many parameters when variables are many.

**Own analysis**: elegant for dense measurements, poorly suited to coded events: a
spline between two one-hot codes has no meaning. On sepsis the counters add 0.10
of AUC: **when** things are measured matters. ContiFormer (M-26, Table 3) ranks it
last on average for 30 and 50% of dropped points: the result is not stable across
papers. Dates must strictly increase; entities that share a date have to be merged
first.
**Paper and code**: no difference found in the parts read. With the `rk4`
solver, the default step is the smallest gap of the time axis, so one very short
gap slows everything. `torchcde` now recommends another spline (Hermite with
backward differences), which avoids most of the look-ahead.

**Backbone mapping**:

- **Model: extends.** A `SequenceEncoder` subclass that needs missing values (a
  mask or NaN), distinct dates, and a solver as a new dependency. Batches with
  different dates and lengths need care. Static features fit in `static`.
- **Training: fits.** One label per sequence, if the pool is already cut at 72
  hours.

**Trajectories**: paper silent. All variables of all sequences can drive one path
(T1 without bins), since each channel has its own dates (ours). An absent sequence
would be a constant path, without effect if a counter is added.

**Interval and state**: paper silent. A state is a step function, which a cubic
spline deforms; `torchcde` offers a rectilinear interpolation closer to it (ours).

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v2;
`metamodel.py`, `vector_fields.py`, `sepsis.py`, `common.py`; README of
`torchcde`.

### M-26 - ContiFormer (attention in continuous time)

**Family**: Transformer whose keys and values follow differential equations.

**Reference**: Chen, Ren, Wang, Fang, Sun, Li. *ContiFormer: Continuous-Time
Transformer for Irregular Time Series Modeling*. NeurIPS 2023.
[arXiv:2402.10635](https://arxiv.org/abs/2402.10635) (v1).

**Implementation**: [microsoft/SeqML](https://github.com/microsoft/SeqML), folder
`ContiFormer` (demonstration, last push 2024-01-29), which relies on
[microsoft/PhysioPro](https://github.com/microsoft/PhysioPro) for the model
(PyTorch, active). Licence of both: **MIT**.

**Data assumed**: irregular **numeric** series, or **event** sequences with one
type per event.

**Axes**:

- A1a: sinusoidal encoding of the date, added to the event embedding. A1b:
  **continuous time inside attention**. From each observation, a key and a value
  evolve by an ODE; the query is a spline through the observations; the weight is
  the mean of their product between the two dates.
- A2: linear projection or embedding of the type.
- A3: Transformer layers; the output is sampled at the dates of the entities, so
  layers can be stacked. A4: not described in the paper; the code takes the last
  entity.
- A5a: early fusion. A5b, A6: none.
- A7a: whole sequence. A7b: classification; next event type and date with a
  likelihood (as in Transformer Hawkes); forecasting. A7c: one stage.
- A7d: official split of the UEA archive; 4 or 5-fold cross-validation by sequence
  for events.
- A8: none.

**Objective, supervision, cost**: supervised or next event. **Quadratic in length,
times the number of solver steps** (80 in the paper).

**Reported strengths and limits** (source: the paper):

- 20 UEA datasets with 30, 50, 70% of points dropped (Table 3), mean accuracy:
  0.8126, 0.7997 and 0.7749, against 0.8089, 0.7793 and 0.7297 for a plain
  Transformer (TST). At 30% the gain is small.
- Events, six datasets (Table 4): best nearly everywhere, by small margins (type
  on MIMIC 0.836 against 0.834 for Transformer Hawkes). Exceptions: likelihood on
  MIMIC (SAHP) and date on BookOrder (ODE-RNN).
- Training time (Table 6): 1.88 times that of S5, against 0.14 for TST.
- S5 is better on the pendulum task (Table 15).

**Own analysis**: the gain over a Transformer with a time encoding is clear only
when many points are missing, for more than ten times the training time. Hard to
justify for care pathways before the simpler M-02, M-12 or M-24 have been tried.
**Paper and code differ**: the shipped configurations use a Hermite spline with
backward differences and a two-point average, where the paper announces a natural
cubic spline and Gauss-Legendre quadrature (its Table 17 shows little effect).
More serious, for event prediction: with `use_rnn: True`, the default and the
value of the two shipped configurations, the recurrent layer receives the event
**embeddings** and not the output of ContiFormer, which is then unused
(`eventprediction.py`, read, not run). We cannot tell which code gave Table 4.

**Backbone mapping**:

- **Model: extends.** For one vector, a `SequenceEncoder` subclass with a solver
  as a new dependency. Event prediction needs an output per entity and a causal
  mask. In the code, rows with a missing value are dropped, and entities that
  share a date overwrite each other in the query spline.
- **Training: extends.** Type and date of the next entity as targets.
  Classification alone fits.

**Trajectories**: paper silent. Attention at any date could read one sequence at
the dates of another (T4 with exact dates), at a high cost (ours).

**Interval and state**: paper silent.

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v1; in
PhysioPro, `contiformer.py`, `linear.py`, `interpolate.py`, `eventprediction.py`
(both versions), `masktimeseries.py` and configurations; README of SeqML.

### M-27 - FT-Transformer (one token per feature)

**Family**: Transformer for tabular data; an **entity** encoder.

**Reference**: Gorishniy, Rubachev, Khrulkov, Babenko. *Revisiting Deep Learning
Models for Tabular Data*. NeurIPS 2021.
[arXiv:2106.11959](https://arxiv.org/abs/2106.11959) (v5).

**Implementation**:
[yandex-research/rtdl-revisiting-models](https://github.com/yandex-research/rtdl-revisiting-models)
(PyTorch, last push 2024-11-12; a small package and the code of the experiments).
Licence: **Apache-2.0**.

**Data assumed**: one row of a table, numeric and categorical features. **No
sequence**: for tanat-embs, the row is an entity.

**Axes**:

- A1: none; a date would be one more numeric feature.
- A2: **feature tokenizer**. A numeric feature gives `b + x w`, a categorical one
  `b + embedding`, with a vector `w` and a bias `b` per feature. Missing values:
  paper silent.
- A3: Transformer (normalization first, ReGLU, three layers by default) **between
  features**, not between entities. A4: a CLS token.
- A5a: one token per feature, mixed by attention. A5b, A6: none.
- A7a: independent rows. A7b: supervised. A7c: one stage. A7d: one fixed split per
  dataset.
- A8: none.

**Objective, supervision, cost**: classification or regression. **Quadratic in the
number of features**; the paper proposes a low-rank attention when they are many.

**Reported strengths and limits** (source: the paper, 11 datasets):

- Average rank among nine networks (Table 2): 1.8, against 3.3 for ResNet, 3.9 for
  NODE and 4.8 for a plain MLP.
- Against boosted trees, in ensembles (Table 4): the tuned trees remain clearly
  better on three datasets (California Housing, Adult, Yahoo). The authors
  conclude that no solution is universally superior.
- The bias per feature matters (Table 5): error 0.459 against 0.470 without it on
  California Housing, accuracy 0.391 against 0.381 on Helena.
- Training 0.9 to 13.8 times longer than ResNet; the worst case has 699 features
  (appendix).
- The attention of the CLS token ranks features about as well as integrated
  gradients, at a lower cost (Table 6).

**Own analysis**: SOHET (M-05) uses it to encode each type of event, a direct
precedent. Entities of TanaT often have one to ten features: attention between
them is cheap, but the gain over an MLP is unproven at this size, and M-28 finds
that a good embedding of numbers brings an MLP to the same level. The tokenizer
alone, followed by a sum or a concatenation, may be enough. One entity encoder
with attention inside a sequence encoder multiplies the cost by the length.
**Paper and code**: no difference of method found. The recommended package adds
options (ReLU in place of ReGLU), with the paper's choice as default.

**Backbone mapping**:

- **Model: fits.** An `EntityEncoder` subclass. It must know which columns form a
  feature, and which are categorical: `feature_dims` gives the groups and can go
  in `config`, which a subclass may extend. A one-hot group times a matrix is an
  embedding lookup; label codes arrive as `float32` and must be cast back to
  integers.
- **Training: fits.** Supervised, through the sequence encoder or on
  `EntityDataset`.

**Trajectories**: not handled. One tokenizer per sequence, all with the same
width, is the entry of T2, as in M-05.

**Interval and state**: paper silent. A duration is a numeric feature; `temporal`
is given to the entity encoder and could be one more token.

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v5;
`bin/ft_transformer.py`, the package `rtdl_revisiting_models.py` (in part).

### M-28 - Periodic and piecewise-linear embeddings of numbers

**Family**: encoding of numeric features, a component to plug in another model.

**Reference**: Gorishniy, Rubachev, Babenko. *On Embeddings for Numerical Features
in Tabular Deep Learning*. NeurIPS 2022.
[arXiv:2203.05556](https://arxiv.org/abs/2203.05556) (v4).

**Implementation**:
[yandex-research/rtdl-num-embeddings](https://github.com/yandex-research/rtdl-num-embeddings)
(PyTorch, last push 2025-04-16; a package that the authors prefer to the code of
the paper). Licence: **MIT**.

**Data assumed**: one row of a table with numeric features. No sequence.

**Axes**:

- A1: none, but a date or a duration is a number too.
- A2: each numeric feature has **its own** embedding. **Piecewise linear
  encoding** (PLE): the range is cut in bins; the vector has 1 for the bins below
  the value, the fraction reached in its own bin, 0 above. Bins come from
  quantiles (Q) or from a decision tree fitted on the target (T). **Periodic**:
  sines and cosines of `2 pi c x` with learned `c`, drawn at first with a standard
  deviation to tune. Both can be followed by a linear layer and a ReLU (LR, PLR).
  Missing values: paper silent.
- A3, A4: those of the host (MLP, ResNet, Transformer of M-27).
- A5a: concatenation, or one token per feature. A5b, A6: none.
- A7a: independent rows. A7b: supervised. A7c: one stage, bins computed before.
  A7d: one split per dataset.
- A8: PLE with quantiles needs no training: a possible shallow encoding (ours).

**Objective, supervision, cost**: supervised. More parameters at the input: from
fewer to 1931 times those of the MLP, in the extreme case of a very small MLP
(Table 7).

**Reported strengths and limits** (source: the paper, 11 datasets):

- Average rank of ensembles (Table 6): MLP 8.5, MLP with quantile bins 5.1, with
  periodic embeddings (PLR) **3.0**; Transformer 5.9, and 3.7 with tree bins;
  CatBoost 3.6. A simple MLP with good embeddings reaches the level of
  Transformers.
- PLE makes scaling less critical (Table 9): without any preprocessing, error
  1.118 for the MLP and 0.447 with tree bins (California Housing).
- Piecewise linear is a better default than binary bins (Table 8).
- The standard deviation of the frequencies must be tuned.
- Stated limits: one form of embedding for all the features; benchmark chosen to
  be favourable to boosted trees.

**Own analysis**: probably the best ratio of gain to effort of axis A2, since it
only changes the input of `MLPEntityEncoder`. Periodic is Time2Vec with sines and
cosines instead of phases, applied to any number. PLE is the continuous version of
the soft bins of M-21 and of the time tokens of M-13: it suits durations and gaps,
which are skewed. Quantile and tree bins are **fitted**: on the training part
only, and tree bins also use the label.
**Paper and code differ**, as stated by the authors: the original code computed
quantile bins in a way that departs from the paper when values repeat; the package
fixes it, and also cuts extreme frequencies at three standard deviations.

**Backbone mapping**:

- **Model: fits.** A layer inside an `EntityEncoder` subclass, with the list of
  numeric columns and the bins in `config`. The same layer can take `temporal`.
- **Training: fits.** The caller computes the bins on the training part. No
  element of the backbone holds a fitted statistic, except `CategoricalEncoder`
  for categories.

**Trajectories**: not handled. Bins are specific to each sequence, since features
differ.

**Interval and state**: paper silent. Applies directly to a duration.

**Sources opened**: arXiv LaTeX source (full text, appendix) and PDF v4; package
`rtdl_num_embeddings.py` and its README.

### M-29 - Hi-BEHRT (sliding windows for long records)

**Family**: hierarchical Transformer, contrast-free self-supervised pretraining.

**Reference**: Li, Mamouei, Salimi-Khorshidi, Rao, Hassaine, Canoy, Lukasiewicz,
Rahimi. *Hi-BEHRT: Hierarchical Transformer-based model for accurate prediction of
clinical events using multimodal longitudinal electronic health records*. IEEE J.
Biomed. Health Inform. 27(2), 1106-1117, 2023,
[doi:10.1109/JBHI.2022.3224727](https://doi.org/10.1109/JBHI.2022.3224727)
(record). Read copy: [arXiv:2106.11360](https://arxiv.org/abs/2106.11360) (v1,
2021).

**Implementation**: not linked in the paper.
[yikuanli/HiBEHRT-BYOL](https://github.com/yikuanli/HiBEHRT-BYOL) carries the name
of the first author and matches the method (PyTorch, last push 2023-01-11). **No
licence file.**

**Data assumed**: **event** sequence of codes from primary care and hospital
(diagnoses, drugs, procedures, tests, blood pressure, BMI, smoking, drinking);
age; visits.

**Axes**:

- A1a: age, and rank of the visit, as in BEHRT (M-12). A1b: none.
- A2: one token per record; blood pressure and BMI are cut in bins (5 mmHg, 1
  kg/m2).
- A3: two levels. A **sliding window** of 50 records, with a stride of 30, cuts
  the sequence; a Transformer (4 layers) encodes each segment; a second one (4
  layers) reads the segments. A4: first position, then a pooling layer.
- A5a: sum of record, age, visit rank and visit parity. A5b: **T2** with one
  vocabulary for all sources, without an embedding of the source. A6: none (age is
  given per token).
- A7a: records before a baseline date, at least 3 years of history. For cases, the
  date is drawn **1 to 5 years before** the diagnosis; for controls, at random
  with 5 years of follow-up. Events in the first year after baseline are ignored.
- A7b: pretraining by **BYOL**: for masked segments, an online network predicts
  the output of a slowly updated copy that sees them all (random crop, masked
  tokens, masked or noisy segments); **no negative examples**. Then disease in 5
  years.
- A7c: pretraining, then fine-tuning. A7d: **by patient**, 60/10/30; pretraining
  uses only the patients of the first two parts.
- A8: none.

**Objective, supervision, cost**: self-supervised then supervised. Quadratic in
the window size and in the number of segments, not in the length: up to 1220
records. Pretraining: 35 epochs in 10 days.

**Reported strengths and limits** (source: the paper, tables read on the page
images):

- Against BEHRT limited to 256 records (Table II), AUROC and AUPRC: heart failure
  0.96 and 0.77 against 0.93 and 0.71; diabetes 0.93 and 0.74 against 0.88 and
  0.66; stroke 0.90 and 0.79 against 0.89 and 0.76.
- Also better on short records (Table IV), except the AUROC of stroke (0.89 for
  both).
- Pretraining helps with few labels (Table III): stroke with 5% of the data, AUPRC
  0.41 against 0.24; no gain for diabetes with 5% (0.22).
- A window of 100 with a stride of 50 is as good; without overlap, a window of 100
  loses 4 points of AUPRC (Table S VI).

**Own analysis**: cutting, then encoding twice, works with any encoder. The gain
on short records shows that length is not the only cause. A baseline placed
relative to the diagnosis for cases, and at random for controls, is the design
warned against in section 2 (temporal bias).
**Paper and code differ** (repository read, not run; the results may come from
another version): noise is added to the **kept** segments, not to the masked ones
that enter the loss; one of the two loss terms uses the online network as its own
target; token masking also **drops** the tokens it does not mask. The example
configurations use a window of 100 and mask 15% of the segments, not 50%.

**Backbone mapping**:

- **Model: extends.** For one vector, a `SequenceEncoder` subclass that cuts its
  input internally is enough. Pretraining needs one output **per segment**.
- **Training: extends.** Windows before a baseline date with a label computed
  after it; random crops and masks; a second network updated by moving average.

**Trajectories**: T2, by a common vocabulary. Rare sources add little (figure).
Absent source: no token; paper silent.

**Interval and state**: paper silent.

**Sources opened**: arXiv PDF v1 (full text and supplement; Tables II to IV, S V
to S VII on page images); `hibehrt.py`, `mlmbyol.py`, `embeddings.py`,
`transform.py`, configurations.

### M-30 - Mamba (selective state space model)

**Family**: state space model, a linear-time backbone.

**Reference**: Gu, Dao. *Mamba: Linear-Time Sequence Modeling with Selective State
Spaces*. 2023. [arXiv:2312.00752](https://arxiv.org/abs/2312.00752) (v2).

**Implementation**: [state-spaces/mamba](https://github.com/state-spaces/mamba)
(PyTorch, active, now with later versions of the model). Licence: **Apache-2.0**.

**Data assumed**: long **regular** sequences: text, DNA, audio. Rank only, no
date.

**Axes**:

- A1a: none. A1b: none. The model has a step size `D`, but it is **computed from
  the content** of each token, not from real gaps.
- A2: token embedding.
- A3: blocks that join a gate, a short causal convolution and a **selective state
  space layer**: a linear recurrence whose step and input and output matrices
  depend on the token, so that it can keep or ignore it. Computed in parallel by a
  scan. **Causal**.
- A4: not described (language modelling uses every position).
- A5a, A5b, A6: none.
- A7a: fixed-length slices. A7b: next token; DNA classification after pretraining.
  A7c: one stage, or pretraining then fine-tuning. A7d: standard sets.
- A8: none.

**Objective, supervision, cost**: self-supervised (next token). **Linear** in
length, in time and memory.

**Reported strengths and limits** (source: the paper):

- Synthetic copy task with noise tokens (Table 1): 99.8% against 56.4% for the
  same architecture without selection.
- Language (Table 3): perplexity 6.22 for 2.8 billion parameters, against 6.73 for
  a Transformer of the same size (Pythia).
- DNA, five species, sequences of a million tokens (Table 13): 71.67% against
  54.87% for HyenaDNA. **No clear advantage at 4,000 to 65,000 tokens** at the
  same size (1.4 million parameters): 27.50 against 28.43, 27.66 against 41.17,
  40.72 against 42.22.
- The selective step is the most useful part (Table 7): perplexity 9.81 with it
  alone, 10.93 without selection, 8.71 with everything.
- Faster than optimized attention beyond about 2,000 tokens (figure).
- Stated limits: selection can hurt on continuous signals, where the older layers
  do well; models tested are small compared with the largest language models.

**Own analysis**: the interest is length. In M-29, 1220 records are enough for
nearly all patients: at this size a GRU or a Transformer is simpler, and the paper
shows no speed gain. The step suggests a time-aware variant: multiplying it by the
real gap would give a decay like that of M-01, with the formulas of the model
unchanged. This is our idea, not a result of the paper.
**Paper and code**: no difference looked for beyond the block
(`mamba_simple.py`), whose defaults (state 16, expansion 2) are those of the
paper.

**Backbone mapping**:

- **Model: fits.** A `SequenceEncoder` subclass; being causal, it is not disturbed
  by padding on the right if the last **valid** position is read. The official
  block requires Linux and a separate CUDA build; a reference recurrence in plain
  PyTorch exists in the repository, but it is a loop.
- **Training: extends** for next-token pretraining (targets from the entities, an
  output per entity). Used as a supervised backbone, it fits.

**Trajectories**: not handled. Its linear cost would help T2, whose merged streams
are long (ours).

**Interval and state**: not handled; no date, so no duration.

**Sources opened**: arXiv LaTeX source v2 (main text, tables of the appendix on
DNA); `mamba_simple.py`, `selective_scan_interface.py` (in part), README.

### M-31 - SeFT (a series as a set of observations)

**Family**: set function with attention, no sequence model.

**Reference**: Horn, Moor, Bock, Rieck, Borgwardt. *Set Functions for Time
Series*. ICML 2020. [arXiv:1909.12064](https://arxiv.org/abs/1909.12064) (v3).

**Implementation**:
[BorgwardtLab/Set_Functions_for_Time_Series](https://github.com/BorgwardtLab/Set_Functions_for_Time_Series)
(TensorFlow, last push 2021-02-25). Licence: **BSD-3-Clause**.

**Data assumed**: irregular **numeric** series with several variables, rarely
observed together; static features.

**Axes**:

- A1a: fixed sines and cosines of the date (4 to 16 dimensions), with a longest
  period to tune. A1b: none; order exists only through this encoding.
- A2: one element per **observation**: date, value, variable (one-hot). No missing
  value.
- A3: none between observations: each goes alone through an MLP.
- A4: **weighted mean by attention**, several heads. The key of an observation
  depends on itself and on a summary of the whole set; the queries are learned.
- A5a: one token per observation. A5b: none. A6: the paper describes it for the
  recurrent baselines only; in the code, the encoded static vector is **one more
  element of the set**.
- A7a: whole record, or all prefixes (online version). A7b: supervised. A7c: one
  stage, with batches balanced between classes.
- A7d: published split (MIMIC-III); 80/20 **stratified** on the label (PhysioNet),
  validation likewise.
- A8: none.

**Objective, supervision, cost**: classification. **Linear** in the number of
observations, fully parallel.

**Reported strengths and limits** (source: the paper):

- Mortality (Table 1), AUPRC and AUROC. MIMIC-III: 46.3 and 83.9, against 52.0 and
  85.7 for **GRU-D**. PhysioNet: 52.4 and 85.1, against 53.7 and 86.3 for GRU-D.
  The authors claim a competitive result, not the best one.
- Time per epoch on MIMIC-III (Table 1): 14.5 s against 133 s for GRU-D.
- Online sepsis (Table 2), utility: 25.6, against 26.9 for a simple GRU. The
  Transformer (71.3) and IP-Nets (62.2) win only because **they see the future**;
  once this is prevented they fall to -43.9 and -11.9.
- The attention gives the contribution of each observation.
- Stated limits: loss of precision of the running sums for very large sets.

**Own analysis**: with the token of STraTS (M-02) and no Transformer, it isolates
what order and interactions bring. It is a good second baseline after mean
pooling, of which it is the generalization: at the start its queries are zero,
which gives a plain mean. The lesson of Table 2 matters for any output per entity:
interpolation, and probably layer normalization according to the authors, can
carry the future into the past even with a causal mask.
**Paper and code**: no contradiction found; the static element above is not in
the paper.

**Backbone mapping**:

- **Model: fits**, if the pool holds one row per observation (variable, value), as
  for M-15: `PoolingSequenceEncoder` over `MLPEntityEncoder` is already the
  version without attention, and attention pooling is one more subclass. With one
  column per variable, the additions 1 to 3 of M-02 apply.
- **Training: fits** for one label per sequence. The online version needs a label
  and an output per entity. Class balancing is the caller's.

**Trajectories**: not handled, but natural (ours): the sequence of origin is one
more field of the element (T2), and an absent sequence only removes elements.

**Interval and state**: paper silent. The duration could be one more field of the
element.

**Sources opened**: arXiv LaTeX source (full text, appendix);
`deep_set_attention.py`, `gru_simple.py` and hyperparameters (in part).

### M-32 - Deepr (convolution on a sentence of codes)

**Family**: convolutional network, care pathways.

**Reference**: Nguyen, Tran, Wickramasinghe, Venkatesh. *Deepr: A Convolutional
Net for Medical Records*. IEEE J. Biomed. Health Inform. 21(1), 22-30, 2017,
[doi:10.1109/JBHI.2016.2633963](https://doi.org/10.1109/JBHI.2016.2633963)
(record). Read copy: [arXiv:1607.07519](https://arxiv.org/abs/1607.07519) (v1).

**Implementation**: none by the authors found; no link in the paper.

**Data assumed**: **event** sequence of codes (diagnoses, procedures) grouped in
hospital stays.

**Axes**:

- A1a: the gap between two stays becomes a **special word**, in five classes (up
  to 1 month, 1 to 3, 3 to 6, 6 to 12, more than 12); a transfer has its own word.
  A1b: discretized gap.
- A2: embedding of the code, random or from word2vec; rare codes share one word.
- A3: **1-D convolution** over 3, 4 or 5 consecutive words, 100 filters each. A4:
  **maximum over time** for each filter.
- A5a: diagnoses and procedures in one sentence; inside a stay, the order is
  **drawn at random** (a variant keeps that of the record). A5b, A6: none.
- A7a: history up to a **discharge drawn at random** (never the last one for the
  cases), at most the last 100 words. A7b: unplanned readmission within 6 months.
  A7c: optional word2vec, then one stage.
- A7d: **by patient**: 830 for tuning and 830 for test in each of the two groups;
  controls as many as cases.
- A8: none.

**Objective, supervision, cost**: classification. Linear in length, parallel.

**Reported strengths and limits** (source: the paper; about 300,000 patients of
private hospitals in Australia, 4,993 cases):

- Accuracy (Table I): 0.754 without time words and 0.753 with them (random start),
  0.750 and 0.756 (word2vec), against 0.727 and 0.741 for a bag of words with
  logistic regression. **Time words help the baseline, hardly the network.**
- Each filter can be read as a motif of codes, with its place in the record.
- Stated limits: distant relations are seen only through the maximum; the output
  should depend more on time; numeric series would have to be discretized.

**Own analysis**: a light baseline, good at local motifs, which nothing else in
the cards covers. The maximum loses the number and the date of the motifs, and the
balanced sample hides the true rate of readmission. In the BEHRT paper it is well
below the Transformer (M-12). The time words are an earlier form of the time
tokens of M-13.
**Paper and code**: not assessed, no code by the authors.

**Backbone mapping**:

- **Model: fits.** A `SequenceEncoder` subclass: entity embedding, `nn.Conv1d`,
  maximum with the mask. Time words can be inserted inside the subclass from
  `temporal`. Padding must be masked before the maximum.
- **Training: extends.** Window ending at a random stay, label computed after it,
  balanced sampling of cases and controls.

**Trajectories**: not handled: diagnoses and procedures are merged (T2 without an
embedding of the origin). Absent sequences: paper silent.

**Interval and state**: a stay is reduced to its codes. Only the gap between stays
is kept, not their duration.

**Sources opened**: arXiv LaTeX source and PDF v1 (full text).

### M-33 - Raindrop (a graph between sensors)

**Family**: graph neural network over variables, then attention over time.

**Reference**: Zhang, Zeman, Tsiligkaridis, Zitnik. *Graph-Guided Network for
Irregularly Sampled Multivariate Time Series*. ICLR 2022.
[arXiv:2110.05357](https://arxiv.org/abs/2110.05357) (v2).

**Implementation**:
[mims-harvard/Raindrop](https://github.com/mims-harvard/Raindrop) (PyTorch, last
push 2022-10-04). Licence: **MIT**.

**Data assumed**: irregular **numeric** series from several sensors that are not
observed together; static features.

**Axes**:

- A1a: sines and cosines of the date, used in the attention weights. A1b: none.
- A2: one weight vector per sensor turns a value into a vector.
- A3: **message passing between sensors**. When a sensor is observed, its vector
  is sent to the others, weighted by the time and by the edge. The graph is
  complete at the start, learned for each individual, and half of the edges are
  removed.
- A4: attention over time gives one vector per sensor; the vectors are
  concatenated (or averaged when sensors are many).
- A5a: one node per variable. A5b: none. A6: static features projected and
  concatenated after aggregation.
- A7a: whole record. A7b: supervised. A7c: one stage; the minority class is
  upsampled in the batches.
- A7d: random 80/10/10, five times, same splits for all methods. For the activity
  data (PAM) the examples are windows of 600 points that **overlap by 50%**, from
  8 persons, and they are split by window.
- A8: none.

**Objective, supervision, cost**: cross-entropy, plus a penalty that keeps the
graphs of different individuals similar. Quadratic in the number of observations,
parallel.

**Reported strengths and limits** (source: the paper):

- Table 1, AUROC and AUPRC. Sepsis (P19): 87.0 and 51.8, against 86.7 and 44.7 for
  DGM2-O, 83.9 and 46.9 for GRU-D. Length of stay (P12): 72.1 and 97.0, against
  **72.5** and 96.7 for IP-Net. Activity (PAM), accuracy: 88.5, against 83.7 for
  Trans-mean.
- Table 2, sensors missing at test time (PAM, accuracy). 10% of fixed sensors
  missing: 77.2, against 65.4 for GRU-D; 50%: 46.6 against 37.3.
- Table 7 (PAM, accuracy): without time encoding 79.8, without edge weights 82.6,
  without the penalty 87.3.

**Own analysis**: the interest here is the **missing sensor**: a node that is
silent sends nothing, and the others go on. The split of PAM puts the same person,
and even shared points, on both sides, so the figures of PAM do not measure what
happens on a new person. **Paper and code differ**, on the central claim. In
`Raindrop_v2`, the class used by the training script, `use_beta = False` is
written in the code: neither the time-aware weights nor the pruning run, and the
graph is a constant matrix of ones. The message is computed from the receiving
sensor itself (`x_i`), so no information passes between sensors at this step; they
only mix in the ordinary Transformer that follows. The penalty is not added to the
loss. The code was read, not run, and we do not know which version gave the
published figures.

**Backbone mapping**:

- **Model: extends.** A `SequenceEncoder` subclass with one column per variable
  and a mask **per variable** (as for M-22). The graph is internal to it.
- **Training: fits.** One label per sequence. The penalty needs access to the
  graphs of the batch, and class balancing is the caller's.

**Trajectories**: not handled. Ours: if a node is a **sequence** and no longer a
variable, the same scheme is a fusion of the T3 vectors, or a variant of T4, that
tolerates an absent sequence.

**Interval and state**: paper silent. A message is sent at an observation; for an
interval one would have to choose its start, its end or both.

**Sources opened**: arXiv text (full text, appendix); `models_rd.py`,
`Ob_propagation.py`, `Raindrop.py`.

### M-34 - iTransformer (one token per variable)

**Family**: Transformer on variables instead of dates.

**Reference**: Liu, Hu, Zhang, Wu, Wang, Ma, Long. *iTransformer: Inverted
Transformers Are Effective for Time Series Forecasting*. ICLR 2024.
[arXiv:2310.06625](https://arxiv.org/abs/2310.06625) (v4).

**Implementation**: [thuml/iTransformer](https://github.com/thuml/iTransformer)
(PyTorch, last push 2025-07-17). Licence: **MIT**.

**Data assumed**: **regular** numeric series with several variables and a **fixed
length** (96 dates in the main tests). No missing value.

**Axes**:

- A1a: none; in the code, calendar features are added as extra tokens. A1b: no
  positional encoding, since order is carried by the position of each date in the
  input of the embedding.
- A2: the **whole series of one variable** becomes one token (linear layer on its
  values).
- A3: attention **between variables**; the feed-forward layer, shared by all
  variables, treats the content of each series. Layer normalization per variable.
- A4: none: one vector per variable, each projected to the future values.
- A5a: this is the subject of the paper. A5b: none. A6: none described.
- A7a: past window and future window. A7b: forecasting, squared error. A7c: one
  stage; training on a random part of the variables is possible.
- A7d: paper silent; in the code, by time (first part for training, then
  validation, then test).
- A8: none.

**Objective, supervision, cost**: forecasting. Quadratic in the number of
**variables**, linear in the length.

**Reported strengths and limits** (source: the paper):

- Table 1, squared error averaged over four horizons. Traffic: 0.428, against
  0.481 for PatchTST. Electricity: 0.178, against 0.192 for TimesNet. Solar:
  0.233, against 0.261 for the Stationary Transformer. It is **not first** on ETT
  (0.383, against 0.380 for RLinear) and Exchange (0.360, against 0.354 for
  DLinear).
- Table 2: turning the same Transformer around lowers its squared error by 38.9%
  on average.
- Table 3: attention on variables and feed-forward on dates is the best layout on
  average, though not on every dataset.
- The number of variables may differ between training and use.
- Limits: classification, pretraining and irregular data are not studied.

**Own analysis**: the gains are largest on data with many correlated variables
(Traffic, Electricity) and small or absent with few. Care pathways are mostly
categorical and irregular, so the method does not apply as it stands. The
transferable idea is the **unit of attention**. **Paper and code**: no
contradiction found. By default the code also normalizes each series and restores
its scale at the end (`use_norm`), which it attributes to another paper.

**Backbone mapping**:

- **Model: extends.** A `SequenceEncoder` subclass could transpose `(B,T,F)`, but
  it needs a regular grid, a **fixed length**, and all values present. The current
  encoder takes entities first (`encode_entities`), a step that would be bypassed.
  One vector per sequence requires pooling over variables (ours).
- **Training: extends.** Targets are the later values of the same sequence, so
  windows and a decoder are needed.

**Trajectories**: not handled, but this is the most useful reading for us (ours):
with **one token per sequence**, computed by any sequence encoder, attention
between tokens is a learned version of late fusion (T3). An absent sequence is a
token that is masked, and the number of sequences may vary.

**Interval and state**: paper silent. A state sequence sampled on a grid gives a
regular series, but of categories.

**Sources opened**: arXiv text (full text, appendix); model file and training
options.

### M-35 - MIAM (values, missingness and gaps as three views)

**Family**: attention, with cross-attention between views of the same series.

**Reference**: Lee, Jun, Suk. *Multi-view Integration Learning for
Irregularly-sampled Clinical Time Series*. 2021.
[arXiv:2101.09986](https://arxiv.org/abs/2101.09986) (v2). A longer version
appeared in IEEE J. Biomed. Health Inform. 26, 4270-4280, 2022
([doi:10.1109/jbhi.2022.3172549](https://doi.org/10.1109/jbhi.2022.3172549),
record only, not read).

**Implementation**: [ku-milab/MIAM](https://github.com/ku-milab/MIAM) (PyTorch,
last push 2021-12-09). Licence: **no licence file**.

**Data assumed**: irregular **numeric** clinical series, one column per variable,
many values missing.

**Axes**:

- A1a: sines of the time added to the input; the time since the last observation
  of each variable is an input of its own. A1b: none.
- A2: linear projection of the row, once per view.
- A3: three views of one series: the values X (0 when missing), the mask M, the
  elapsed times D. Self-attention in each view, then **cross-attention** between
  mask and elapsed times, then with the values.
- A4: mean over time, then a small network.
- A5a: the "views" are three descriptions of the same variables, **not several
  sources**. A5b: none. A6: general descriptors removed from the data.
- A7a: whole record. A7b: focal loss for the class, plus the reconstruction of 10%
  of the observed values, hidden on purpose. A7c: joint training.
- A7d: 5-fold cross-validation. The unit is not stated, but there is one record
  per patient. Scaling fitted on the training set.
- A8: none.

**Objective, supervision, cost**: classification with an auxiliary reconstruction.
Quadratic in the number of dates.

**Reported strengths and limits** (source: the paper):

- Mortality (Table 1), AUC and AUPRC. PhysioNet: 0.8231 and 0.4730, against 0.8093
  (AUC, ATTAIN) and 0.4327 (AUPRC, SAnD). MIMIC-III: 0.8534 and 0.3565, but the
  AUPRC is **lower** than that of SAnD (0.3712) and GRU-D (0.3662).
- Contribution of the views (Table 2, AUC on MIMIC-III): values only 0.7943, with
  the mask 0.8273, with the elapsed times 0.8458, all three 0.8534. On PhysioNet:
  0.7816, 0.8131, 0.8142, 0.8231.
- Table 3: without the reconstruction 0.8373 and 0.8137.
- Table 4: replacing missing values by an explicit imputation changes little.

**Own analysis**: the result to keep is Table 2: **the pattern of observation
carries much of the signal**, and the elapsed times at least as much as the mask.
This can be tested cheaply with columns added to an ordinary encoder, before any
cross-attention. **Paper and code differ** (`MIAM/models.py`, `main.py`): the
reconstruction error covers all cells, including the zeros written for missing
values, and not only the hidden ones; the output of the attention block of the
decoder (before the layer that rebuilds the values) also feeds the classifier,
whereas the paper uses the decoder in training only. The mean over time
includes padded dates.

**Backbone mapping**:

- **Model: extends.** The mask and the elapsed times **per variable** are not
  produced by `SequenceDataset`, which raises or fills on NaN. As ordinary feature
  columns prepared before the dataset, they already work with the current
  encoders.
- **Training: extends** for the reconstruction (hidden values as targets);
  **fits** for the classification alone.

**Trajectories**: not handled. The cross-attention between views could join
sequences (T4, ours), but it assumes that the views share the same dates.

**Interval and state**: paper silent.

**Sources opened**: arXiv text (full text); `models.py`, `main.py`, the extended
version of the model in the repository (in part).

### M-36 - FiLM (static features modulate the layers)

**Family**: conditioning layer; a part of a model, not a sequence encoder.

**Reference**: Perez, Strub, de Vries, Dumoulin, Courville. *FiLM: Visual
Reasoning with a General Conditioning Layer*. AAAI 2018.
[arXiv:1709.07871](https://arxiv.org/abs/1709.07871) (v2).

**Implementation**: [ethanjperez/film](https://github.com/ethanjperez/film)
(PyTorch, last push 2022-01-11). Licence: **CC BY-NC 4.0**, non-commercial, so not
reusable here.

**Data assumed**: images and a question in words. **Nothing on sequences with
static features**: the use for A6 below is our transposition.

**Axes**:

- A1a, A1b: none. A2: none.
- A3: the layer is placed inside another network. From the condition, a small
  network computes one factor and one shift per feature, and each feature map
  becomes `factor * F + shift`, the same at every position.
- A4: none. A5a: none. A5b: none.
- A6: **this is the interest of the method**: a vector that does not change over
  the sequence (the question; for us the static features) acts on every layer that
  one chooses.
- A7a: one example per image and question. A7b: supervised. A7c: one stage,
  trained from the start with the rest.
- A7d: published split of the benchmark (CLEVR).
- A8: none.

**Objective, supervision, cost**: that of the host model. Two numbers per feature
and per layer, independent of the length.

**Reported strengths and limits** (source: the paper):

- CLEVR (Table 1), accuracy: 97.7, against 95.5 for relation networks and 76.6 for
  stacked attention.
- Table 2: shift removed 96.9, factor removed 95.9, both 97.4 on average. A factor
  limited to (0, 1) loses as much as no factor (95.9).
- At test time (Figure 7), replacing the factors by their mean costs 65.4 points,
  replacing the shifts 1.0 point: the trained model relies mostly on the factors.
- One conditioned layer is already close to the full model (Table 2: 97.3).
- **Concatenating** the condition to the input of a linear layer amounts to a
  shift without a factor (stated by the authors).

**Own analysis**: this last remark describes the current backbone:
`MLPEntityEncoder` concatenates the static features, hence only a shift at its
first layer. FiLM adds the factor, that is an interaction: the same event may
weigh differently according to age or sex. The gain on images says nothing about
its size here, and a small cohort may not support it. **Paper and code**: no
contradiction found. The code predicts the difference to a factor of 1 by default,
a useful start: the layer begins close to no effect.

**Backbone mapping**:

- **Model: fits** at the level of the entity: `EntityEncoder.forward` receives the
  static features next to each row, so a modulated MLP is one subclass. Acting on
  the hidden states of a recurrent network or a Transformer is a `SequenceEncoder`
  subclass, which also receives them.
- **Training: fits.** Nothing changes.

**Trajectories**: not handled. Ours: static features belong to the trajectory, so
one shared generator could modulate the encoder of each sequence. One sequence
vector could also modulate the encoder of another, a cheap form of T4.

**Interval and state**: not relevant, the layer does not see the type of the
sequence.

**Sources opened**: arXiv text (full text); the model files of the repository;
licence file.

### M-37 - TS2Vec (the same date seen in two contexts)

**Family**: contrastive learning on a dilated convolutional network.

**Reference**: Yue, Wang, Duan, Yang, Huang, Tong, Xu. *TS2Vec: Towards Universal
Representation of Time Series*. AAAI 2022.
[arXiv:2106.10466](https://arxiv.org/abs/2106.10466) (v4).

**Implementation**: [zhihanyue/ts2vec](https://github.com/zhihanyue/ts2vec)
(PyTorch, last push 2024-07-29). Licence: **MIT**.

**Data assumed**: **regular** numeric series, one or several variables; missing
values allowed.

**Axes**:

- A1a: none, except calendar features as inputs for forecasting. A1b: order
  through the convolutions.
- A2: linear projection of the row.
- A3: ten blocks of **dilated convolutions**.
- A4: one vector per date; **maximum over the dates** for a vector per series.
- A5a: variables concatenated. A5b: none. A6: none.
- A7a: **two random crops that overlap**, from the same series, with random dates
  hidden after the projection.
- A7b: contrastive. **Positive**: the same date in the two crops. **Negatives**:
  the other dates of the same series, and the same date in the other series of the
  batch. The loss is repeated at coarser and coarser scales.
- A7c: pretraining, then frozen vectors and a simple model (SVM or ridge
  regression).
- A7d: published splits; the encoder is trained on the training part only
  (stated).
- A8: none.

**Objective, supervision, cost**: self-supervised. Linear in the length, parallel;
the loss compares all dates two by two at each scale.

**Reported strengths and limits** (source: the paper):

- Classification (Table 1), average accuracy. 125 univariate datasets: 0.830,
  against 0.806 for T-Loss, 0.761 for TNC (M-38), 0.727 for DTW and 0.641 for TST
  (M-39). 29 multivariate datasets: 0.712, against 0.682 for TS-TCC, 0.650 for DTW
  and 0.635 for TST.
- Training time (Table 1): 0.9 hours, against 228.4 for TNC.
- Forecasting (Table 2), average squared error: 0.209, against 0.310 for Informer.
- Ablation (Table 5, 0.829 in full): without the crops 0.808, without the scales
  0.812, without the negatives of the same series 0.819, with an LSTM 0.779, with
  a Transformer 0.647.
- Figure 6: with half of the dates missing, the loss of accuracy is at most 2.1%.

**Own analysis**: TS2Vec treats **other dates of the same individual as
negatives**, where CoLES (M-03) pulls the slices of one individual together. The
two losses ask for opposite things: what moves, or what is stable. The crops are
needed so that the vector does not encode the position alone (Appendix B.2), the
same trap as the date of the window in case-crossover. **Paper and code**: no
contradiction found. A date with one missing variable is hidden as a whole. The
maximum over dates also covers padded dates.

**Backbone mapping**:

- **Model: extends.** The network and the maximum fit in a `SequenceEncoder`
  subclass, but the training needs the **output per entity**, which is lost with
  `(B,D)`.
- **Training: extends.** Two crops per sequence, aligned so that a common date is
  known, and negatives inside and between sequences.

**Trajectories**: not handled. On sequences placed on one grid (T1) nothing
changes.

**Interval and state**: paper silent. For irregular events the pair still exists,
since both crops come from the same sequence and share entities (ours). A
convolution counts entities and not days: the gap must be a feature. For states,
two neighbouring dates often hold the same state, and would still be negatives of
each other.

**Sources opened**: arXiv text (full text, appendix); `ts2vec.py`,
`models/losses.py`, `models/encoder.py`.

### M-38 - TNC (neighbouring windows against distant ones)

**Family**: contrastive learning on windows, any encoder.

**Reference**: Tonekaboni, Eytan, Goldenberg. *Unsupervised Representation
Learning for Time Series with Temporal Neighborhood Coding*. ICLR 2021.
[arXiv:2106.00750](https://arxiv.org/abs/2106.00750) (v1).

**Implementation**:
[sanatonek/TNC_representation_learning](https://github.com/sanatonek/TNC_representation_learning)
(PyTorch, last push 2022-12-08). Licence: **no licence file**.

**Data assumed**: long **regular** numeric series whose behaviour changes over
time (states that are not observed).

**Axes**:

- A1a, A1b: those of the encoder. A2: raw values.
- A3: free: bidirectional recurrent network, or convolutions for the ECG.
- A4: that of the encoder; one vector per **window**.
- A5a: variables concatenated. A5b: none. A6: none.
- A7a: a reference window at date t. **Positive**: windows whose centre is close
  to t, drawn from a normal law; its width is found with a stationarity test
  (augmented Dickey-Fuller). Distant windows of the **same series** are not called
  negative but **unlabeled**, since the individual may be back in the same state.
- A7b: a small network says whether two windows are neighbours. Unlabeled windows
  count as positive with a weight w and as negative with 1 - w (learning from
  positive and unlabeled data).
- A7c: pretraining, then a simple classifier.
- A7d: not found in the paper. In the code, 80/20 by series for the test; but each
  ECG recording is cut into pieces before the training and validation parts are
  drawn, so a person can be in both.
- A8: none.

**Objective, supervision, cost**: self-supervised. The cost is that of the encoder
on short windows.

**Reported strengths and limits** (source: the paper):

- Separation of the states without labels (Table 1, silhouette) on simulated data,
  ECG and activity data: 0.71, 0.44, 0.61, against 0.51, 0.26, 0.58 for CPC.
- Classification of windows (Table 2, accuracy), same order: 97.52, 77.79, 88.32,
  against 70.26, 68.64, 86.43 for CPC; a supervised model reaches 98.56, 94.81,
  92.03.
- Sliding the window gives a path of vectors that follows the changes of state.
- Limits: w has to be chosen; the vector describes a window, not an individual.

**Own analysis**: it is one of the few cards, with NSCCS (M-16), where all
comparisons stay within an individual, so the closest in structure to
case-crossover (M-43). The word "unlabeled" is the lesson: a control window may
contain the same warning signs as the case window, and calling it negative is then
wrong for a part of the examples. In TS2Vec (M-37, Table 1) TNC ranks below
T-Loss, which it beats in its own paper. **Paper and code differ**: the paper
takes distant windows anywhere outside the neighbourhood; the code takes them only
on the longer side of t, from five times its width. The test of stationarity tries
only three widths.

**Backbone mapping**:

- **Model: fits.** Any `SequenceEncoder` can encode the windows.
- **Training: extends.** Several windows per sequence, cut at drawn dates, a
  second network to compare them, and a weight per pair.

**Trajectories**: not handled. Windows would have to be cut at the same dates in
all sequences.

**Interval and state**: paper silent. When states are **observed**, as in a state
sequence, the neighbourhood is given by the spell and no test is needed (ours).

**Sources opened**: arXiv text (full text, appendix); `tnc/tnc.py`,
`tnc/utils.py`, `data/afib_data.py` and the simulation scripts (in part).

### M-39 - TST (masked pretraining of a Transformer on numeric series)

**Family**: Transformer encoder, pretrained by filling masked values.

**Reference**: Zerveas, Jayaraman, Patel, Bhamidipaty, Eickhoff. *A
Transformer-based Framework for Multivariate Time Series Representation Learning*.
KDD 2021, 2114-2124,
[doi:10.1145/3447548.3467401](https://doi.org/10.1145/3447548.3467401). Read in
[arXiv:2010.02803](https://arxiv.org/abs/2010.02803) (v3).

**Implementation**:
[gzerveas/mvts_transformer](https://github.com/gzerveas/mvts_transformer)
(PyTorch, last push 2026-04-29). Licence: **MIT**.

**Data assumed**: **regular** numeric series with several variables.

**Axes**:

- A1a: none. A1b: positional encoding, learned.
- A2: linear projection of the row.
- A3: Transformer encoder with **batch** normalization instead of layer
  normalization.
- A4: the vectors of all dates are **concatenated**, so the length is fixed.
- A5a: variables concatenated. A5b: none. A6: none.
- A7a: whole series.
- A7b: masked values. 15% of the values are set to 0, **independently for each
  variable** and by segments of three dates on average, then predicted (squared
  error on these values only).
- A7c: pretraining, then fine-tuning of all the weights.
- A7d: published splits; pretraining uses the training samples only. The unit is
  not discussed.
- A8: none.

**Objective, supervision, cost**: self-supervised, then supervised. Quadratic in
the length.

**Reported strengths and limits** (source: the paper):

- Regression (Table 1, 6 datasets): average rank 1.33, against 3.5 for XGBoost.
  Pretraining helps on 3 of the 6 (Benzene: error 0.494 against 0.517 without).
- Classification (Table 2, 11 datasets), average accuracy: 0.748 pretrained, 0.742
  supervised only, 0.725 for ROCKET.
- Pretraining needs no additional data to help. In the table it is better on 7 of
  11 datasets, equal on one; the text says 8.
- Batch normalization is better than layer normalization (Table 11: Benzene, error
  0.516 against 2.053). The authors think that it limits the effect of outliers.
- **Frozen vectors are much worse than fine-tuned ones** (Table 12:
  InsectWingbeat, accuracy 0.236 against 0.687; Benzene, error 4.684 against
  0.494).
- Limit: weak on series with few variables.

**Own analysis**: Table 12 is a warning for an embedding library. A good score
after fine-tuning says little about the vector given by the pretrained encoder
alone, and TS2Vec (M-37), which compares **frozen** vectors, ranks this method
last. The two uses should be evaluated apart. **Paper and code**: no contradiction
found. The default positional encoding of the code is fixed; the commands of its
README ask for the learned one.

**Backbone mapping**:

- **Model: extends.** Pretraining needs the output per entity. The concatenation
  needs a fixed length; pooling or a first token would avoid it (ours). Batch
  normalization must exclude the padded rows (section 6).
- **Training: extends.** Random masks per variable and segment, with the original
  values as targets.

**Trajectories**: not handled. Masking one variable while the others stay visible
teaches the links between variables; masking one **sequence** of a trajectory
would do the same (ours, close to M-23 and its hidden modality).

**Interval and state**: paper silent. For a state sequence, hiding a whole spell
is the equivalent of the segment (ours), otherwise the neighbours give the answer.

**Sources opened**: arXiv text (full text, appendix); the model, mask and option
files of the repository.

### M-40 - RMTPP (recurrent marked temporal point process)

**Family**: recurrent network trained as a point process.

**Reference**: Du, Dai, Trivedi, Upadhyay, Gomez-Rodriguez, Song. *Recurrent
Marked Temporal Point Processes: Embedding Event History to Vector*. KDD 2016,
1555-1564, [doi:10.1145/2939672.2939875](https://doi.org/10.1145/2939672.2939875).
[PDF](https://people.mpi-sws.org/~manuelgr/pubs/rmtpp.pdf).

**Implementation**:
[dunan/NeuralPointProcess](https://github.com/dunan/NeuralPointProcess) (C++, last
push 2022-12-26). Licence: **no licence file**.

**Data assumed**: **events** with one type and an exact date.

**Axes**:

- A1a: features of the date, typically the gap since the previous event. A1b:
  order, through the recurrence.
- A2: embedding of the type.
- A3: simple recurrent network (ReLU).
- A4: the **last hidden state**, called the embedding of the history.
- A5a: one type per event. A5b: none. A6: none.
- A7a: every prefix of the sequence predicts the event that follows.
- A7b: point process: likelihood of the next type and of the next date.
- A7c: one stage. Long sequences are cut for the gradient.
- A7d: 90/10 by patient on MIMIC-II (585 for training out of 650). For the taxis,
  the sequence of a taxi is cut into pieces; the paper does not say whether the
  pieces of one taxi stay together.
- A8: none.

**Two parts to separate**:

- *What gives a vector*: the embedding of the type, the gap, the recurrent network
  and its last state. It is an ordinary encoder.
- *What models the next event*: a softmax on the type, and an **intensity**
  `exp(v.h + w * (t - t_j) + b)`, which has a closed-form likelihood. The expected
  date is computed by numerical integration. This part is a head and a loss, used
  in training only if one wants the vector.

**Objective, supervision, cost**: self-supervised (no label needed). Linear in the
length, sequential.

**Reported strengths and limits** (source: the paper):

- Error on the next type (Figure 7), against the best Markov chain: taxi 85.75%
  against 86.01%, Stack Overflow 51.4 against 55.04, MIMIC-II 17.49 against 19.38.
  The gaps are small on taxi and financial data.
- Error on the next date (Figure 7): taxi 0.9477 hours against 1.0217; MIMIC-II
  5.7639 against 5.9224 for a Hawkes process.
- Simulated data (Figure 6): learning type and date together is better than each
  alone (type: 27.16% of errors against 39.59%).
- The vector is **never evaluated** as a representation of a sequence.

**Own analysis**: despite its title, the paper shows that the vector predicts the
next event, not that it describes an individual. Between two events the intensity
can only rise or only fall, which is a strong assumption for care pathways, where
a visit may be planned at six months. **Paper and code**: no difference found on
the likelihood (code read in part). The script for MIMIC-II adds a second hidden
layer.

**Backbone mapping**:

- **Model: fits** for the vector: `RNNSequenceEncoder` with the gap as an entity
  feature. The gap has to be computed before, since an entity encoder sees one
  row. Efficient training needs the state at **every** event, that is an output
  per entity.
- **Training: extends.** Next type and next gap as targets, taken from the
  sequence; a softmax and an intensity as heads.

**Trajectories**: paper silent. In a merged stream (T2), the type and the sequence
of origin of the next event would be predicted together (ours).

**Interval and state**: paper silent. For contiguous states, the next event is the
next state and the gap is the **duration of the current spell**: the loss then
becomes a model of durations, the semi-Markov view (ours).

**Sources opened**: PDF (full text; Figures 6 and 7 read on the page image);
`intensity_nll_criterion_layer.cpp`, `joint_net.h` and the MIMIC-II script (in
part).

### M-41 - Transformer Hawkes process (THP)

**Family**: Transformer trained as a point process.

**Reference**: Zuo, Jiang, Li, Zhao, Zha. *Transformer Hawkes Process*. ICML 2020.
[arXiv:2002.09291](https://arxiv.org/abs/2002.09291) (v5).

**Implementation**:
[SimiaoZuo/Transformer-Hawkes-Process](https://github.com/SimiaoZuo/Transformer-Hawkes-Process)
(PyTorch, last push 2024-04-04). Licence: **MIT**.

**Data assumed**: **events** with one type and an exact date; optionally several
linked processes.

**Axes**:

- A1a: sines and cosines of the **date** in place of the position. A1b: none.
- A2: embedding of the type.
- A3: Transformer with a causal mask.
- A4: none described: one vector per event. The last one summarizes the history.
- A5a: one type per event. A5b: **structured version**: several processes placed
  on a graph are merged in one stream (T2); the attention receives the similarity
  between the nodes of the two events. A6: none.
- A7a: every prefix predicts what follows.
- A7b: likelihood of the point process, plus two separate losses on the next type
  and the next date. A7c: one stage.
- A7d: splits taken from earlier papers, unit not stated. For the error bars, the
  text says that test sets are drawn by sampling events.
- A8: none.

**Two parts to separate**:

- *What gives a vector*: embedding, time encoding and causal attention, `h(t_j)`.
- *What models the next event*: one intensity per type, `softplus(a * (t - t_j) /
  t_j + w.h(t_j) + b)`, whose integral is approximated by sampling or by
  trapezoids. The type and date are predicted by **linear heads**, not from the
  intensity.

**Objective, supervision, cost**: self-supervised. Quadratic in the length,
parallel, plus the cost of the integral.

**Reported strengths and limits** (source: the paper):

- Log-likelihood per event (Table 4). MIMIC-II: 0.820, against -0.52 for SAHP and
  -1.35 for RMTPP. StackOverflow: 0.042 against -1.86 for SAHP.
- Next type (Table 5), accuracy: MIMIC-II 85.3 against 83.2 for the neural Hawkes
  process (NHP); StackOverflow 47.0 against 46.3: smaller gaps than on the
  likelihood.
- Next date (Table 6), error: MIMIC-II 0.82, against 3.89 for SAHP and 6.12 for
  RMTPP.
- Table 7 (Retweets, log-likelihood): without any time -5.29, with positions
  -5.25, with the time encoding -2.03.
- The vector is **not evaluated** as a representation of a sequence.

**Own analysis**: the division by `t_j` makes the model depend on the origin of
time, and fails for an event at 0, which is what `'delay'` gives when T0 is the
first event. The use of a graph between processes is the interesting part for
trajectories. **Paper and code differ**, on the likelihood itself (`Utils.py`,
read, not run). The intensity at an event is computed from a state that already
contains this event, so its type is known. The integral between two events uses
the state of the second one, and only its type instead of the sum over types. A
recurrent layer is always added after the attention. The heads for the next type
and date are correctly shifted. We do not know whether the published likelihoods
come from this code; they should not be compared with those of other models before
a check.

**Backbone mapping**:

- **Model: extends.** The last vector alone fits in a `SequenceEncoder` subclass,
  but the losses need the output per entity.
- **Training: extends.** Next type and date as targets, and an integral over the
  time between events.

**Trajectories**: T2, with the origin as an embedding and a learned similarity
between sequences. Absent sequence: paper silent; it adds no event.

**Interval and state**: paper silent. Same reading as M-40 for the duration of a
spell.

**Sources opened**: arXiv text (full text, appendix); `Utils.py`,
`transformer/Models.py`, `Main.py`.

### M-42 - life2vec (a life as a text of events)

**Family**: Transformer pretrained on life-course registers.

**Reference**: Savcisens, Eliassi-Rad, Hansen, Mortensen, Lilleholt, Rogers,
Zettler, Lehmann. *Using sequences of life-events to predict human lives*. Nat.
Comput. Sci. 4, 43-56, 2024,
[doi:10.1038/s43588-023-00573-5](https://doi.org/10.1038/s43588-023-00573-5)
(record only). Read in [arXiv:2306.03009](https://arxiv.org/abs/2306.03009) (v1).

**Implementation**:
[SocialComplexityLab/life2vec](https://github.com/SocialComplexityLab/life2vec)
(PyTorch, last push 2024-02-28). Licence: **MIT**. Data and weights are not
public.

**Data assumed**: dated records of two **life domains**, work and health (Danish
registers, 2008 to 2015); static features.

**Axes**:

- A1a: age, and days since the start of 2008, each through Time2Vec (M-19). A1b: a
  "segment" with three values separates the records of one day.
- A2: a record is a **sentence** of 2 to 7 tokens. Numbers become classes by
  quantiles (100 for income).
- A3: Transformer with 5 layers; most of the heads look at neighbours only, the
  others use the approximate attention of Performer.
- A4: a first token, or a weighted mean of the tokens (mortality).
- A5a: one token per feature. A5b: **merged stream, one vocabulary** (T2); the
  domain is not marked, only the tokens tell it. A6: a "background" sentence (sex,
  origin, month and year of birth) placed first.
- A7a: the whole record until the end of 2015, the label after. Data are
  augmented: events dropped, dates moved by a few days, background hidden.
- A7b: masked tokens (30%), and detection of a changed order (reversed or
  shuffled).
- A7c: pretraining, then fine-tuning for each task: the vector of a person
  **depends on the task**.
- A7d: **by person**, 70/15/15 at random, over 3.25 million persons, the same
  split for pretraining and tasks. No split by time.
- A8: none.

**Durations**: weakly handled. For work, the share of the month covered by the
status, in 10 classes. For hospital contacts, the paper describes no duration, and
the code reads the admission date only. Long states (a job, a residence) are
repeated month after month, not described as spells.

**Objective, supervision, cost**: self-supervised, then supervised. Nearly linear
in the length for the approximate heads; at most 2,560 tokens.

**Reported strengths and limits** (source: the paper, arXiv version):

- Death within four years (Table A8), corrected MCC: 0.413, against 0.369 for a
  GRU, 0.340 for a network on counts, 0.149 for a logistic regression and 0.059
  for life tables.
- Emigration (Table A3): 0.168 against 0.144.
- Personality (Figure 3): significantly better than a recurrent network on two of
  the four items shown.
- Limits stated: persons aged 25 to 65 with regular work records, one country; not
  to be used for decisions on individuals.

**Own analysis**: it is the nearest to the life-course data of TanaT, and the
reference for the separation: one split by person, vocabulary and quantiles fitted
on the training part (checked in the code). Its representation is that of
**events**, not of states. A long record keeps the most recent events. The paper
is inconsistent on the number of local heads (four in the Methods, seven in Table
A5 and in the configuration). **Paper and code**: no other contradiction found in
the parts read.

**Backbone mapping**:

- **Model: extends.** Output per token for the pretraining, and several tokens per
  entity. A simpler version (ours) with **one vector per record**, from an entity
  encoder, fits.
- **Training: extends.** Masked tokens, changed order, augmentation, labels after
  a date.

**Trajectories**: T2 without a mark of origin. A person without any health record
simply has no health token; people with too few work records are left out of the
study.

**Interval and state**: treated as events. A spell with a start and an end, as in
TanaT, would need a token or a feature for its duration (ours; see M-17 and M-21).

**Sources opened**: arXiv text (full text, methods, appendix); `mlm.py`,
`embeddings.py`, `health.py`, `vocabulary.py`, `datamodule.py`, `cls_model.py` and
configurations.

### M-43 - Case-crossover contrast (our transposition, not a published method)

**Status of this card**: we found no paper that describes this method. The **design**
comes from epidemiology; its use to learn a sequence representation is **ours**, from the
definition given by the human (section 2, "Case-crossover strategy", which holds
the figure and the parameters). There is **no result** to report.

**Family**: within-individual contrast between two windows; any sequence encoder.

**Reference** (design): Maclure. *The Case-Crossover Design: A Method for Studying
Transient Effects on the Risk of Acute Events*. Am. J. Epidemiol. 133(2), 144-153,
1991,
[doi:10.1093/oxfordjournals.aje.a115853](https://doi.org/10.1093/oxfordjournals.aje.a115853).
The other sources are cited where they are used.

**Implementation**: none for this use, so no code and no licence to compare.

**Data assumed**: sequences or trajectories that hold a dated event of interest,
observed long enough before it.

**Axes** (ours):

- A1a: time relative to the **window**, never to the event. A1b, A2, A3, A4, A5a,
  A5b: free, those of the encoder.
- A6: static features are equal in all windows of an individual. In the matched
  task, any term that depends on them alone cancels out.
- A7a: the case window just before t0, and one or more earlier windows of the same
  individual. The event is absent everywhere before t0 in the span.
- A7b: *pooled* classification of the windows, or *matched* comparison, a softmax
  over the windows of one individual. Both are offered.
- A7c: alone, or as pretraining.
- A7d: by individual, before the windows are cut, with optional stratification.
- A8: with a linear score on fixed features, the matched task is the conditional
  logistic regression used in epidemiology: a natural baseline.

**Objective, supervision, cost**: supervised by the date of the event only. Cost
of the encoder, times the number of windows per individual.

**What the sources warn about, and what it means for a learned vector** (the
second part of each point is ours):

- **Trend.** With controls taken only before the event, a trend in the exposure
  biases the result (Navidi 1998,
  [doi:10.2307/3109766](https://doi.org/10.2307/3109766); Greenland 1996,
  [doi:10.1097/00001648-199605000-00003](https://doi.org/10.1097/00001648-199605000-00003)).
  An encoder sees many features at once, so it will use any trend it finds (age,
  denser records, new codes) to tell the later window from the earlier one.
- **Persistent exposure.** A chronic treatment, once started, is more often
  present in the later window; the bias grows with the share of persistent users
  (Hallas et al. 2016,
  [doi:10.1093/aje/kww079](https://doi.org/10.1093/aje/kww079); Bykov et al. 2020,
  [doi:10.1002/pds.5031](https://doi.org/10.1002/pds.5031)). The same holds for
  any state that is not left (a diploma, a chronic disease). This matters most for
  **state sequences**.
- **Controls after the event** (bidirectional design) resist trends, but require
  that the event does not change what follows (Navidi). This is false for care and
  life courses, and the settled rule keeps controls before t0, so this remedy is
  not available.
- **Time-stratified controls**: the period is cut in advance, for example by month
  and day of the week, and controls come from the stratum of the event. Janes et
  al. 2005
  ([doi:10.1097/01.ede.0000181315.18836.9d](https://doi.org/10.1097/01.ede.0000181315.18836.9d))
  recommend it for air pollution. As it also takes controls after the event, only
  its matching idea can be kept: a gap of whole weeks or of one year puts both
  windows at the same point of the calendar. It removes the season, not the trend.
- **Overlap bias**: a control chosen from the date of the event, as here, biases
  the usual conditional estimate. The bias is usually small, but hard to predict
  (Janes et al. 2005,
  [doi:10.1002/sim.1889](https://doi.org/10.1002/sim.1889)). We estimate no odds
  ratio, but the order of the windows still gives the class away.
- **Number of controls**: one control per case had about 14% of the efficiency of
  using the whole past year (Mittleman et al. 1995,
  [doi:10.1093/oxfordjournals.aje.a117550](https://doi.org/10.1093/oxfordjournals.aje.a117550)).
  Several control windows per individual should be possible.
- **Kind of event**: the design fits best brief exposures, immediate effects and
  abrupt outcomes (Maclure and Mittleman 2000,
  [doi:10.1146/annurev.publhealth.21.1.193](https://doi.org/10.1146/annurev.publhealth.21.1.193)).
  For an event that builds up slowly, both windows hold the same signs and the
  contrast is weak.

**A remedy that needs a decision** (ours): the **case-time-control** design
(Suissa 1995,
[doi:10.1097/00001648-199505000-00010](https://doi.org/10.1097/00001648-199505000-00010))
adds individuals without the event, with two windows at the same dates, to measure
the trend. The evidence is mixed: it removed the bias of persistent exposure in all
the simulations of Bykov et al., but only a part of it on the real data of Hallas
et al., and Greenland warns that it can also add confounding. Used as a **check**
only, it respects the settled rules: a model that separates the later window from
the earlier one as well in individuals **without** the event has learned the
trend, not the event.

**Comparison with the nearest methods**:

| | Pulled together, or ranked first | Compared with | Same individual? |
|---|---|---|---|
| **Case-crossover** | Window just before the event | Earlier windows, event absent | **Yes**; cases only |
| EBCL (M-15) | Windows before **and after** one event | Windows of other events of the batch | No: negatives are other events |
| TNC (M-38) | Windows close in time, no event needed | Distant windows, **unlabeled** rather than negative | **Yes** |
| NSCCS (M-16) | Periods where the outcome occurs | All the rest of the record, **also after** the outcome | **Yes**; cases only |

EBCL asks what the two sides of an event share, case-crossover what changes before
it. TNC suggests that some control windows already look like case windows, and
gives a way to weight them.

**Search for a published method** (2026-12-25, second search): four web searches
(case-crossover with contrastive learning on health records; with recurrent
networks, Transformers or embeddings; self-controlled contrastive pretraining;
case-crossover windows as negative samples), nine arXiv queries and three Europe
PMC queries combining "case-crossover", "self-controlled", "self-matched" or
"within-patient" with learning terms. **No method that learns a sequence
representation with this design was found.** Nearest, from their abstracts:
conditional logistic BART (Englert et al.,
[arXiv:2311.12016](https://arxiv.org/abs/2311.12016)), which puts regression trees
in the case-crossover likelihood, and ConvSCCS (Morel et al.,
[arXiv:1712.08243](https://arxiv.org/abs/1712.08243)), a convolutional
self-controlled case series. Both estimate effects. This is a search outcome, not
proof of absence.

**Backbone mapping**:

- **Model: fits.** Every `SequenceEncoder` can encode the windows, with a linear
  score on top.
- **Training: extends.** To add: windows of a given duration before t0; the check
  that the event is absent and the individual observed; items that group the
  windows of one individual; time relative to the window; the matched loss. The
  pooled task needs only the first two and the relative time, with one label per
  window.

**Trajectories** (ours): the event may come from one sequence, and the windows are
cut at the same dates in all of them. The sequence that holds the event must not
reveal it.

**Interval and state** (ours): cut the entities at the bounds of the window, and
never keep an end date later than the window: it would reveal the future.

**Sources opened**: abstracts only for Maclure 1991, Maclure and Mittleman 2000,
Mittleman 1995, Navidi, Greenland, Suissa, both papers of Janes, Hallas, Bykov,
Englert and Morel (full texts not accessible or not opened). Read in part: Shahn
et al. ([arXiv:2005.00221](https://arxiv.org/abs/2005.00221)), on the assumption
of no trend, and the tutorial of Tobias et al. 2024
([PMC10879751](https://pmc.ncbi.nlm.nih.gov/articles/PMC10879751/)), on
time-stratified controls.

### M-44 - ROCKET (random convolutions and a linear classifier)

**Family**: training-free transform; no gradient.

**Reference**: Dempster, Petitjean, Webb. *ROCKET: exceptionally fast and accurate
time series classification using random convolutional kernels*. Data Min. Knowl.
Discov. 34(5), 1454-1495, 2020,
[doi:10.1007/s10618-020-00701-z](https://doi.org/10.1007/s10618-020-00701-z).
Opened: [arXiv:1910.13051](https://arxiv.org/abs/1910.13051) (v1).

**Implementation**: [angus924/rocket](https://github.com/angus924/rocket) (Python,
Numba, last commit 2022-04-11). Licence: **GPL-3.0**, not reusable in tanat-embs.

**Data assumed**: **one numeric variable on a regular grid**, normalized. Varying
lengths and missing values are interpolated beforehand.

**Axes**:

- A1a: none; the date is the position. A1b: order, through the kernels.
- A2: raw value.
- A3: 10,000 random one-dimensional kernels: length 7, 9 or 11, centred normal
  weights, uniform bias, exponential dilation, padding or not at random.
- A4: two numbers per kernel, the **maximum** and the **proportion of positive
  values** (ppv), hence a vector of 20,000 values.
- A5a, A5b, A6: none (univariate).
- A7a: whole series. A7b, A7c: nothing is learned in the transform; a ridge or
  logistic classifier uses the vector.
- A7d: original splits of the UCR archive.
- A8: this is the method.

**What must be fixed or fitted**: the kernels are drawn once and must be
**stored**, or drawn again from the same seed. Their dilation depends on the
**length of the series**, so the length must be known when they are drawn. Nothing
else comes from the data. Only one hyperparameter, the number of kernels.

**Objective, supervision, cost**: no objective. Linear in the length and in the
number of series.

**Reported strengths and limits** (source: the paper):

- Best mean rank on the 85 UCR datasets (Figure 1), but **not significantly
  different** from HIVE-COTE, TS-CHIEF and InceptionTime. TS-CHIEF is ahead on the
  45 datasets held out during the design, not significantly.
- 1 h 50 min for training and test on the 85 datasets, against more than 6 days
  for InceptionTime (with a GPU) and more than 11 days for TS-CHIEF.
- On 43 other datasets, some with varying lengths, it beats nearest neighbours
  under DTW on 39.
- The ppv has the largest effect of all the choices; 5,000 kernels do nearly as
  well as 10,000.
- Several variables: left for later work.

**Own analysis**: a strong baseline for dense numeric series, far from sparse
codes. One-hot states on a daily or monthly grid are possible input, since each
state is then a 0/1 series; the paper does not test it. The vector is large and
not meant to be read. The maximum of a padded series would include the padding:
the mask must be used. **Paper and code**: no contradiction found.

**Related, outside the 57 cards**: COSTI (Bilski, Jastrzebska 2022,
[arXiv:2204.13467](https://arxiv.org/abs/2204.13467), read) carries the idea of
MiniRocket, a later version that keeps only the ppv, to **intervals without a
grid**: the ppv is computed exactly from the start and the end of each interval.
Figures in M-50.

**Backbone mapping**:

- **Model: fits**, for a pool on a regular grid. It can be offered as a
  `SequenceEncoder` with fixed random weights, or as a plain function outside
  `nn.Module`; no gradient is needed. The series length and the seed go in
  `config`. Several columns would need a rule to combine them (ours).
- **Training: out.** Nothing is trained; the classifier belongs to the caller.

**Trajectories**: paper silent. One vector per sequence can be concatenated (T3,
ours), but 20,000 values each.

**Interval and state**: paper silent on both. After writing a pool on a grid, by a
choice of ours:

- start, end and duration are kept up to the step of the grid;
- overlaps are kept with one 0/1 series per label;
- a gap is a run of zeros in all series;
- a state in progress stops at the last point of the grid, like a state that ended
  there.

**Sources opened**: arXiv PDF (full text, appendices not read),
`rocket_functions.py`.

### M-45 - Paragraph vectors (doc2vec)

**Family**: shallow embedding of a whole sequence, one learned vector per
sequence.

**Reference**: Le, Mikolov. *Distributed Representations of Sentences and
Documents*. ICML 2014, [PMLR 32(2)](https://proceedings.mlr.press/v32/le14.html).
[arXiv:1405.4053](https://arxiv.org/abs/1405.4053) (v2, opened).

**Implementation**: none by the authors for this method. Third-party versions
exist, for instance
[inejc/paragraph-vectors](https://github.com/inejc/paragraph-vectors) (PyTorch,
MIT), not compared.

**Data assumed**: a sequence of **words**, without dates.

**Axes**:

- A1a: none. A1b: order inside a small window only.
- A2: embedding of the word.
- A3: none (a single softmax layer).
- A4: no aggregation: the vector of the document is a **parameter**, learned at
  the same time as the words.
- A5a, A5b, A6: none.
- A7a: windows of consecutive words drawn from the document.
- A7b: predict a word. **PV-DM**: from the document vector and the previous words.
  **PV-DBOW**: from the document vector alone, no order.
- A7c: two stages: vectors, then a classifier.
- A7d: splits of the datasets. On IMDB, 75,000 training reviews give the word
  vectors; test reviews are embedded afterwards.
- A8: this is the method.

**A new individual**: its vector does not come from a function computed in one
pass. The words and the softmax are frozen, and the new vector is found by
**gradient descent**. It therefore needs an optimizer when used, and depends on
the random start (the second point is ours). The authors report 30 minutes for
25,000 reviews of 230 words on 16 cores.

**Objective, supervision, cost**: self-supervised. The table of document vectors
grows with the number of individuals.

**Reported strengths and limits** (source: the paper; error rates):

- Sentences (Table 1): 12.2% on two classes, against 14.6% for the best recursive
  network.
- Reviews (Table 2): 7.42%, against 8.78% for the best bag of word pairs. On long
  documents, the authors note that bags of words "perform quite well".
- Triplets of web paragraphs (Table 3): 3.82%, against 5.67% for weighted word
  pairs and 10.25% for the mean of word vectors.
- PV-DM alone gives 7.63% on the reviews; the sum in place of the concatenation
  gives 8.06%.

**Against these figures**: Mesnil, Mikolov, Ranzato, Bengio (ICLR workshop 2015,
[arXiv:1412.5335](https://arxiv.org/abs/1412.5335), read), with one author in
common, obtain an accuracy of **88.73%** on the reviews, below 91.87% for a bag of
word triples (their Table 2). They reach 92.6% only when training and test data
are **not shuffled**, and "consider this result to be invalid".

**Own analysis**: the order of the data is a trap to remember for every
evaluation. For care pathways the method is a cheap baseline, but its main
weakness is the new individual. A mean of code vectors has none of this cost.

**Backbone mapping**:

- **Model: breaks.** The backbone assumes that a vector is computed from features
  by a shared function. Here it is a parameter of one individual, and a new
  individual needs an optimization. It can only be offered beside
  `SequenceEncoder`, as an object with a `fit` and a `transform` that runs
  gradient steps. To store: words, softmax, vocabulary.
- **Training: extends.** The index of the individual in each item, windows of
  entities, negatives or a hierarchical softmax.

**Trajectories**: paper silent. One document per individual with the codes of all
sequences (T2) or one vector per sequence (T3) are both possible (ours).

**Interval and state**: paper silent on both: no start, end, duration, overlap or
gap. A state repeated at each step of a grid would count its duration through the
number of words (ours). State in progress: paper silent.

**Sources opened**: arXiv PDF (full text); Mesnil et al. (full text).

### M-46 - OMspell (optimal matching between spells)

**Family**: training-free, distance-based; no encoder. Baseline family only
(section 7, point 7).

**Reference**: Studer, Ritschard. *What Matters in Differences Between Life
Trajectories: A Comparative Review of Sequence Dissimilarity Measures*. J. R.
Stat. Soc. A 179(2), 481-511, 2016,
[doi:10.1111/rssa.12125](https://doi.org/10.1111/rssa.12125). Opened copy: [Geneva
archive](https://archive-ouverte.unige.ch/unige:78560).

**Implementation**: R package
[TraMineR](https://cran.r-project.org/package=TraMineR)
(`seqdist(method="OMspell")`). Licence: **GPL-2 or GPL-3**, not reusable.
Documentation read, code not compared.

**Data assumed**: **state** sequences on a discrete regular grid, contiguous.

**The method**: a sequence is a list of **spells** (a state and its duration `t`).
Edit costs apply to spells: insertion `c(a) + e(t-1)`; substitution `e|t1-t2|`
between two spells of the same state, and `g(a,b) + e(t1+t2-2)` between different
states. The **expansion cost** `e` sets the weight of durations. With `e = 0`,
only the order of distinct states counts.

**Axes**:

- A1a: duration of each spell, in the costs. A1b: order of the spells.
- A2: one state. A3, A4, A6: none. A5b: not treated here (see M-09).
- A7: nothing is learned.
- A8: this is the method.

**Objective, supervision, cost**: unsupervised. `n(n-1)/2` distances.

**Reported strengths and limits** (source: the paper):

- Three aspects are compared on simulated sequences of length 20: timing,
  duration, order (Figures 1 to 3 and 9). No measure is best for all.
- With a high `e`, OMspell follows durations; with a low one, order. The authors
  recommend it for both uses, with the matching value.
- It is not the choice for timing: they recommend Hamming, or distances between
  state distributions by period.
- Classic optimal matching does not suit the study of order. Costs taken from
  transition rates are discouraged.
- Not studied (their conclusion): sequences of unequal length, missing elements,
  normalized distances.

**What TanaT already offers** (submodule read, commit cd0af4b): sequence metrics
`edit`, `dtw`, `softdtw`, `lcs`, `lcp`, `linearpairwise` and `chi2`; entity
metrics `hamming`, `l2entity` and `combinedentity`. **There is no OMspell.** On a
state pool each entity is a spell, so `edit` with `hamming` ignores durations: it
is close to OMspell with `e = 0`. A duration stored as a feature and compared by
`l2entity` inside `combinedentity` gives a cost that grows with `|t1-t2|`, but the
insertion cost of `edit` is one constant, so a long spell costs no more to insert
than a short one. `chi2` compares the shares of time spent in each state, without
order.

**From a distance to a vector** (own analysis, except where cited):

- *Multidimensional scaling*: coordinates whose distances reproduce the matrix.
  The paper warns that optimal matching is **not Euclidean**, so some coordinates
  are not real numbers and must be dropped; it advises a Euclidean distance for
  this use. It gives coordinates to the individuals of the matrix only. A **new
  individual** needs an extension formula (Bengio et al., NIPS 2003, [abstract
  page](https://proceedings.neurips.cc/paper/2003/hash/cf05968255451bdefe3c5bc64d550517-Abstract.html);
  title and record only).
- *Distances to `k` reference sequences*: the vector is the list of the `k`
  distances (Pekalska, Duin 2002,
  [doi:10.1016/S0167-8655(02)00024-7](https://doi.org/10.1016/S0167-8655%2802%2900024-7);
  record only). A new individual costs `k` distances and nothing is computed
  again. What must be stored is the reference set, for instance medoids of the
  training part.

In TanaT, `compute_cross_matrix(pool_rows, pool_cols)` already returns this second
matrix, and the PAM and CLARA clusterers expose medoids. No scaling exists.

**Backbone mapping**:

- **Model: out.** No encoder. A vector of distances to references would live
  beside `SequenceEncoder`, on pools and not on tensors.
- **Training: out.** Nothing is trained. The references are fitted, and must come
  from the training part.

**Trajectories**: see M-09. Distances of several domains can be added (T6).

**Interval and state**: **states** are the native input.

- Start and end: only through the order of the spells; the calendar date is lost.
- Duration: explicit, weighted by `e`.
- Overlaps and gaps: impossible in a state sequence; a gap has to be a state.
- State in progress: paper silent. Its duration would be read as complete.
  TraMineR can count missing positions as one more state (`with.missing`, off by
  default).

**Sources opened**: paper PDF (full text); page of TraMineR on CRAN and the help
page of `seqdist`; TanaT metrics and clusterers.

### M-47 - Bag of events, durations and n-grams

**Family**: training-free features, then any classifier.

**References** (two, chosen because each uses the data type of tanat-embs and
compares the features with another method):

- *Care pathways*: Steinberg, Jung, Fries, Corbin, Pfohl, Shah. *Language Models
  Are An Effective Patient Representation Learning Technique For Electronic Health
  Record Data*. 2020, [arXiv:2001.05295](https://arxiv.org/abs/2001.05295). The
  subject is a learned model (CLMBR), but **counts of codes** are its reference,
  on 3.4 million patients with a separation by date.
- *Life courses*: Bolano, Studer. *The Link Between Previous Life Trajectories and
  a Later Life Outcome: A Feature Selection Approach*. LIVES Working Paper 82,
  2020,
  [PDF](https://www.centre-lives.ch/sites/default/files/2020-11/82_lives_bolano.pdf).
  Order, timing and duration written as features of a **state** sequence. The
  series states that each paper "receives only limited review".

**Implementation**: for the second, `seqpropclust` of the R package
WeightedCluster, named in the text; not opened, licence not checked. None linked
for the counts of the first.

**Data assumed**: dated **events** (first); yearly **states** (second).

**Axes**:

- A1a: counts per period before the prediction date: 0-30, 30-180, 180-365 days
  and beyond (first); time in each state per five years of age, and in total
  (second). A1b: order through **frequent subsequences** (second).
- A2: one column per code or state; the first also counts the ancestors of a code
  in the medical classifications.
- A3: none. A4: sum; presence or absence for the subsequences.
- A5b: work and family give separate columns, side by side (second).
- A6: demographic codes counted as events (first); used to correct the outcome
  beforehand (second).
- A7a: history before a date. A7b, A7c: none for the features.
- A7d: by date, the same patient may be in several parts (first); **no
  separation**, everything is estimated on one sample (second).
- A8: this is the method.

**N-grams and subsequences are not the same**: an n-gram is a run of `n`
consecutive elements; the subsequences of the second reference may skip states.
They are searched in the list of distinct successive states and kept if present in
at least 5% of the individuals. No paper on plain n-grams of care or life-course
sequences was selected; Le and Mikolov (M-45, Tables 2 and 3) and Mesnil et al.
give figures on texts, where pairs and triples of words do clearly better than
single words.

**Reported strengths and limits** (source: the papers):

- Steinberg et al., Table 3, AUROC of the counts and gain of CLMBR: mortality
  0.834 (+0.018), long stay 0.783 (+0.009), intensive care 0.792 (+0.045),
  readmission 0.809 (+0.005), abnormal HbA1c 0.700 (+0.056). The counts are ahead
  of a GRU trained end to end on four tasks of five, by 0.001 to 0.030 (within the
  error for readmission), and of word2vec on four of five.
- The counts need a strong classifier: boosted trees beat logistic regression by 4
  to 20.7%. The advantage of CLMBR is larger on small samples.
- Bolano and Studer, health of women (Table 6): adding a typology of trajectories
  does not improve the model significantly; two selected features do (AIC 1303
  against 1330). For income (Table 7), R2 is 0.09 against 0.06.
- Not all in favour: these are fits on the data used to select the features, not
  predictions. The two selection methods keep very different numbers of features.
  Missing data are left for later work.

**Own analysis**: this is the baseline that every learned encoder should be
compared with, and the cheapest one. The relative frequency of FIBS (M-51) and the
`chi2` metric of TanaT use the same idea: time spent in each state.

**What must be fitted**: the list of codes (a new code has no column), the
periods, the list of frequent subsequences and their threshold.

**Backbone mapping**:

- **Model: fits** for counts, and it exists already: `CategoricalEncoder`
  (one-hot), `IdentityEntityEncoder`, then `PoolingSequenceEncoder` with
  `pooling='sum'` give the counts, with `'mean'` the shares. Weighting by the
  duration, or splitting by period, takes an `EntityEncoder` subclass that reads
  `temporal`. **Extends** for n-grams and subsequences: they need neighbours, and
  a fitted list. No `nn.Module` is required in either case.
- **Training: out.** Nothing is trained. Cutting the history at a date is the
  window of A7a.

**Trajectories**: second reference: features per domain, side by side (T3). It
leaves the interactions between domains for later work. Absent domain: paper
silent.

**Interval and state**:

- *Events* (first): stays and treatments are codes on a day; start, end, duration
  and overlap: paper silent.
- *States* (second): duration through the time per state; start through the age
  period; order through the subsequences. Overlaps do not arise. A missing year is
  a state of its own. State in progress: paper silent; the window stops at age 40
  for all, so the last state is cut there.
- *Intervals* (ours): the sum of `end - start` per label works with overlaps; a
  gap is simply not counted, unless it has its own column.

**Sources opened**: both PDFs (Steinberg: methods and results; Bolano and Studer:
full text except the appendices); Mesnil et al. (M-45).

### M-48 - Z-Embedding (spectral vectors of interval relations)

**Family**: training-free features, then a matrix factorization.

**Reference**: Lee, Girdzijauskas, Papapetrou. *Z-Embedding: A Spectral
Representation of Event Intervals for Efficient Clustering and Classification*.
ECML PKDD 2020, 710-726.
[PDF](https://people.kth.se/~sarunasg/Papers/Lee2020Zembedding.pdf).

**Implementation**: [zedshape/zembedding](https://github.com/zedshape/zembedding)
(Python, last commit 2020-04-03). Licence: **none**.

**Data assumed**: **intervals** with a label, a start and an end. Overlaps and
instantaneous events are allowed.

**Axes**:

- A1a: none in the vector. A1b: the **relation** between two intervals (seven
  Allen relations: before, meets, overlaps, and so on).
- A2: label. A3: none.
- A4: for each sequence, the number of occurrences of each triple (label, label,
  relation); then a **singular value decomposition** of the table sequences x
  triples, once normalized, gives `d` coordinates (4 for one dataset, 8 for the
  others).
- A5a, A5b, A6: none.
- A7a: whole sequence. A7b, A7c: none.
- A7d: 10-fold cross-validation of the classifier.
- A8: this is the method.

**Pruning**: a triple is dropped if too few or too many sequences contain it, or
if the gap of a "before" relation is too long compared with the mean duration.

**Objective, supervision, cost**: unsupervised. All pairs of intervals of each
sequence are compared: quadratic in their number.

**Reported strengths and limits** (source: the paper):

- Clustering (Table 2, purity with k-means): 99.82 on BLOCKS and 83.12 on PIONEER;
  behind IBSM on CONTEXT (82.36 against 82.66).
- Classification (Tables 3 and 4, accuracy): 83.73 on HEPATITIS against 82.13 for
  STIFE; behind on CONTEXT (97.50 against 98.33) and on SKATING (93.58 against
  97.74 for IBSM).
- Up to 292 times faster than the other methods.

**Own analysis**: the three thresholds are chosen by a grid search on the accuracy
over the same data, so the figures are optimistic. The vectors are also built on
**all** sequences before the folds. The relation says that B follows A, not after
how long: a weakness for care pathways.

**Paper and code differ**: the code drops the first singular vector and normalizes
the rows, which the paper does not mention. A gap limit of 0 means no limit in the
code. In the grid search, the gap is passed at a position that is not read, so it
has no effect there.

**Backbone mapping**:

- **Model: extends.** A fitted object: list of triples kept, their totals over the
  sequences, and the singular vectors. The counts could be computed from one-hot
  features and `temporal (B,T,2)`, but the fit runs once on the training pool, as
  in `CategoricalEncoder`. No `nn.Module` is needed. **New sequences**: paper
  silent; the code projects them on the stored singular vectors.
- **Training: out.** Nothing is trained by gradient.

**Trajectories**: paper silent. The label can carry the sequence of origin (T2,
ours): relations between a treatment and a stay would then be counted.

**Interval and state**: **intervals** are the native input.

- Start and end: compared with those of other intervals, then lost.
- Duration: lost, except in the mean used by the threshold.
- Overlaps: explicit, several relations describe them.
- Gaps: only "before" or "meets"; the length serves for the pruning.
- Interval in progress: paper silent. Its end would decide the relation, so an
  unknown end makes the relation unknown.
- States: contiguous states give only "meets" and "before" (ours), so the method
  says little on them.

**Sources opened**: PDF (full text); `ZEmbedding.py`, `utils.py`.

### M-49 - Discretized gaps as tokens (action timing context)

**Family**: shallow embedding of tokens (skip-gram), with time written as words.

**Reference**: Matsui, Ferrara. *Characterizing Human Actions in the Digital
Platform by Temporal Context*. 2022,
[arXiv:2206.09535](https://arxiv.org/abs/2206.09535) (v2). No other publication
found in the record.

**Implementation**: none by the authors is linked. They use existing tools for the
n-gram embedding and for the choice of the number of components.

**Data assumed**: point **events** (actions of users on a platform). The
"intervals" of the paper are the **gaps between two actions**, not events with a
duration.

**Axes**:

- A1a: the gap between two actions is replaced by the class of a **mixture of
  exponential laws**; the class is a token `T1`, `T2`, and so on. `T0` marks a
  zero gap.
- A1b: order, in a sequence `A T A T A`.
- A2: one token per action.
- A3: none. A4: **none**: the paper gives vectors of tokens, not of users.
- A5a, A5b, A6: none.
- A7a: windows on groups of three consecutive tokens.
- A7b: predict the neighbours, with negatives; width 300.
- A7c: the mixture first, then the embedding.
- A7d: **no separation**: the study is descriptive.
- A8: shallow method.

**What must be fitted**: the mixture (by EM, on 10,000 gaps drawn at random), the
number of classes (by a description length criterion; three in the three
datasets), then the vectors.

**Objective, supervision, cost**: self-supervised, light.

**Reported strengths and limits** (source: the paper):

- Three datasets: 871 users of applications, 225,642 users of online courses, 49
  students. Users with fewer than 10 actions are removed.
- A score places each action between "long gap" and "short gap" by its similarity
  to reference vectors. Example (Figure 4): "Pause Video" differs by 0.45 between
  those who drop out and the others.
- No prediction task, and no comparison with another way of writing time.
- Averaging the vectors into one per user is said to lose the order, and is left
  for later work.

**Own analysis**: the interest is in the **classes learned from the data**, where
CEHR-BERT (M-13) fixes weeks and months by hand. Groups and weeks are embedded
separately, so their vectors are not in one space, and only scores can be
compared.

**Backbone mapping**:

- **Model: extends.** A fitted discretizer of gaps (mixture parameters), to be
  placed beside `CategoricalEncoder`. The gap of a row needs the previous row, so
  it has to be computed before the entity encoder. Once written as a categorical
  feature of the entity, any encoder can use it. The insertion of extra tokens is
  the same need as in M-13.
- **Training: extends.** Neighbouring tokens as targets, and negatives.

**Trajectories**: paper silent.

**Interval and state**: paper silent on both.

- Gaps: this is the subject, as classes; the exact value is lost.
- Start, end, duration, overlaps: none, since events have no duration. A duration
  could be cut into classes in the same way (ours); a negative gap (overlap) has
  no class.
- State or gap in progress: paper silent; the gap after the last action is not
  used.

**Sources opened**: arXiv PDF (full text).

### M-50 - SMILE (random subsequences of intervals as features)

**Full text not accessible.** This card is written from the abstract and from the
description and the tests made by another team (Bilski, Jastrzebska 2022, the
COSTI paper). Every statement says which one is used.

**Family**: training-free features, then a random forest.

**Reference**: Rebane, Karlsson, Bornemann, Papapetrou. *SMILE: a feature-based
temporal abstraction framework for event-interval sequence classification*. Data
Min. Knowl. Discov. 35(1), 372-399, 2021,
[doi:10.1007/s10618-020-00719-3](https://doi.org/10.1007/s10618-020-00719-3).

**Implementation**: none public according to the COSTI paper, whose authors
rewrote it. The previous method of the group, STIFE, is public
([leonbornemann/stife](https://github.com/leonbornemann/stife), GPL-3.0, not
reusable; not compared).

**Data assumed**: **intervals** with a label, a start and an end; instantaneous
events are allowed (COSTI paper).

**Axes** (from the COSTI paper):

- A1a: durations and dates, inside distances and summary statistics. A1b:
  relations between intervals.
- A2: label. A3: none. A5a, A5b, A6: none described.
- A4: four groups of features side by side: (1) 14 summary statistics, such as the
  number of events or the time spent at the maximum overlap; (2) distance to one
  reference sequence (medoid) **per class**; (3) counts of 75 relations between
  two labels; (4) distances to 75 short sequences drawn at random from the
  training part, called "e-lets". STIFE is the same without the fourth group.
- A7a: whole sequence. A7b: supervised selection. A7c: features, then classifier.
- A7d: unknown for the paper itself.
- A8: this is the method.

**What must be fitted**: the medoids (they need the **labels**), the 75 relations
(chosen by information gain, hence with the labels), the 75 e-lets. The first and
the last sets are examples of real individuals, to be stored with the model.

**Objective, supervision, cost**: supervised through the features. Cost: not read.

**Reported strengths and limits**:

- Abstract: tested on public datasets and on 14 new ones on adverse drug events;
  each group of features improves the results; the AUC is significantly better
  than the state of the art; the choice of the classifier and the number of
  features matter. The figures were not read.
- **Against this**, the COSTI paper (its Table II, accuracy, 10-fold
  cross-validation repeated 10 times, own rewriting) finds the e-lets of little
  use: SMILE and STIFE are within 0.016 on the eight datasets, for instance
  HEPATITIS 0.795 against 0.799. Its own method is better or equal everywhere
  (0.841 on HEPATITIS). The measure is not that of the abstract, and the datasets
  on drugs are not included.

**Own analysis**: the interest is to combine a distance to reference sequences
with simple statistics. The part that uses labels ties the vector to one task, so
it is not a general embedding.

**Paper and code**: not comparable, no public code.

**Backbone mapping**:

- **Model: extends.** A fitted object that works on pools, not an `nn.Module`. In
  TanaT, the distances could come from `compute_cross_matrix`, but the two
  distances of the method (IBSM, ABIDE) are not among its metrics. Counts of
  relations: same need as M-48.
- **Training: out.** Nothing is trained by gradient. The labels are needed by the
  fit.

**Trajectories**: unknown, text not read.

**Interval and state** (from the COSTI paper):

- Start and end: used in the relations and in the distances.
- Duration: in the summary statistics.
- Overlaps: number and time at the maximum overlap; relations. Two overlapping
  events of the same label are assumed not to occur.
- Gaps, interval in progress, states: not described; unknown for the paper itself.

**Sources opened**: abstract (OpenAlex); COSTI paper, arXiv PDF (sections I to
VI). Publisher's page of SMILE: refused.

### M-51 - FIBS (relative frequency and relations of intervals)

**Family**: training-free features, then a random forest.

**Reference**: Mirbagheri, Hamilton. *FIBS: A Generic Framework for Classifying
Interval-Based Temporal Sequences*. DaWaK 2020, 301-315,
[doi:10.1007/978-3-030-59065-9_24](https://doi.org/10.1007/978-3-030-59065-9_24).
Opened: [arXiv:1912.09445](https://arxiv.org/abs/1912.09445) (v2).

**Implementation**: in R according to the text, **no link found**.

**Data assumed**: **intervals** with a label, a start and an end. Two overlapping
intervals with the same label are not allowed.

**Axes**:

- A1a: share of time. A1b: relation between two labels.
- A2: label. A3: none.
- A4: two representations, used together or not:
  - **relative frequency**: total duration of a label divided by the duration of
    the sequence, from the first start to the last end;
  - **temporal relation**: for each pair of labels, the Allen relation (13 values,
    or none) between the **first occurrences** of the two labels.
- A5a, A5b, A6: none.
- A7a: whole sequence. A7b, A7c: none for the features.
- A7d: 10-fold cross-validation.
- A8: this is the method.

**What must be fitted**: the list of labels, and the labels to drop: those whose
mean relative frequency is under a threshold or over one minus this threshold. No
class label is used.

**Objective, supervision, cost**: unsupervised features. One column per label, and
one per pair of labels.

**Reported strengths and limits** (source: the paper):

- Accuracy on eight datasets (Table 6): 88.63 on average, against 87.88 for STIFE
  and 83.66 for IBSM. Against STIFE: four better, three worse, one equal; the
  difference is **not significant**.
- HEPATITIS 84.54 against 82.13; AUSLAN2 40.50 against 47.00.
- The figures of STIFE and IBSM are taken from the paper on STIFE, not computed
  again.

**Own analysis**: the relative frequency is a bag of labels weighted by duration
(M-47), the simplest vector for intervals and states, easy to read. The relation
of the first occurrences alone is a strong simplification: a second hospital stay
is ignored. Dividing by the length of the sequence hides the difference between a
short and a long follow-up; the total duration can be added.

**Paper and code**: no code to compare.

**Backbone mapping**:

- **Model: fits** for the relative frequency: an `EntityEncoder` subclass that
  multiplies the one-hot label by `end - start`, `PoolingSequenceEncoder` with
  `pooling='sum'`, then a division by the span of the sequence in a
  `SequenceEncoder` subclass. **Extends** for the choice of the labels, which is a
  fit. The relations of first occurrences can be computed in a `SequenceEncoder`
  subclass. No `nn.Module` is needed.
- **Training: out.** Nothing is trained by gradient.

**Trajectories**: paper silent. Labels of several sequences can be put together
(T2, ours).

**Interval and state**: **intervals** are the native input.

- Start and end: dates are lost; they serve for durations and relations.
- Duration: summed per label.
- Overlaps: allowed between different labels, so the shares can add up to more
  than 1.
- Gaps: not a feature; they lower the shares.
- Interval in progress: paper silent. The sequence stops at the last end, so an
  unknown end leaves both the share and the total undefined.
- States: paper silent; the shares then add up to 1, as in the `chi2` metric of
  TanaT.

**Sources opened**: arXiv PDF (full text).

### M-52 - INSTINCT (intervals drawn on a grid, then convolutions)

**Full text not accessible.** This card is written from the abstract and from the
public code, read in part. What only the paper could say is marked as unknown.

**Family**: convolutional network on a grid of 0/1 series.

**Reference**: Harel, Moskovitch. *INSTINCT: Inception-based Symbolic Time
Intervals series classification*. Information Sciences 642, 119147, 2023,
[doi:10.1016/j.ins.2023.119147](https://doi.org/10.1016/j.ins.2023.119147).

**Implementation**: [omerh18/INSTINCT](https://github.com/omerh18/INSTINCT)
(Keras, last commit 2023-03-11). Licence: **none**.

**Data assumed**: **intervals** with a symbol, a start and an end, on **integer**
times (code).

**Axes** (from the code):

- A1a: date and duration through the position on the grid. A1b: order, by
  convolution.
- A2: one column per symbol.
- A3: three layers of three parallel convolutions (widths 20, 30 and 40, 8 filters
  each), after a reduction to 32 columns, with batch normalization.
- A4: mean by groups of three time steps, then **everything is put end to end**; a
  global mean is an option, off by default. Three networks are averaged.
- A5a, A5b, A6: none.
- A7a: whole sequence. A7b: supervised classification. A7c: one stage.
- A7d: 10 folds, in the order of the file.
- A8: none.

**The grid**: a table (time steps x symbols) where each interval adds 1 from its
start to its end, both included. Its length is the **largest end found in the
whole dataset**.

**Objective, supervision, cost**: supervised, cross-entropy. Linear time
complexity (abstract).

**Reported strengths and limits**:

- Abstract: better than seven recent methods and three deep baselines on six
  public datasets.
- Files of results in the repository, best setting, accuracy: AUSLAN2 0.63,
  HEPATITIS 0.920, SKATING 0.994, and 1.0 for BLOCKS, CONTEXT and PIONEER; an LSTM
  gives 0.57, 0.795 and 0.911 on the first three. The README presents them as the
  results of the paper; we could not compare.

**Own analysis**: in the script that studies the settings, the **test fold is
given as validation data**, the best epoch is kept according to the accuracy on
it, and settings are compared on the same accuracy. The figures of the result
files are therefore probably too high. The README says that the scripts are those
of the paper; what the text says about it is unknown to us. The grid itself is
simple and loses little. Like M-44, it asks for a time step and a common length.

**Paper and code**: not comparable, text not read.

**Backbone mapping**:

- **Model: fits**, for a pool with integer or rounded times: a `SequenceEncoder`
  subclass can draw the grid from one-hot features and `temporal (B,T,2)`, then
  apply the convolutions; its length and step go in `config`. With the default
  aggregation the length is fixed for ever, so a later or longer individual must
  be cut. The width of the vector, before the last layer, depends on it too.
- **Training: fits.** Whole sequences, one label, the loss is the caller's.

**Trajectories**: unknown, text not read. Several interval sequences can share the
grid, one group of columns each (T1, ours).

**Interval and state** (from the code):

- Start, end and duration: kept, up to the step.
- Overlaps: kept, including two intervals with the same symbol, which add up to 2.
- Gaps: rows of zeros.
- Interval in progress: not handled; an end is required.
- End of the sequence: the rows after it are zeros as well, so **"nothing happens"
  and "no longer observed" are the same**. The padded rows also enter the batch
  normalization.
- States: one symbol at a time on the grid (ours).

**Sources opened**: abstract (page of the author's university); README,
`representation_generator.py`, `classifier.py`, `hyper_params_study.py` and its
configuration, result files.

### M-53 - Categorical functional data analysis (cfda)

**Family**: training-free, functional data; principal components.

**Reference**: Preda, Grimonprez, Vandewalle. *Categorical Functional Data
Analysis. The cfda R Package*. Mathematics 9(23), 3074, 2021,
[doi:10.3390/math9233074](https://doi.org/10.3390/math9233074) (CC BY). The theory
comes from Deville (1982) and Saporta, not opened.

**Implementation**: [modal-inria/cfda](https://github.com/modal-inria/cfda) (R, by
the authors, version 0.12.1, last commit 2025-01-28). Licence: **AGPL-3**, not
reusable.

**Data assumed**: one **state** at each time, in **continuous time**, on the
**same interval `[0, T]`** for all.

**The method**: each state `x` receives a function of time `a_x(t)`, its **optimal
encoding**. The coordinate of an individual is the sum, over its path, of the
integral of the function of the state it is in. The functions are chosen so that
the coordinates explain as much as possible of the state at every date: a multiple
correspondence analysis with infinitely many dates. Each function is a combination
of `m` basis functions (splines).

**Axes**:

- A1a: exact dates and durations, through the integrals. A1b: only what the dates
  imply.
- A2: a function of time per state. A3: none.
- A4: **integral over time**, then a projection. With constant functions by period
  as a basis, the raw table is the **time spent in each state in each period**
  (their Example 1).
- A5a, A5b, A6: none.
- A7a: whole path on `[0, T]`. A7b, A7c: none by gradient.
- A7d: none.
- A8: this is the method.

**What must be fitted**: the coefficients of the functions, from an eigenvalue
problem of size `m` x number of states. To choose: basis, `m`, number of
components.

**Objective, supervision, cost**: unsupervised. The integrals dominate; they are
linear in the number of individuals and computed in parallel. 150 seconds for
1,317 paths on 7 cores.

**Reported strengths and limits** (source: the paper):

- Care paths of patients with a severe infection, four states per month: without
  follow-up, followed, treated, infection suppressed. The first component opposes
  the first and the last states; four clusters are built on the components that
  hold 90% of the variance.
- Follow-up differs between patients, which "does not meet the constraints": only
  those followed for **at least 18 months** are kept, and cut at 18 months. This
  leaves 1,317 of 2,929.
- Simulation with a known solution (Table 1): the first eigenvalues are well
  estimated, the fifth is not with 5 basis functions (0.0216 against 0.0333).
- Every state must be possible at every date; otherwise its function is not
  defined there.
- Missing and noisy dates are left for later work. No prediction task, no
  comparison.

**Own analysis**: the closest method to the state sequences of TanaT: exact
durations, few coordinates, readable curves. The price is the common interval:
dropping short follow-ups selects patients, and those who die or leave early are
the first to go. Cardot and Peltier (M-54) show that a rare state can take a whole
component.

**Paper and code**: no contradiction found (code read in part). Two facts on the
code: `predict` gives the coordinates of **new individuals**, which the paper does
not describe; `cut_data`, when `Tmax` is after the last date of an individual,
**prolongs the last state to `Tmax` by default** (`prolongLastState="all"`),
without a warning by default.

**Backbone mapping**:

- **Model: extends.** A fitted object with `fit` (functions) and `transform`
  (integrals, then a product), beside `SequenceEncoder`. No `nn.Module` is needed.
  Once fitted, the transform is a sum over entities of a function of state, start
  and end, so it could also be written as an `EntityEncoder` with fixed weights
  and `pooling='sum'` (ours).
- **Training: out.** Nothing is trained by gradient.

**Trajectories**: paper silent. One set of coordinates per state sequence, side by
side (T3, ours).

**Interval and state**: **states** are the native input.

- Start and end: exact, relative to a common origin.
- Duration: exact.
- Overlaps: impossible, one state at a time.
- Gaps: impossible; a gap must be a state. The code can add one, "Not observed",
  after the last date, if asked.
- State in progress at the end: harmless if everyone is observed until `T`, since
  the path is cut there. Before `T`, the individual is dropped (paper) or its last
  state prolonged (default of the code). For the share of each state over time,
  the paper offers both readings: the last state lasts (default), or the rest is
  missing.

**Sources opened**: PDF (full text); `predict.R`, `pretreatment.R`, `check.R`,
`encoding.R` (in part).

### M-54 - Functional principal components of state indicators

**Family**: training-free, functional data; principal components.

**Reference**: Cardot, Peltier. *Statistical description and dimension reduction
of continuous time categorical trajectories with multivariate functional principal
components*. 2025, [arXiv:2502.09986](https://arxiv.org/abs/2502.09986) (v6,
October 2026).

**Implementation**:
[Chemosens/ExternalCode](https://github.com/Chemosens/ExternalCode/tree/main/MFPCAWithCategoricalTrajectories)
(R scripts by the authors, last commit 2026-10-01). Licence: **none**. It relies
on the R package MFPCA.

**Data assumed**: **states** in continuous time on a common interval; **several
states at once, or none, are allowed**.

**The method**: each state becomes a 0/1 function of time. The analysis is an
ordinary principal component analysis of these functions taken together: mean
curves (the share of individuals in each state at each date) and a few **modes of
deviation**. The coordinate of an individual is the sum over states of the
integral of (its 0/1 function minus the mean) times the mode.

**Axes**:

- A1a: exact dates and durations in theory. A1b: only what the dates imply.
- A2: one 0/1 function per state, with an optional weight that gives more
  importance to rare states.
- A3: none. A4: integral over time, then a projection.
- A5a: several states at once. A5b: see below. A6: none.
- A7a: whole path. A7b, A7c: none by gradient. A7d: none.
- A8: this is the method.

**What must be fitted**: the mean curves and the modes. To choose: grid, basis,
weights, number of components.

**Objective, supervision, cost**: unsupervised. Cost: paper silent.

**Reported strengths and limits** (source: the paper):

- Consistency of the estimates is proved under weak conditions.
- 150 tastings by 50 people of three controlled products, eight sensations, time
  set to `[0, 1]`: the first two components (23 and 11% of the variance) separate
  the three products.
- Against cfda (M-53) on the same data: the first axes agree (correlation 0.93),
  but the second axis of cfda is taken by a rare state. The curves are found
  easier to read, since they add to a share instead of multiplying it.
- The variance is spread over many components, as the functions have jumps.
- Error on the dates (supplement D): small errors change little; large ones hurt
  the second component more.
- Prediction is presented as a possible use, "not difficult" on this example,
  **without a figure**.

**Own analysis**: it accepts overlaps, which cfda does not, so it also suits
**intervals** with several labels (treatments, stays). Setting the time of each
path to `[0, 1]` erases the total duration: acceptable for a tasting, wrong for a
follow-up. The same 50 people give the three groups, so the 150 paths are not
independent as the theory asks.

**Paper and code**: no contradiction found. The theory assumes that every date is
observed; the script, like the experiments of the paper, uses a **grid of 100
points** and 8 splines, so a state shorter than a step can disappear.

**Backbone mapping**:

- **Model: extends.** Same form as M-53: a fitted object with `fit` and
  `transform`, no `nn.Module`. The transform is a sum over entities of the
  integral of a mode between start and end, minus a constant (ours). **New
  individuals**: not described, but the formula of the coordinate applies once the
  mean and the modes are stored (ours).
- **Training: out.** Nothing is trained by gradient.

**Trajectories**: the conclusion suggests taking several categorical trajectories
of one individual **together**, their 0/1 functions put side by side. This is the
grid strategy (T1) without the crossed alphabet. Not tested. Absent sequence:
paper silent.

**Interval and state**: **states** are the native input; intervals fit as well.

- Start, end, duration: exact in theory, up to the grid in practice.
- Overlaps: allowed, each state has its own function (tested in supplement B, with
  up to 1.5 states at once on average).
- Gaps: all functions at 0, a legitimate value; not distinguished from "not
  observed".
- State in progress: the common interval ends for all. In the script, the last
  state is prolonged to the end of the grid.

**Sources opened**: arXiv PDF (full text and supplement); the TDS script,
`getIndicators.R`, `prepareForMFPCA.r`, README files.

### M-55 - CAREER (Transformer on yearly job sequences)

**Family**: causal Transformer, pretrained then fine-tuned.

**Reference**: Vafa, Palikot, Du, Kanodia, Athey, Blei. *CAREER: A Foundation
Model for Labor Sequence Data*. Transactions on Machine Learning Research,
12/2023. [arXiv:2202.08370](https://arxiv.org/abs/2202.08370) (v4, opened).

**Implementation**:
[keyonvafa/career-code](https://github.com/keyonvafa/career-code) (PyTorch, on a
modified copy of fairseq, last commit 2024-04-23). Licence: **MIT**. The resumes
are not public.

**Data assumed**: **state** sequence on a **yearly grid**: one job per year among
330, plus unemployed, out of the labour force and student in the surveys.

**Axes**:

- A1a: calendar year as a category. A1b: position (sines).
- A2: embedding of the job.
- A3: causal Transformer: 12 layers, width 192, 3 heads, 5.6 million parameters.
- A4: the **output at the last year** is the representation of the past career.
- A5a: job, year, education and place are embedded and **added**. A5b: none.
- A6: sex and ethnicity are added at every year, for the surveys only.
- A7a: every prefix predicts the next year.
- A7b: next job, **in two steps**: does the person change job, and if so, for
  which one.
- A7c: pretraining on 23.7 million resumes, then fine-tuning on a survey of about
  10,000 persons.
- A7d: random, 70/10/20, one sequence per person. For the forecasts, training
  stops in 2014, for the resumes as well. For wages, the vectors are frozen and
  tested on persons left out of the training.
- A8: none.

**Objective, supervision, cost**: self-supervised. Quadratic, on short sequences
(5 to 20 years on average). 18 hours of pretraining on one GPU, 7 to 23 minutes of
fine-tuning.

**Reported strengths and limits** (source: the paper; perplexity, lower is
better):

- Best on the three surveys (Figure 2a): 13.88, 11.32 and 14.15, against 16.21,
  13.09 and 16.20 for a **bag of jobs**.
- Pretraining brings most of the gain: 14.79, 12.00 and 15.22 without it. Under
  20,000 resumes, it brings nothing.
- The two-step prediction also helps the baselines (Table 8). A bag of jobs with
  two steps gets 15.11 on the third survey.
- Forecast at six years (Table 1): 30.19 against 36.29 for the bag of jobs.
- **Vector used elsewhere**: added to a wage regression, R2 goes from 0.431 to
  0.504 (Table 3); 0.493 without pretraining.
- Without fine-tuning the model is very poor on the surveys, because states such
  as "unemployed" are absent from the resumes.

**Own analysis**: without pretraining, CAREER does not beat a bag of jobs with two
steps on the third survey (15.22 against 15.11): the gain comes from the volume of
data, as in M-42. The idea to keep is the **two-step loss**: on a grid of states,
"no change" is by far the most frequent answer, and a plain next-state loss mostly
learns it. The test of the frozen vector on another variable is a good model for
an evaluation.

**Paper and code**: no contradiction found on the architecture and the two-step
output (read in part). The README trains for 50,000 steps where the paper uses
85,000, and says so.

**Backbone mapping**:

- **Model: fits** for the vector: a `SequenceEncoder` subclass, causal, that
  returns the last valid position. Efficient training needs the output at
  **every** entity.
- **Training: extends.** Next state as a target, taken from the entities; the
  two-step loss; a load of pretrained weights with new states.

**Trajectories**: not handled. Education and place are written as features of the
job, on the same grid (T1).

**Interval and state**: jobs are **states** cut into years.

- Start and end: to the year. The authors of M-56 give this as its main limit.
- Duration: number of repetitions of the same state.
- Overlaps: removed; the longest job of the year is kept, in case of a tie the one
  that started first.
- Gaps: years without a job are **dropped** in pretraining; only the calendar year
  shows the jump. In the surveys, absence of work is a state, but rows with a
  missing state are dropped, and recent waves are every two years.
- State in progress: paper silent; the sequence stops at the last year, and
  nothing marks it.

**Sources opened**: arXiv PDF (full text, appendices); README, `transformer_lm.py`
and `cross_entropy.py` (in part).

### M-56 - Life Sequence Transformer (generator of dated life events)

**Family**: causal Transformer that generates sequences.

**Reference**: Cabezas, Montorsi. *Life Sequence Transformer: Generative Modelling
of Socio-Economic Trajectories from Administrative Data*. 2025,
[arXiv:2506.01874](https://arxiv.org/abs/2506.01874) (v2, January 2026).

**Implementation**:
[albcab/life-sequence-transformer](https://github.com/albcab/life-sequence-transformer)
(PyTorch, from the code of life2vec, last commit 2026-11-17, later than the
paper). Licence: **MIT**. The data are not public.

**Data assumed**: work **spells** (start month, duration, status, income, sector
and others) that may overlap, plus benefits and pensions.

**The writing of time**: a life is cut into **years**. In each year, an event is a
run of tokens: `MONTH_x` (start), status, income and other attributes, `DUR_x`
(duration in months, 1 to 12). `[EOY]` ends the year. A year without an event is
written `MONTH_1 DUR_12`, with nothing in between.

**Axes**:

- A1a: start month and duration as **tokens**; year and age as vectors (after
  Time2Vec, with a bounded trend and sines). A1b: position.
- A2: one token per attribute value; income in 100 classes; vocabulary of 661.
- A3: 10 layers, width 240, 8 heads, with an approximate attention (Performer) of
  linear cost; 10.1 million parameters.
- A4: **none**: the model gives the next token, not a vector of the person.
- A5a: attributes are successive tokens. A5b: all domains in one stream.
- A6: sex, place and date of birth as first tokens.
- A7a: the last 1,560 tokens, cut by whole years.
- A7b: next token. A7c: one stage. A7d: 70/15/15, one sequence per person.
- A8: none.

**Objective, supervision, cost**: self-supervised. 1.65 million persons, 210 hours
on one GPU.

**Reported strengths and limits** (source: the paper):

- Accuracy on the next token (Table 1): 0.62 with no known year, 0.70 with ten.
- The generated lives reproduce known effects (Table 2): loss of income after a
  birth, 22.6% against 25.1% in the data over three years.
- Limits stated: a legal threshold at age 40 is smoothed. In a window of 12 months
  around it, the effect is 0.21 month against 4.18. Results also depend on where
  the history is cut.
- Beyond the years of training, sequences often stop being valid after 7 or 8
  years; 5% are still valid after 20.
- No comparison with another model.

**Own analysis**: it is the most complete way of writing intervals found among the
Transformers: start, duration, overlap and empty periods are all present. It shows
that these can be tokens, with no change to the attention. But the last state is
never evaluated as a representation. Only persons with data until the last year
are kept, which removes those who left early.

**Paper and code**: no contradiction found on the writing of the events (read in
part). The code expects rows already cut by year: an event that crosses a year is
**skipped**, with a message.

**Backbone mapping**:

- **Model: extends.** One entity becomes several tokens; this can be done inside a
  `SequenceEncoder` subclass. The choice of a vector (last state, or a mean) is
  ours. An output per token is needed for the training.
- **Training: extends.** Next tokens as targets. Generation needs a decoder and a
  loop, outside the scope of an encoder.

**Trajectories**: the abstract speaks of events "across life domains". In the
data, all come from one social security source; health and education are given as
a possible extension. The domain is the status token (T2). Absent domain: paper
silent.

**Interval and state**: **intervals** are the native input.

- Start: month token, plus the year. End: not written, given by the start and the
  duration.
- Duration: in months, **at most 12**. A job of ten years is ten events of 12
  months; the model must see that they follow each other. The total duration is
  not written.
- Overlaps: allowed; events are ordered by start, and those that start in the same
  month are put in a **random** order.
- Gaps: not written inside a year (they follow from start and duration), written
  as an empty event for a whole year.
- Event in progress: everyone is observed until December 2015, so the last event
  ends there. If the history is cut inside a year, the code shortens the event to
  that month and does not write `[EOY]`: the shortened event looks finished.

**Sources opened**: arXiv PDF (full text, supplement); README, `tasks/base.py` and
`vocabulary.py` (in part).

### M-57 - Life-course LSTM (one vector per child, one per year)

**The publication is a one-page conference abstract.** It gives no detail on the
model and no figure. This short card holds what it says; the rest is marked as
unknown.

**Family**: recurrent network.

**Reference**: Reichert. *Describing multidimensional life course sequences
capturing a child's context using vector embeddings*. International Journal of
Population Data Science 11(5), 3752, 2026,
[doi:10.23889/ijpds.v11i5.3752](https://doi.org/10.23889/ijpds.v11i5.3752) (CC BY
4.0).

**Implementation**: none linked.

**Data assumed**: yearly indicators in several domains (income and wealth of the
parents, moves, family configuration), from Dutch registers, for children born in
2013, over their first 12 years.

**Axes**:

- A1: position in the sequence of years; the use of dates is unknown.
- A2: "a wide variety of indicators"; types and encoding unknown.
- A3: LSTM.
- A4: **two outputs**: one vector for the whole sequence, and one per year. How
  each is computed is unknown.
- A5b: several domains encoded together. How they are joined is unknown.
- A6, A7a to A7d: unknown, **the objective of the training included**.
- A8: none; the vectors are clustered afterwards.

**Objective, supervision, cost**: unknown.

**Reported strengths and limits**: none in figures. The uses are:

- clusters of children from the vector of the whole sequence;
- a measure of **instability**: the distance covered in the space of vectors from
  one year to the next;
- correlation of both with the situation of the parents before the birth, or with
  outcomes in adolescence.

The text announces "eleven yearly embeddings" for years "1 to 12", which do not
match.

**Own analysis**: it is the only card where a vector **per year** is used for
itself, and not only to train. A distance between successive vectors is easy to
compute, but its meaning depends on the space: with an LSTM, the state also moves
when nothing changes in the life. A reference such as the distance between two
years with the same indicators would be needed.

**Paper and code**: no code.

**Backbone mapping**:

- **Model: fits** for the vector of the sequence: `RNNSequenceEncoder` with
  `rnn_type="lstm"` on one pool with a row per year and the indicators as
  features, as far as the abstract tells. The yearly vectors need an **output per
  entity** (extends).
- **Training: not judged**: the objective is not stated.

**Trajectories**: several domains on the same yearly grid, probably T1; the
abstract does not say it. Absent domain: silent.

**Interval and state**: yearly states or values.

- Start and end: silent; at best to the year.
- Duration: silent; on a grid, the number of repetitions (ours).
- Overlaps: domains are parallel; inside a domain, silent.
- Gaps, missing years: silent.
- State in progress: silent; the window is the same for all (12 years).

**Sources opened**: PDF (one page, the whole publication).

## 5. Coverage and methods left out

**57 cards, 0 candidates.** All the methods that the human decided to keep on
2026-12-25 are now cards: the 49 agreed first and 8 of the 10 found by the search
on interval and state sequences. By main axis: trajectories (M-04 to M-09), care
pathways (M-10 to M-18), time (M-19 to M-26), entity features (M-27, M-28),
backbone and aggregation (M-29 to M-32), several features and static features
(M-33 to M-36), learning strategy (M-37 to M-43), shallow, training-free or
distance-based (M-44 to M-47), intervals (M-48 to M-52), states and life courses
(M-53 to M-57). M-01 to M-03 are the first examples.

Two cards could not be written from the full text, which is closed: SMILE (M-50)
and INSTINCT (M-52). The publication behind M-57 is a one-page abstract.

**Left out** (decided by the human, 2026-12-25): two multi-state survival models,
whose output is a risk and not an embedding: a neural ODE with a latent variable
per individual (Groha, Schmon, Gusev 2020,
[arXiv:2006.04893](https://arxiv.org/abs/2006.04893)) and MSnet (Cottin, Zulian,
Katsahian, Guilloux 2026,
[PMLR 333:245-277](https://proceedings.mlr.press/v333/cottin26a.html)).

**Coverage remarks.** Interval and state sequences remain the weakest part, but
less empty than the first two searches suggested. A bounded search (nine queries
on 2026-12-25: interval sequence embedding, symbolic time intervals with neural
networks, features for interval sequences, duration-aware embeddings, temporal
abstraction, life-course sequences, spells and careers, semi-Markov and
multi-state models, categorical functional data) gave four groups. The full
reading corrects the first impression as follows:

- **Intervals**: features (M-50, M-51), spectral vectors (M-48) and one neural
  method (M-52), all evaluated by classification on the same few public datasets
  (M-48 also by clustering). Only M-52 and the summary statistics of M-50 keep
  durations at the level of one interval; M-51 sums them per label; M-48 **loses**
  them. M-49, listed here at first, is about gaps between point events.
- **States in continuous time**: two functional data methods (M-53, M-54) with
  exact durations, few coordinates and no training by gradient. Both ask for a
  common observation interval. M-54 accepts several states at once, M-53 does not.
- **Life-course and career sequences**: durations are counted in steps of the
  yearly grid (M-55) or written in months, 12 at most, for each year (M-56). M-57
  says nothing on this point.
- **Multi-state and semi-Markov networks**: they model transitions and the time
  spent in a state; their output is a risk, not an embedding (left out above).

**Transformers with the start and the end of intervals.** The first version of
this document said that none had been found that takes both as input and returns a
vector of the sequence. After the full reading, the statement holds in this
narrower form: the **input** exists, the **vector** does not. M-56 writes the
start month and the duration of each event as tokens, overlaps included, but it is
a generator: no vector of a person is defined or evaluated, and an event is cut at
each year. In M-42 the duration is only a class, and in M-13 a visit has a start
and an end token without its duration. This is a search outcome, not proof of
absence.

**Found while reading, not a card**: COSTI (Bilski, Jastrzebska 2022,
[arXiv:2204.13467](https://arxiv.org/abs/2204.13467)) computes the random
convolutions of the ROCKET family directly on intervals, without a time step, and
is ahead of SMILE and STIFE on seven datasets and equal on the eighth, in its own
tests (Table II). It is cited in M-44 and M-50; adding it as a card would be a
decision for the human.

Among the 57 cards, those that treat these types are: M-09, M-16, M-17, M-21 and
M-46 to M-57 except M-49, plus, weakly, M-42 (share of the month covered by a work
status) and M-13. M-47 does so for one of its two references. For the others the
paper is silent, and any adaptation is ours. **An interval or a state still in
progress at the end of the observation is nearly never discussed** in the papers
M-44 to M-57 that could be read. Only M-53 speaks of it, for the shares of states
over time: the last state is read as lasting, or as missing afterwards. For the
vectors, individuals not observed long enough are dropped (M-53, M-56).

## 6. Notes for TASK-002

Ideas observed while mapping, not proposals.

- Most time-aware recurrent and attention models derive a gap, or a duration,
  from `temporal` and `mask` (M-23 and M-24 use the date itself). The derivation
  (first difference, unit, masking of padding, treatment of `(B,T,2)`) is a
  shared building block.
- A per-entity contextual output `(B,T,D)` is required by any method trained on
  masked, next-event, forecasting or point-process objectives (BEHRT,
  Transformer Hawkes, RMTPP); the backbone returns `(B,D)` only.
- Observation-level tokens (STraTS, SeFT) need an observation mask and the
  column groups (`feature_dims`) at the encoder, unless the pool has one row per
  observation. GRU-D, mTAN and Neural CDE work with one column per variable, so
  they always need a mask **per variable**.
- Sampling designs (A7a: random slices for CoLES, forecast windows for STraTS,
  windows around an event for EBCL and case-crossover) sit between the dataset
  and the loss, a place the backbone does not name. They share one operation:
  drawing windows from a sequence, and grouping them by individual.
- Trajectories: strategies T2, T3 and T4 share one entity encoder per sequence,
  an alignment of individuals across sequences, and a mark for absent sequences.
  They differ only in where the fusion takes place. A single sequence is the
  special case of a trajectory with one sequence.
- Interval and state sequences need explicit conventions for gaps and durations;
  with contiguous states the gap is always zero, so a gap-based decay carries no
  information.
- An entity encoder never receives the mask. Any layer that computes statistics
  over the batch (batch normalization in CoLES) would include padded rows.
- `float32` Unix seconds lose precision (known issue, `main.md`); every time
  encoding that uses absolute time inherits it.

Facts learned from cards M-04 to M-57:

- **What blocks most often is Training, not Model.** Training is "extends" for 34
  of the 57 cards. The needs that come back: windows placed relative to a date
  (M-06, M-10, M-13, M-15, M-17, M-29, M-32, M-43), targets taken from the
  entities of the sequence itself (M-04, M-05, M-07, M-11 to M-14, M-20, M-21,
  M-26, M-30, M-34, M-35, M-39 to M-42, M-45, M-49, M-55, M-56), several examples
  or several windows of one individual in one item (M-03, M-08, M-15, M-16, M-37,
  M-38, M-43), labels that are not a single static scalar (M-12, M-14, M-17).
  Among the cards on parts and encoders (M-19 to M-36) the statuses are more
  balanced (8 of 18); all those on learning strategies (M-37 to M-43) extend it.
  The cards on shallow methods, intervals and states (M-44 to M-57) are the other
  way round: eight of the fourteen train nothing by gradient, and what they lack
  is a place for a **fitted** object (see below).
- **Output per entity**: needed by M-04, M-05, M-07, M-12, M-13, M-14, M-26, M-37,
  M-39, M-41, M-42 and M-56 (per token), for the yearly vectors of M-57, for the
  pretraining of M-30, and per segment for that of M-29. M-20, M-21, M-40 and M-55
  can do without it, with one example per prefix, at a higher cost.
- **Absent sequences are nearly never discussed.** Three behaviours observed: in
  the MBD code, a vector of zeros with no indicator; in M-23, one modality hidden
  at random during training, so that the model learns to do without; in M-33, a
  silent sensor that sends no message (as described in the paper). The current
  encoders also return zeros for a sequence of length 0, so absent and empty
  sequences would be confused, unless a mark is added. Attention between one token
  per sequence (M-34, our reading) accepts a masked token.
- **Evidence for fusion is modest.** On MBD, adding sources gains 0.005 with a
  supervised GRU and at most 0.013 with the other encoders (M-08), and one
  modality alone nearly equals the full CAAT-EHR model. A comparison of
  strategies should always include the best single sequence.
- **Additive fusion assumes independence** (M-09, on distances). The same
  caution applies to vectors that are only concatenated (ours).
- **Entities that share a date** (the codes of a visit or of a day) are grouped in
  M-10 to M-13 and M-17. The group can be found from equal timestamps, but no
  element of the backbone names it. Neural CDE (M-25) needs distinct dates, and
  the code of ContiFormer (M-26) overwrites entities that share one: such entities
  have to be merged first. M-42 marks them with a "segment" of three values.
- **One row per observation or one column per variable.** With a pool in long
  format (variable name, value), the token of STraTS and EBCL is an ordinary
  entity, and part of the additions listed for M-02 is not needed. The same
  holds for SeFT (M-31). The layout of the pool therefore changes the status of
  a method.
- **Several places for static features**: in the entity (M-11, as in the
  backbone), as first tokens (M-18, M-42), after the aggregation (M-02, M-04,
  M-17, M-33), as an age given at each entity (M-12, M-13, M-29), as the **initial
  state** of a recurrent model (M-25), or as one more element of a set (code of
  M-31). M-36 adds another way to use them: a **factor** and a shift on the
  features, where the concatenation gives only a shift.
- **Duration of an interval**: embedded next to the start (M-17), written as a
  start and an end token (M-13), cut into classes (M-42, share of a month), used
  as a weight in the loss (M-16), or used to change the event vector (M-21). The
  **idle event** of M-21 gives gaps and durations one treatment, for one sequence
  without overlap. Cards M-44 to M-57 add: a number of steps on a grid (M-44,
  M-52, M-55), a token in months (M-56), a share or a sum of time per label (M-47,
  M-51), an integral against a function of time (M-53, M-54), an edit cost (M-46).
  M-48 keeps only the relation between two intervals.
- **Long sequences**: BEHRT, CAAT-EHR, EBCL (before the event), Hi-BEHRT, Deepr,
  life2vec and M-56 (by whole years) keep the **most recent** entities.
  `SequenceDataset(max_len=...)` keeps the first ones.
- **Separation**: the unit is not stated, or not guaranteed to be the patient, in
  M-01, M-04, M-06, M-11, M-13, M-18, M-19, M-22 to M-24, M-35, M-39 and M-41, for
  the validation part of M-05 and M-38, and for one dataset of M-21, M-33 and
  M-40. In M-33, windows that overlap by half are even split at random. M-12 and
  M-13 do not say whether test patients were left out of pretraining. Four
  practices to note: M-07 pretrains and evaluates on different patients; M-29
  keeps the evaluation patients out of pretraining; M-42 uses one split by person
  for pretraining and for every task; M-14 assigns patients by a hash of their
  identifier, so that the split is stable when data are added. Three cases to
  avoid in batch M-44 to M-57: vectors built on all sequences before the folds
  (M-48), features selected and assessed on the same sample (second reference of
  M-47), test fold used to choose the epoch and the settings (scripts of M-52).
- **Papers and code often differ**: 21 of the 38 cards for which code was compared
  (M-01, M-04, M-06, M-07, M-10, M-12 to M-15, M-18, M-20, M-22, M-24, M-26, M-28,
  M-29, M-33, M-35, M-38, M-41, M-48), sometimes on a central claim (the use of
  exact times in M-04, the attention itself in the event prediction of M-26, the
  messages between sensors in M-33, the likelihood in M-41). For M-13 and M-14 the
  public code is a later version.
- **A shared loss**: with one event per individual, the loss of M-16 and the
  matched task of case-crossover have the same form, a softmax over the windows
  of one individual.
- **Frozen or fine-tuned vectors** are two different products. In M-39 (Table 12)
  the frozen vectors are much worse than the fine-tuned model; in M-42 the vector
  of a person depends on the task. An evaluation should say which one it measures,
  and a library that delivers vectors should measure the frozen ones. M-55 gives
  an example: frozen vectors, learned on other persons, added to a regression on
  wages.
- **What is compared in a contrast decides what is learned.** Slices of one
  individual attract each other in M-03, which favours what is stable; other dates
  of one individual repel each other in M-37, and an earlier window is ranked
  below the case window in M-43, which favours what changes. M-38 treats distant
  windows of one individual as unlabeled, not negative.
- **Published rankings are not stable.** GRU-D is above SeFT on MIMIC-III
  mortality in the SeFT paper (M-31, Table 1) and below it in the mTAN paper
  (M-24, Table 2). Neural CDE leads in its own paper and is last on average in
  that of ContiFormer (M-26, Table 3, 30 and 50% of points dropped). TST (M-39)
  leads in its own paper and is last in that of TS2Vec (M-37, Table 1), where its
  vectors are frozen. The error of paragraph vectors on film reviews could not be
  obtained again with shuffled data, by a team that includes one of the authors
  (M-45). Preparation of the data, tuning and use of the vectors differ. A
  priority should not rest on a rank read in one paper.
- **Time does not always help.** No use of time helps on MIMIC II in M-21, time
  words hardly change M-32, and M-18 sees no clear gain. A raw duration
  concatenated to the features can even hurt (M-21, Table 2). The opposite is also
  reported: the elapsed times are the most useful addition in M-35 (Table 2), and
  the time encoding brings most of the likelihood in M-41 (Table 7). A model
  without time belongs in every comparison. The same holds for a **bag of codes or
  of states**: counts are ahead of a GRU trained end to end on four tasks of five,
  once within the error (M-47), and a bag of jobs with the same loss is slightly
  ahead of the Transformer of M-55 without pretraining on one survey of three.
- **The scale of time is a parameter.** Sines (M-19, M-20, M-31) and rhythmic
  gates (M-23) only work if their periods match the data. M-20 starts from the
  smallest and the largest gaps observed. The datasets give seconds, so a scale
  has to be set somewhere.
- **Seeing the future by accident.** With an output per entity, a causal mask is
  not enough: a spline (M-25), an interpolation or, probably, a normalization
  layer (M-31, Table 2) can carry later values into earlier outputs. In M-31 the
  scores of two baselines collapse once this is prevented. In the code of M-41,
  the event to explain is already in the state that explains it. For one vector
  per window the risk does not exist.
- **Fitted statistics**: means (M-22), scaling (M-24), quantiles and bins (M-27,
  M-28) are computed before training and must come from the **training part
  only**, as M-42 does. Tree bins also use the label. The methods without gradient
  have more to fit: a list of codes, relations or subsequences (M-47, M-48, M-50,
  M-51), a matrix of singular vectors (M-48), classes of gaps (M-49), functions of
  time (M-53, M-54), random kernels to store (M-44), and **sequences of real
  individuals** kept as references (M-46, M-50), which also raises a question of
  confidentiality (ours). M-50 needs the labels to fit. Apart from
  `CategoricalEncoder`, the backbone has no place for them.
- **Parts and whole models.** M-19, M-20, M-21, M-27, M-28 and M-36 are parts that
  fit in one `EntityEncoder` subclass and combine with any sequence encoder. They
  need to know which columns form a feature and which are numeric; `config` can
  carry it.
- **Vectors without `nn.Module`.** M-44, M-47, M-48, M-50, M-51, M-53 and M-54
  turn a sequence into a vector without a gradient. All have the same form: a
  `fit` on a training pool, then a `transform` that gives `(n, D)`, as
  `CategoricalEncoder` does for columns. Part of them exists already by
  composition: counts and shares are `PoolingSequenceEncoder` on one-hot features,
  and distances to references are `compute_cross_matrix` in TanaT.
- **A new individual** costs one pass for encoders and for the fitted transforms
  above; `k` distances for M-46 with references; a gradient descent for M-45; and
  has no vector in a multidimensional scaling without an extension formula (M-46).
- **State or interval in progress.** The papers drop the individual (M-53, M-56)
  or do not speak of it, except M-53 for the shares of states (last state read as
  lasting, or as missing afterwards); the codes prolong the last state (M-53,
  M-54) or shorten the event without a mark (M-56). In TanaT, a state pool built
  without `end_value` leaves the last end **null**. Since 2026-12-25,
  `EntityDataset` and `SequenceDataset` refuse a null end with a `ValueError` at
  construction, whatever `fill_value` (`torch_datasets.md`, "Null ends of states
  and intervals"); before, it became a silent `NaN` in `temporal`. An end given
  through `end_value` is accepted, but nothing marks it as artificial.
- **Three meanings of zero on a grid**: nothing happens, no longer observed,
  padding. M-44, M-52 and M-54 do not separate them. A 0/1 series "observed" next
  to the others would (ours).
- **Common interval or common length**: asked by M-44, M-52, M-53 and M-54.
  Reaching it by dropping short follow-ups keeps 1,317 persons of 2,929 in the
  example of M-53; reaching it by scaling time to `[0, 1]` erases the total
  duration (M-54).
- **Repeated states on a grid**: "no change" is the most frequent next state. M-55
  answers with a loss in two steps, change or not, then which state. With one
  entity per spell, as in a TanaT state pool, the question does not arise, and the
  duration becomes the target (M-40).

## 7. Points to arbitrate

1. **Scope defaults** (section 1): care pathways first, transferable methods
   second, LLM and clinical-text systems excluded. Correct or confirm. The number
   of cards is settled (57: the 49 agreed first, and 8 on intervals and states).
2. **Depth of the cards**: settled (2026-12-25; proposed by the orchestrator,
   accepted by the human's go-ahead). Full read of the method section for every
   card.
3. **Card format**: settled (same date, same way). Two backbone statuses, "Model"
   and "Training", judged against the current code, and a "Trajectories" field.
4. **Is the learning strategy (A7) in scope of the framework**, or does it stay
   with the caller as today (`main.md`, "Heads and decoders")? Decided
   by the human (2026-12-25): the creation of windows (A7a) and the separation
   of training and test data (A7d), with optional stratification, are part of
   it. Still open: objective (A7b) and schedule (A7c), except that both
   case-crossover tasks are to be offered.
   This changes the mapping of CoLES, TS2Vec, STraTS (forecasting windows),
   case-crossover and all point-process models.
5. **Licences**: settled by the human (2026-12-25). Methods are reimplemented from
   the papers; code is never copied without a compatible licence (tanat-embs is
   MIT). Not reusable: T-LSTM (GPL-3.0), CAAT-EHR (non-commercial), CoLES paper
   code, TransEHR, HE-LSTM, MBD and TMAE (no licence). Reusable: RETAIN and
   Med2Vec (BSD-3-Clause), BEHRT, CEHR-BERT, EBCL and STraTS (MIT), MOTOR
   (Apache-2.0). Licences found for M-19 to M-43, same rule. Not reusable: M-20,
   M-29, MIAM (M-35), TNC (M-38) and RMTPP (M-40) (no licence), FiLM (M-36, CC
   BY-NC 4.0, non-commercial). Reusable: SeFT (BSD-3-Clause); GRU-D, mTAN,
   ContiFormer, M-28, Raindrop, iTransformer, TS2Vec, TST (M-39), Transformer
   Hawkes and life2vec (MIT); Phased LSTM, Neural CDE, FT-Transformer and Mamba
   (Apache-2.0). No code by the authors for M-19, M-21 and M-32, and no code at
   all for M-43. Licences found for M-44 to M-57, same rule. Not reusable: ROCKET
   (GPL-3.0), TraMineR (GPL-2 or GPL-3, for M-46), STIFE (GPL-3.0, for M-50), cfda
   (AGPL-3); Z-Embedding, INSTINCT and M-54 (no licence). Reusable: CAREER and
   Life Sequence Transformer (MIT). No code by the authors, or none linked, for
   M-45, M-49, M-50, M-51 and M-57; WeightedCluster (M-47) not checked.
6. **Interval and state**: settled (2026-12-25; proposed by the orchestrator,
   accepted by the human's go-ahead). A card may state "paper silent, adaptation
   is ours".
7. **A8 and distance-based methods**: settled by the human (2026-12-25). Kept as a
   baseline family only, since TanaT has its own metrics.
8. **Paper or code** when they differ (21 of the 38 cards compared, section 6):
   settled by the human (2026-12-25). The paper is the reference; the variant of
   the code is noted as an option.
9. **Case-crossover**: settled by the human (2026-12-25), see section 2. The event
   is absent everywhere before t0 in the span used; both the pooled and the
   matched tasks are offered. **New question** (card M-43): controls placed only
   before the event make any trend look like a signal. Should individuals without
   the event be used, with two windows at matched dates (case-time-control), as a
   check at evaluation only, also in training, or not at all? As a check, it does
   not change the rules above.
10. **Trajectories**: settled by the human (2026-12-25), see section 2, A5b. The
    trajectory is the general input; late fusion (T3) comes first. Still open:
    the order of the other strategies (proposal: T2, then T4).
11. **New candidates on intervals and states**: settled by the human (2026-12-25).
    Eight of the ten are added; the two multi-state survival models are left out
    (section 5).
12. **State or interval in progress at the end** (new, section 6). No paper read
    gives a rule for the vectors. Which one should be the default for tanat-embs:
    refuse, cut at a given end of observation, or cut and add a mark "in
    progress"? As a first step, the datasets now refuse a null end with an error
    (2026-12-25), instead of a silent `NaN` in `temporal`. This does not settle the
    question.
13. **Methods fitted without gradient** (new, section 6). A8 is kept as a baseline
    family. Should the baselines that need a fit (M-47 with subsequences, M-48,
    M-51, M-53, M-54) be offered in the library, or only used in comparisons?
14. **Two cards without the full text** (new): M-50 (Springer) and M-52
    (Elsevier). They can be completed if the human has access to the two papers.
15. **Shortlist** (new, section 9): approve, reorder or remove. TASK-002 will use the
    approved version. The first group contains the two choices already made (late
    fusion, case-crossover).
16. **COSTI** (new, section 5): add a card for this method, which reads intervals
    without a grid, or leave it as a mention?

## 8. Synthesis

Built from the cards only. Every statement points to a card, where the source is.

### 8.1 Methods and axes

**Type**: E events, I intervals, S states, N numeric series (irregular unless
stated), T one row of a table. **Status**: Model / Training, with F fits, X
extends, B breaks, O out, ? not judged. "-" means none, or not described. A
method of axis A8 is marked **A8** in the A3 column. For A5, "row" is one token
per entity row, "obs." one token per observation, and T1 to T6 are the strategies
for trajectories (section 2). For A7b, the pretraining objective is given when there
is one.

| Card | Type | A1 time | A2 features | A3 backbone | A4 aggregation | A5 multidimensional | A6 static | A7b objective | Status |
|---|---|---|---|---|---|---|---|---|---|
| M-01 T-LSTM | E | gap, decay of the memory | given | LSTM | last | row | - | reconstruction | F / F |
| M-02 STraTS | N | date through a network; set | variable + value | Transformer | attention | obs. | after | forecast, then supervised | X / X |
| M-03 CoLES | E | - | embeddings, concatenated | GRU | last | row | - | contrastive, slices | F / X |
| M-04 TransEHR | N, E | date (sines) | projections, summed | 2 Transformers | maximum (code) | row; T3 | after | masked, replaced, next event | X / X |
| M-05 SOHET | E | delays in soft bins | one FT-Transformer per type | Transformer | mean | row; T2 | - | next event | X / X |
| M-06 HE-LSTM | E | date opens a gate | type + value | gated LSTM | last | row; T2 | - | supervised | X / X |
| M-07 CAAT-EHR | N, aligned | rank | projection | Transformer | - | row; T1 then T4 | - | forecast of the last points | X / X |
| M-08 MBD | E | time as a feature | embeddings | GRU, Transformers | last, or pooling | row; T3, T4, T5 | - | supervised; contrastive matching | X / X |
| M-09 multidomain | S | grid position | state | A8, distance | - | T1, T6 | - | - | O / O |
| M-10 RETAIN | E | order | codes, summed | 2 GRU for the weights | weighted sum | row | - | supervised | F / X |
| M-11 Med2Vec | E | order | codes, summed | - | - | row | in the entity | neighbouring visits | F / X |
| M-12 BEHRT | E | age, visit rank | one token per code | Transformer | first token | sum | - | masked | X / X |
| M-13 CEHR-BERT | E | gap as a token, date, age | one token per code | Transformer | LSTM on top | concatenation | - | masked | X / X |
| M-14 MOTOR | E | age, in the attention | one token per code | causal Transformer | vector at a date | one token per code | - | time to event | X / X |
| M-15 EBCL | E | time to the index event | variable + value | Transformer | attention | obs. | - | contrastive, around an event | F / X |
| M-16 NSCCS | I as S | duration, in the loss | 0/1 exposures | MLP | - | row; T1 | cancels out | self-controlled likelihood | F / X |
| M-17 ZiMM | E, I | distance and duration embedded | attention inside a day | LSTM | one vector | T1, by day | after | supervised, counts | X / X |
| M-18 TMAE | E | day of the year | code + category | Transformer | first token | T2 | first token | reconstruction | F / F |
| M-19 Time2Vec | E | linear term and learned sines | - | host | host | concatenation | - | host | F / F |
| M-20 functional time | E | kernel of the difference | type | causal attention | last | concatenation | - | next event | F / X |
| M-21 time-dependent representation | E with duration | duration as mask or soft bins | type | LSTM | last | product or mean | - | next event | F / X |
| M-22 GRU-D | N | decay per variable | value, mask, delay | GRU | last | row | - | supervised | X / F |
| M-23 Phased LSTM | N | date opens a gate | numeric | gated LSTM | last | row; T2 to T3 | - | supervised | F / F |
| M-24 mTAN | N | attention on reference dates | scaled values | GRU | last | per variable | - | supervised, reconstruction | X / F |
| M-25 Neural CDE | N | continuous path | spline per variable | differential equation | final state | row | initial state | supervised | X / F |
| M-26 ContiFormer | N, E | continuous attention | projection or type | Transformer | last (code) | row | - | supervised, next event | X / X |
| M-27 FT-Transformer | T | - | one token per feature | Transformer between features | first token | one token per feature | - | supervised | F / F |
| M-28 numeric embeddings | T | - (a date is a number) | piecewise linear, periodic | host | host | per feature | - | supervised | F / F |
| M-29 Hi-BEHRT | E | age, visit rank | tokens, numbers in bins | Transformer on two levels | first token | sum; T2 | - | self-supervised, no negatives | X / X |
| M-30 Mamba | text | rank | token | state space model | - | - | - | next token | F / X |
| M-31 SeFT | N | date (sines) | variable + value | - | attention | obs. | element of the set (code) | supervised | F / F |
| M-32 Deepr | E | gap as a word | code | convolution | maximum | merged codes | - | supervised | F / X |
| M-33 Raindrop | N | date (sines) | vector per sensor | graph between sensors | attention | one node per variable | after | supervised | X / F |
| M-34 iTransformer | N, regular | - | one token per series | attention between variables | - | one token per variable | - | forecast | X / X |
| M-35 MIAM | N | date, delay per variable | values, mask, delays | attention between views | mean | row | - | supervised, reconstruction | X / X |
| M-36 FiLM | images | - | - | host | - | - | factor and shift | supervised | F / F |
| M-37 TS2Vec | N, regular | - | projection | convolutions | maximum | row | - | contrastive, crops | X / X |
| M-38 TNC | N, regular | host | raw values | free | free | row | - | contrastive, neighbours | F / X |
| M-39 TST | N, regular | position | projection | Transformer | concatenation | row | - | masked | X / X |
| M-40 RMTPP | E | gap | type | RNN | last | - | - | next type and date | F / X |
| M-41 Transformer Hawkes | E | date (sines) | type | causal Transformer | last | T2, with a graph | - | point process | X / X |
| M-42 life2vec | E | age and days; duration in classes | one token per feature | Transformer | first token, or mean | T2 | first tokens | masked, order | X / X |
| M-43 case-crossover | any | relative to the window | free | free | free | free | cancels out (matched) | within an individual | F / X |
| M-44 ROCKET | N, regular | position | raw values | A8, random convolutions | maximum, share above 0 | one variable | - | - | F / O |
| M-45 paragraph vectors | text | order in a window | token | A8 | the vector is a parameter | - | - | predict words | B / X |
| M-46 OMspell | S | duration, in the costs | state | A8, distance | - | - | - | - | O / O |
| M-47 counts, n-grams | E, S | counts per period, time per state | codes | A8 | sum | T3 | as codes | - | F / O |
| M-48 Z-Embedding | I | relations | label | A8 | counts, then singular vectors | - | - | - | X / O |
| M-49 gaps as tokens | E | classes of gaps | token | A8 | - | - | - | neighbouring tokens | X / X |
| M-50 SMILE (abstract only) | I | durations, relations | label | A8 | features and distances | - | - | labels, in the fit | X / O |
| M-51 FIBS | I | share of time, relations | label | A8 | sum | - | - | - | F / O |
| M-52 INSTINCT (abstract and code) | I | grid | label | convolutions | concatenation | - | - | supervised | F / F |
| M-53 cfda | S | exact, integral | function of time per state | A8 | integral, components | - | - | - | X / O |
| M-54 components of state indicators | S, I | exact in theory, grid in practice | 0/1 function per state | A8 | integral, components | several states at once | - | - | X / O |
| M-55 CAREER | S, yearly | year, position | job | causal Transformer | last | sum | added each year | next state, in two steps | F / X |
| M-56 Life Sequence Transformer | I | start and duration as tokens | one token per attribute | Transformer | - | T2 | first tokens | next token | X / X |
| M-57 life-course LSTM (one-page abstract) | S, yearly | position | unknown | LSTM | per sequence and per year | several domains, how is unknown | unknown | unknown | F / ? |

### 8.2 Backbone gaps, ranked

A method is **blocked** by a gap when it cannot be implemented as published
without closing it. One method can be blocked by several. "Alone" counts the
methods for which it is the only obstacle.

| Rank | Gap in the current backbone | Blocks | Alone | Cards |
|---|---|---|---|---|
| 1 | **Targets taken from the sequence itself** (masked, next, later or neighbouring entities) | 22 | 5 | M-02, M-04, M-05, M-07, M-11 to M-14, M-20, M-21, M-26, M-30, M-34, M-35, M-39 to M-42, M-45, M-49, M-55, M-56 |
| 2 | **Output per entity** `(B, T, D)` | 15 | 1 | M-04, M-05, M-07, M-12 to M-14, M-26, M-29 (per segment), M-30, M-37, M-39, M-41, M-42, M-56, M-57 (yearly vectors) |
| 3 | **Windows** cut from a sequence, by a date or at random | 14 | 2 | M-02, M-03, M-06, M-10, M-12, M-13, M-15, M-17, M-29, M-32, M-34, M-37, M-38, M-43 |
| 4 | **Several windows or sequences of one individual in one item**, compared in the loss | 7 | 1 | M-03, M-08, M-15, M-16, M-37, M-38, M-43 |
| 4 | **Mask of missing values**, per variable or per observation | 7 | 3 | M-02, M-04, M-22, M-24, M-25, M-33, M-35 |
| 4 | **Fitted object** without gradient (`fit`, then `transform`) | 7 | 6 | M-47 (n-grams only), M-48 to M-50, M-51 (choice of labels only), M-53, M-54 |
| 7 | **Trajectory input**: one encoder per sequence, aligned individuals, mark for absent sequences | 5 | 0 | M-04 to M-08 |
| 8 | Labels other than one static scalar (several, counts, censored times) | 3 | 0 | M-12, M-14, M-17 |
| 8 | Several tokens per entity | 3 | 0 | M-02, M-42, M-56 |
| 10 | Column groups (`feature_dims`) given to the encoder | 2 | 0 | M-02, M-17 |
| 10 | Fixed length or regular grid | 2 | 0 | M-34, M-39 |
| 10 | Solver for differential equations | 2 | 0 | M-25, M-26 |
| 13 | Vector stored as a parameter of the individual | 1 | 0 | M-45 |

**How to read it.** The count measures how often a need appears in this survey, not
its importance: it depends on the methods that were chosen. Trajectories rank
seventh, yet the human has decided that they are the general input. They come from
the data, whereas most methods of the literature read one sequence.

**What each step opens** (55 methods, without the two distance methods M-09 and
M-46, which have no encoder):

| Support available | Methods with no obstacle left |
|---|---|
| Today | 10: M-01, M-18, M-19, M-23, M-27, M-28, M-31, M-36, M-44, M-52, plus counts and durations (part of M-47 and M-51) |
| + trajectories, windows, several windows per item (**already decided**, or needed by case-crossover) | 19 |
| + targets from the sequence, output per entity | 32 |
| + labels beyond one scalar | 34 |
| + mask of missing values, fitted objects | 46 |

Gaps 1 and 2 go together: 12 of the 15 methods that need an output per entity also
take their targets from the sequence.

**Gaps that block nothing but give wrong or poor results**:

- `max_len` keeps the first entities; M-07, M-12, M-15, M-29, M-32, M-42 and M-56
  keep the most recent ones.
- A state in progress cannot be told from an ended one: a null end is refused, and
  an end given through `end_value` carries no mark (section 6).
- An empty sequence and an absent one give the same zeros (section 6).
- The gap since the previous entity is not available to an entity encoder; M-05,
  M-21, M-40 and M-49 use it as an input, and it can be prepared as a feature.
- Entities that share a date are not grouped (M-10 to M-13, M-17); M-25 and M-26
  need distinct dates.
- Time is in seconds, without a scale (section 6).

### 8.3 Main families

**1. Counts, distances and other shallow methods (M-09, M-44 to M-51).** Little or
nothing is learned. They are the reference that a learned encoder must beat, which
is not a given: in one of the two references of M-47, counts are ahead of a GRU
trained end to end on four tasks of five. Some keep durations (M-46, M-47, M-51),
others lose them (M-48) or never see them (M-45).

**2. Recurrent networks made aware of time (M-01, M-06, M-21 to M-24, M-40).** They
use a gap, a decay or a gate. They are light, and four of the seven fit the
backbone as models. The published gains are often small, and the rankings change
from one paper to the next (section 6).

**3. Networks on codes (M-10 to M-14, M-18, M-29, M-32, M-42, M-55, M-56).** The
main family for care pathways and life courses: first recurrent networks and
convolutions (M-10, M-32), then Transformers. The Transformers owe much of their
result to pretraining on large collections: in M-55, pretraining brings nothing
under 20,000 sequences. Most of them need an output per entity to be trained.

**4. Sets of observations and numeric series (M-02, M-15, M-24 to M-26, M-31, M-33
to M-35, M-37 to M-39).** Mostly made for hospital measurements or sensors. Their
first problem is the missing value. With one row per observation it disappears,
and the models of M-15 and M-31 fit the backbone.

**5. Learning by comparison (M-03, M-08, M-15, M-16, M-37, M-38, M-43).** The method
lies in the choice of what is compared, and the encoder is often free. Some look
for what is stable in an individual, others for what changes (section 6). All of
them need several windows, or several sequences, of one individual in one item.

**6. Fusion of several sequences (M-04 to M-09, M-17, M-18).** Few papers, few
comparisons, modest gains, and nearly nothing on absent sequences. This is where
tanat-embs has the least to take from the literature.

**7. Functional data on states (M-53, M-54).** Exact durations, a few readable
coordinates, no gradient. Made for states in continuous time, with one strong
condition: the same observation interval for all.

**Parts rather than models (M-19, M-20, M-27, M-28, M-36).** Encodings of time, of
numbers, attention between features, conditioning by static features. They
combine with the encoders of the other families.

**Interval and state sequences.** 15 cards treat them as more than points
(section 5), two of them on a yearly grid only (M-55, M-57). Three ways of using a
duration can be reused: an input of the entity encoder (M-17, M-21), a weight in a
sum (M-47, M-51), a target (M-21; M-40 for a spell, ours). **We found no learned
encoder tested on overlapping intervals with their exact start and end**: M-17
works by day and does not discuss overlaps, M-52 works on a grid, and M-56 defines
no vector.

## 9. Shortlist (proposal, the human decides)

**Criteria**: relevance to care pathways, coverage of the axes, cost, maturity
(evidence, simplicity). Cards written without the full text (M-50, M-52, M-57) are
not used. Two choices were already made by the human: late fusion first, and
case-crossover with both tasks.

### 9.1 First group: needs only trajectories and windows

| # | Method | Why | Weak point |
|---|---|---|---|
| 1 | **Two baselines**: counts and time per label (M-47, relative frequency of M-51); today's GRU with the gap as a numeric feature | The reference for every comparison. Counts and times suit events, intervals and states. Both work today by composition. In M-35, elapsed times are the most useful addition. | Counts ignore order; a raw duration can hurt (M-21) |
| 2 | **Late fusion, T3** (M-08) | Decided. Reuses today's encoders, one per sequence. | Modest gains published; must be compared with the best single sequence |
| 3 | **Case-crossover**, pooled and matched (M-43) | Decided. Suits care pathways: the date of an event is enough as supervision. | No published use to learn vectors; sensitive to trends (section 7, point 9) |
| 4 | **CoLES** (M-03) | Same windows as case-crossover, opposite aim: what is stable. Frozen vectors tested on five public datasets. | Assumes that a sequence repeats itself; no time encoding |
| 5 | **Time2Vec** (M-19), with the initialization of M-20 | Gives time to all encoders with one part. | Results given in figures only; the scale of time must be set |
| 6 | **Duration and gap in soft bins** (TimeJoint, M-21; piecewise linear encoding, M-28) | One part for gaps, durations and numeric features: a direct way to use the length of intervals and states. | Small gains in M-21; bins to learn or to fit |
| 7 | **Attention pooling** (M-31) | Generalizes the present mean pooling at low cost; gives a weight per entity. | Below GRU-D in its own paper |

Together they cover A1, A2, A4, A5b, A7 and A8 with **three additions** to the
backbone: trajectory input, windows, several windows per item. The backbone stays a
GRU (A3), and static features stay concatenated as today (A6).

### 9.2 Second group: needs an output per entity and targets from the sequence

| # | Method | Why | Weak point |
|---|---|---|---|
| 8 | **Transformer for care pathways**: BEHRT (M-12) with the time tokens of CEHR-BERT (M-13), masked pretraining | The basic design for care pathways, which M-29 extends. Time tokens add the gaps. Both codes under MIT. | Probably needs many individuals (M-55); unclear separation in both papers |
| 9 | **Time to event with censoring** (MOTOR, M-14) | Better than next-code prediction on 6 tasks of 6, significantly on 4. Handles censoring, so follow-ups of unequal length. | Costly at full scale; also needs labels with censored times |
| 10 | **Merged stream, T2** (SOHET, M-05) | Sees relations between entities of different sequences, which late fusion does not. M-18 shows that T2 already fits with one merged pool. | No ablation in the paper; longer sequences |

### 9.3 Third group: according to the data

| # | Method | When | Weak point |
|---|---|---|---|
| 11 | **GRU-D** (M-22) | Laboratory values with many missing entries. Needs the mask per variable. | Its rank changes between papers |
| 12 | **Functional components of states** (M-54, or M-53) | State sequences followed over the same period. M-54 accepts overlaps. Needs a fitted object (section 7, point 13). | Common interval; no prediction result |

### 9.4 Kept in reserve

- **T-LSTM** (M-01), although it fits today: evidence on one simulated and one real
  dataset. A GRU with the gap as a feature should be tried first.
- **STraTS** (M-02): forecasting as pretraining, after the second group. With one
  row per observation, most of its model is within reach.
- **FiLM** (M-36): cheap, but nothing shows its value on sequences.
- **Cross-attention, T4** (M-07, M-08): after T2, on evidence that it helps.
- **Hi-BEHRT, Mamba** (M-29, M-30): when records exceed a few hundred
  entities (M-29 compares with BEHRT limited to 256).
- **Two-step loss** (M-55): only if states are written on a grid.
- **OMspell** (M-46): needs a metric in TanaT, not in tanat-embs. Distances to
  reference sequences can already be computed with the existing metrics.

### 9.5 Not proposed

- **ContiFormer, Neural CDE** (M-26, M-25): costly, need a solver, made for dense
  measurements.
- **Raindrop, Transformer Hawkes** (M-33, M-41): the public code departs from the
  central claim of the paper, so the evidence is uncertain.
- **iTransformer, TST, TS2Vec, TNC, ROCKET** (M-34, M-39, M-37, M-38, M-44): made
  for regular numeric series.
- **Paragraph vectors** (M-45): a new individual needs an optimization, and a
  published result could not be reproduced.

### 9.6 Rules for any comparison

Drawn from section 6: compare with counts, with a model without time, and with the
best single sequence; separate by individual before cutting windows; fit everything
on the training part; measure frozen vectors apart from fine-tuned models.
