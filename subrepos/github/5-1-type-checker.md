---
id: 5-1
kind: spike
title: type checker
repo: tanat-lab-github             # the code repo the spike is about
issue: 5           # the forge issue N this spike is numbered under (N-1, N-2…)
status: done             # open | running | done | abandoned
feeds: [TBD]             # tanat-utils typing fix, TanaT fixes, lint.yml type-check input (to be filed)
created: 2026-12-29
updated: 2026-12-29
---

# 5-1: type checker

> A spike answers questions by trying things; it ships no code. Its verdict
> feeds an ADR or tasks (Follow-up). Spikes are not started or shipped: only
> tasks are.

## Why

Pylint is gone (TanaT#75) and ruff checks one file at a time without type
inference. Should the shared CI add a type checker, and which one: pyright or
ty? Issue TanaT-Lab/.github#5.

## Context

- About 545 of 1033 functions in TanaT `src/` have a return annotation; no
  `py.typed` in TanaT.
- Both tools have a lenient default (pyright "basic", ty default rules): no
  error for missing annotations, so adoption can be gradual.
- pyright on PyPI is a wrapper around the npm package: it needs Node (present
  on `ubuntu-latest` runners and on the dev VM). ty is a Rust binary from
  Astral, installed like ruff (`uvx ty`).
- Settings classes in TanaT use `tanat_utils.settings_dataclass`, a wrapper
  around pydantic's dataclass (`tanat_utils/caching/settings.py:26`), typed
  `-> type | Callable[[type], type]` and without `@dataclass_transform`.

## Questions

1. **How many errors does each tool report on TanaT and tanat-utils `src/`,
   in default mode, with no code change?** — answered when: both tools ran on
   both repos, counts by rule.
2. **How many are real bugs, how many false positives?** — answered when: the
   main rules are traced to their cause and a random sample is classified.
3. **Runtime and install cost?** — answered when: wall time of one run and the
   install path in CI are known.
4. **Go / no-go, and which tool?** — answered when: 1–3 give a clear winner or
   a clear "not worth it".

## Setup

- Revisions read: TanaT-Lab/TanaT@1f9018f, TanaT-Lab/tanat-utils@097c674
  (`origin/main`, exported with `git archive`, no checkout touched).
- Environment: dev VM, Python 3.13 venv with both packages installed
  (non-editable, `SETUPTOOLS_SCM_PRETEND_VERSION=0.1.2`); ty 1.5.0 and pyright
  1.1.414 through `uvx`, Node from the VM.
- Commands, in each repo root:
  `uvx ty check src --python <venv> --output-format concise` and
  `uvx pyright --pythonpath <venv>/bin/python --outputjson src`.
- Operator, by hand: none.
- Prototypes: one throwaway patch of the installed `tanat_utils` in the venv
  (see Result 2), outside any repo.

## Results

1. **Counts, default mode.** TanaT (201 files, about 30k lines): ty 579
   diagnostics, pyright 408 errors. tanat-utils (12 files): ty 5, pyright 4
   errors + 1 warning, the same findings.
   — *Evidence:* ty by rule on TanaT: invalid-type-form 130,
   unknown-argument 116, invalid-argument-type 85, missing-attribute 66,
   missing-argument 39, invalid-explicit-return 33, invalid-assignment 32,
   missing-union-attribute 23, no-matching-overload 20, import-not-found 11,
   invalid-base 10, others 15. pyright: reportArgumentType 90,
   reportAttributeAccessIssue 83, reportGeneralTypeIssues 74,
   reportCallIssue 60, reportReturnType 35, reportAssignmentType 32,
   reportOptionalMemberAccess 18, reportMissingImports 11, others 5.
2. **Real bugs vs false positives.**
   - F1, one root cause for about half: `settings_dataclass` is not typed as
     a dataclass transform, so every settings class loses its fields
     (unknown-argument, missing-argument, invalid-type-form, invalid-base).
     With a throwaway `@dataclass_transform(kw_only_default=True,
     frozen_default=True)` and `-> Any` on it, TanaT drops to **ty 281,
     pyright 274**. A real typing defect in tanat-utils, one small fix.
   - F2, real: 11 imports under `if TYPE_CHECKING:` point to modules that do
     not exist (`...base.cast` in `sequence/type/{event,interval,state}/pool.py`;
     a wrong `....sequence.base.*` depth in the 4
     `visualization/sequence/type/*/builder.py`). No runtime effect, but the
     annotations that use them are unchecked.
   - F3, real: wrong annotations, e.g. `_check_categorical(...) -> None`
     returning a bool (4, hamming and l2 metrics), `cast/sequence.py:104`
     returning `list[CastStep]` as `list[pl.DataType]`. No runtime effect.
   - F4, false positives / noise, most of the 281: mixins that use attributes
     of their host class (about 60 `Self@...`), values pydantic coerces
     (`entity_metric: EntityMetric = "hamming"`), `**{...}` dict unpacking,
     narrowing the checker cannot see (runtime level guards, `if storage is
     not None`), `resolve_fmt` returning `str` for a `Literal`.
   - Sample: 12 of the 281 ty diagnostics drawn at random: 1 real (F3), 11
     false positives or style. No runtime bug found.
   — *Evidence:* `tanat_utils/caching/settings.py:26`;
     `metric/entity/type/hamming/metric.py:134-138`;
     `criterion/base.py:105-120`, the level guard behind the
     `criterion/type/entity.py:77` false positive; sample drawn with
     `shuf -n 12 --random-source=<(yes)` on the ty output.
3. **Runtime and install.** TanaT: ty **0.6 s**, pyright **22.8 s** (21.2 s
   analysis). tanat-utils: ty 0.2 s, pyright 5.3 s. Install: ty is one wheel
   with a static binary (`uvx ty`); pyright needs Node plus the npm package
   downloaded by the wrapper on first run (Node is on `ubuntu-latest`).
   — *Evidence:* `/usr/bin/time` around each command; pyright's
   `summary.timeInSec`.
4. **Same signal from both.** After F1, the two tools agree on the same
   findings in roughly the same number (281 vs 274); neither finds a class of
   bug the other misses in this code base.

## Verdict

**Go, with ty**, gradually. Both tools give the same signal; ty is about 35×
faster, installs like ruff, and needs no Node. Today the raw count (≈580) is
mostly one typing defect in tanat-utils (F1) and false positives from mixins
and pydantic coercion (F4); the real findings (F2, F3) are stale or wrong
annotations, not runtime bugs. So: fix F1 first, then add ty to the shared CI
as an opt-in, non-blocking step, and make it blocking per repo once its count
is small (rules that are mostly noise, like `missing-attribute` on mixins,
can be set to warn in the repo's `[tool.ty.rules]`).

## Follow-up

| Result | Destination |
|--------|-------------|
| F1 | tanat-utils issue: `@dataclass_transform` on `settings_dataclass` (patch release) |
| F2, F3 | TanaT issue: fix stale `TYPE_CHECKING` imports and wrong annotations |
| Verdict | .github issue: optional `type-check` input in `lint.yml` (ty, non-blocking at first), v1.1.0 |
| F4 | per repo, when it turns ty on: rules to set to warn, or Protocols for mixins |
