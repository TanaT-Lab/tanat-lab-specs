---
subrepo: tanat-utils
parent: TanaT Lab        # ../../main.md
status: active           # draft | active | completed | archived
version: 0.1.0
owner: TanaT-Lab
created: 2026-10-26
updated: 2026-12-22
tags: [utilities, mixins]
---

# tanat-utils - sub-repo spec

## Purpose / role in the ecosystem

Shared building blocks for the TanaT ecosystem, published on PyPI as
`tanat-utils`. Used by `tanat` (`tanat-utils>=0.1.0`).

## Scope

- **In scope** (`src/tanat_utils/`):
  - `registrable/`: `Registrable`, class registries from a base class.
  - `caching/`: `Cachable`, `settings_dataclass`, `SettingsMixin`,
    `CachableSettings`, `fingerprint`.
  - `display.py`: `DisplayMixin`, box-drawing progress output.
  - `pretty_format.py`: text formatting of TanaT objects (`format_*`).
  - `check_version.py`: `check_latest_version`, PyPI update warning.
- **Out of scope:** anything specific to trajectories (that is `tanat`).

## Interfaces with other sub-repos

- **Consumed by** `tanat`. A breaking change here is a breaking change for
  `tanat`: ship them together.
- `tanat-graphs` should also use `Registrable` (not yet the case).

## Decisions

- 2026-12: the TanaT constitution (`../tanat/constitution.md`) and review
  rules (`../tanat/review.md`) apply here too.
- 2026-12: no backward compatibility: no shims or aliases; a breaking change
  is a minor bump with a migration table in the CHANGELOG.
- 2026-12: a `Component` base class (registry + frozen pydantic dataclass, no
  decorator) replaces the old settings / registrable API (0.2.0) and then
  `Cachable` / `CachableSettings` (0.3.0). Tracked in issues #2-#9.

## Known issues

- #1: `check_latest_version` does not catch `TimeoutError` on a slow PyPI
  read, so `import tanat` can fail.
- #5: `fingerprint` is not stable across processes.

## Code location

- **Remote:** [TanaT-Lab/tanat-utils](https://github.com/TanaT-Lab/tanat-utils)
- **Local path:** `../tanat-utils` (its `.agents-kit.yaml` points here)
- **Default branch:** `main`

## Dev commands

```bash
bash scripts/test.sh    # venv + pytest with coverage (same as CI)
```

## Specs in this folder

- `README.md` - task board (agents-kit specs `N-M-<slug>.md` in this folder)
- `../../main.md` - global spec
