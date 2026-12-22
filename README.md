# TanaT Lab specs

Specifications of the **TanaT Lab** ecosystem ([github.com/TanaT-Lab](https://github.com/TanaT-Lab)).
One specs repo drives all the lab's sub-repos. Structure from
[`specs-template`](https://gitlab.inria.fr/dev-studio/specs-template).

Specs live **outside the code repositories** and hold only the *what* and *why*
(model-agnostic). Agent roles and tooling live in `agents-kit`.

## Layout

| Path | Purpose |
|------|---------|
| `main.md` | **Global** spec: the lab, its goal, and the table of sub-repos. |
| `architecture.md` | How the sub-repos depend on each other + lab-wide decisions (ADR). |
| `conventions.md` | Lab-wide naming, git process, definitions. |
| `subrepos/<name>/main.md` | Spec of one sub-repo. |
| `subrepos/<name>/README.md` | Task board of one sub-repo (`| id | kind | title | state |`). |
| `subrepos/<name>/N-M-<slug>.md` | One task spec (`N` the issue, `M` the task), written by `agents-kit new`. |
| `subrepos/_example_subrepo/` | Template for a new sub-repo. |
| `subrepos/tanat-demo/archive/` | The old `TASK-<NNN>` board and task files of tanat-demo, read-only. |

Sub-repos: `tanat`, `tanat-utils`, `tanat-embs`, `tanat-synthea`, `tanat-demo`,
`tanat-graphs`.

## Expected local layout

```
TanaT-Lab/
├── specs/            # this repo
├── TanaT/            # code of subrepos/tanat
├── tanat-demo/       # code of subrepos/tanat-demo
└── ...               # other sub-repos, cloned as siblings
```

## Workflow

Tasks run with `agents-kit`
(ADR-002).

1. **Code repo setup**: in the code repo, `agents-kit init --specs
   ../tanat-lab-specs/subrepos/<name> --verify "<test command>"`.
2. **New sub-repo**: copy `subrepos/_example_subrepo/` to `subrepos/<name>/`,
   fill in `main.md`, add a row in the global `main.md`.
3. **Request**: every request starts from a forge issue `N` of the code repo.
4. **Task specs**: `agents-kit new task <slug> --issue N` writes
   `subrepos/<name>/N-M-<slug>.md` and its board row; `agents-kit specs ship N`
   opens one specs PR per issue, merged by the human.
5. **Execution**: `agents-kit start N-M`, implement + review, `agents-kit ship
   N-M` (one code PR per concept). Anything a task taught that must outlive it
   goes into the sub-repo's `main.md`.

## Versioning

- **Versioned**: `main.md`, `architecture.md`, `conventions.md`,
  `subrepos/*/main.md`, the boards `subrepos/*/README.md`, the task specs
  `subrepos/*/N-M-*.md`, sub-repo specific rules (e.g.
  `subrepos/tanat/constitution.md`), and `subrepos/tanat-demo/archive/`.
- **Ignored** (`.gitignore`): `.exchange/`, `logs/`, transient agent state.
