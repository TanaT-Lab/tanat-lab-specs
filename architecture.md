# Architecture

> Ecosystem-level structure: how the TanaT Lab sub-repos depend on each other.
> Sub-repo internals belong in each sub-repo's spec (e.g. the store
> architecture is in `subrepos/tanat/constitution.md`).

## Overview

```
tanat-utils  <--  tanat (TanaT)  <--  tanat-demo
  mixins           core library        consumes the PyPI release
                       ?
              tanat-embs, tanat-synthea   (relations to be documented)

  tanat (PyPI)  <--  tanat-graphs   (pools to graphs, Allen relations)
```

- `tanat` depends on `tanat-utils` (`tanat-utils>=0.1.0` in `pyproject.toml`).
- `tanat-demo` depends on the **published** `tanat` (PyPI, pinned version), not
  on the source tree.
- `tanat-embs` and `tanat-synthea`: dependencies not documented yet.
- `tanat-graphs` depends on the **published** `tanat` (PyPI, `tanat>=0.10.4`)
  through its public API only; it should also depend on `tanat-utils`
  (`Registrable`), not yet the case. Independent repo vs merge into `tanat`:
  to be studied later.

## Decisions

### ADR-001: One specs repo for the whole TanaT Lab

- **Status:** accepted
- **Date:** 2026-10-26
- **Context:** the specs repo was TanaT-specific while the lab now hosts
  several related repos on the TanaT-Lab GitHub organization.
- **Decision:** this repo becomes the lab-wide specs repo, structured from
  `specs-template`; TanaT-specific specs move to `subrepos/tanat/`.
- **Consequences:** each sub-repo gets `subrepos/<name>/main.md` + `tasks/`;
  rules specific to one sub-repo stay in its folder.

### ADR-002: Tasks follow agents-kit

- **Status:** accepted
- **Date:** 2026-12-22
- **Context:** the `TASK-<NNN>` workflow (board in `tasks/README.md`, task
  files not versioned) is replaced by `agents-kit`, which numbers tasks under a
  forge issue and opens one specs PR per issue.
- **Decision:** each code repo's `.agents-kit.yaml` points `specs:` at its
  folder `subrepos/<name>`; task specs are `N-M-<slug>.md` in that folder, the
  board is its `README.md`. The old tanat-demo board and its remaining
  `TASK-*.md` files move to `subrepos/tanat-demo/archive/`, read-only; the
  other old boards were empty and are removed (git history keeps them).
- **Consequences:** ADR-001's `tasks/` folder per sub-repo is gone; task specs
  are versioned (they go through a specs PR).
