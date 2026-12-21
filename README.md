# GCC — AI Development Framework (target-routed skills)

This framework is a permanent development assistant for GCC work: the middle-end and
any backend. Target-specific skills exist for PowerPC (rs6000); other targets use the
target-independent skills and their Sashiko notes.
It is designed to be reused across branches, worktrees, bug fixes, features, and backports
without regeneration.

---

## Installation and Directory Name

Clone into the root of the GCC checkout, named `.` + the assistant you use:

```sh
git clone <this-repo-url> .bob        # or .claude, .copilot, ...
```

All files write the path as `.ai/`. That is a placeholder for whatever name you chose;
`AGENTS.md` tells the assistant to substitute the real directory, and
`bin/env-check.sh` prints it as `framework=`. Nothing needs editing after a rename.

---

## Design Principles

- **Retrieval over loading.** Read only the files and functions needed for the current task.
- **Minimal tokens.** Avoid loading entire files. Prefer targeted symbol lookups.
- **No duplication.** Repository knowledge lives in the repository. This framework holds only pointers and workflow guidance.
- **Separation of concerns.** Permanent knowledge lives in `skills/`. Task-specific work lives in `work/`.
- **Target-independent core, per-target skills.** Skills without a prefix hold no target's
  rules; `<cpu>-` skills hold one target's (`<cpu>` = `cpu_type` in `gcc/config.gcc`).
  The assistant loads the skills of the targets a task touches ("Target Routing" in
  `AGENTS.md`). Out of scope: the languages and libraries listed in `AGENTS.md`.

---

## Directory Layout

```
.ai/
├── README.md            — This file. Framework overview and usage guide.
├── AGENTS.md            — Concise standing instructions for every task.
├── repo-map.md          — Quick reference map of GCC source files (target maps: <cpu>-target).
├── bin/env-check.sh     — Host detection: prints the build/test policy for this machine.
├── bin/bz.py            — Fetch a Bugzilla PR compactly (curl + jq).
├── bin/sashiko-sync.py  — Refresh reference/sashiko-gcc/ from a Sashiko checkout.
│
├── reference/           — Third-party reference, read on demand.
│   └── sashiko-gcc/     — Sashiko's GCC review procedure, maintainer notes, code notes; INDEX.md.
│
├── skills/              — Reusable skill documents. One per topic.
│   │  Target-independent (no prefix):
│   ├── review-patch/          implement-feature/      rtl-patterns/
│   ├── md-iterators-splits/   optimization/           register-allocation/
│   ├── option-files/          documentation/          dejagnu/
│   ├── regression-analysis/   commit-message/         patch-submission/
│   ├── rtl-canonical-forms/   rtl-pass-order/         match-pd/
│   ├── target-hooks/          contrib-git-tools/      test-results/
│   ├── bugzilla/              sashiko-review/         parallel-workflow/
│   ├── reduce-testcase/       gcc-debugging/          karpathy-guidelines/
│   ├── patch-notes/
│   │  rs6000 only (entry point: rs6000-target):
│   ├── rs6000-target/         rs6000-rtl-patterns/    rs6000-md-iterators/
│   ├── rs6000-register-allocation/  rs6000-optimization/  rs6000-option-files/
│   ├── rs6000-documentation/  rs6000-dejagnu/         rs6000-review-patch/
│   └── rs6000-implement-feature/  rs6000-builtins/    rs6000-cost-tuning/
│
├── templates/           — Empty task templates. Never fill in task-specific data here.
│   ├── bug/
│   ├── feature/
│   ├── optimization/
│   ├── backport/
│   ├── regression/
│   ├── investigation/
│   └── notes/           — patch notes, copied to work/<task>/notes/ after the patch
│
├── workflows/           — Step-by-step workflow guides.
│   ├── new-task.md
│   ├── fix-bug.md
│   ├── fix-ice.md
│   ├── implement-feature.md
│   ├── review-patch.md
│   ├── regression.md
│   ├── bootstrap.md
│   └── release-backport.md
│
└── work/                — Task workspaces. One subdirectory per task.
    └── <task-name>/     — All notes, findings, and drafts for that task only.
```

---

## Review Standard

Sashiko is an open-source LLM patch reviewer (`sashiko review --project gcc`). GCC
maintainers recommend addressing the issues it finds before they comment on a patch.
`reference/sashiko-gcc/` holds its GCC review procedure, maintainer notes and code notes,
copied unmodified; `INDEX.md` maps each GCC source path to the notes to read, for the
whole compiler. `skills/sashiko-review/` adapts the procedure to writing code; target
examples are in each `<cpu>-target` skill. Both are used before the first edit and applied while writing, so the patch needs
only a short final check. Sashiko outranks the other skills when they disagree ("Order of
authority" in `AGENTS.md`).

To update: `python3 bin/sashiko-sync.py <sashiko-checkout>`, review the diff, and carry
changes into the skills.

---

## Host Gate

Most development happens on a machine that is not the target (e.g. macOS arm64), where
GCC for that target cannot be built or tested. `bin/env-check.sh` detects the host and
prints a policy (`NO_BUILD`, `COMPILE_ONLY`, `ASK_FIRST`). It knows Power hosts; for any
other target `AGENTS.md` treats the host as `NO_BUILD` until the user says otherwise.
`AGENTS.md` makes every assistant run it first and obey it: builds only on a host of the
target, and only after asking.

---

## Parallel Development Workflow

Some workspaces keep an unmodified GCC next to the one being changed:
`vanila-gcc/` and `patched-gcc/` (same base commit), `vanila-build/` and `patched-build/`,
and optionally `vanila-bootstrap-build/` and `patched-bootstrap-build/`. `AGENTS.md`
tells the assistant to load the `parallel-workflow` skill when it sees them. The skill
keeps changes in `patched-gcc/`, test runs for the change in `patched-build/`, and the
`vanila-*` trees as an untouched baseline. It checks that both sources share a base and a
configure line, and compares code generation and test results between the two.

---

## How to Start a New Task

1. Read `workflows/new-task.md`.
2. Determine the task type (Bug / Feature / Optimization / Regression / Backport / Investigation).
3. Copy the matching template from `templates/<type>/` into `work/<task-name>/`.
4. Work entirely inside `work/<task-name>/`. Never modify framework files.
5. Finish in this order (`AGENTS.md`, "Finishing Order"): verify with incremental builds and
   tests → `sashiko-review` final check → commit message and patch → patch notes in
   `work/<task-name>/notes/` (what changed and why) → **bootstrap and full regression test
   last**, once, on the final code.

---

## How Skills Are Used

Skills are loaded on demand — only when relevant to the current task.

**Routing first** (`AGENTS.md`, "Target Routing"):
1. Find where the change is (for a bug: where the root cause is).
2. One target's code: target-independent skills + that target's `<cpu>-target` skill,
   which lists its topic skills.
3. Target-independent code: the middle-end skills first; then list the targets the
   change can reach and check each with its `<cpu>-target` skill (or its code and Sashiko
   note when it has none).
4. Never use one target's skill for another target's code.

Target-independent skills by task (add the target's `<cpu>-` skill from its
`<cpu>-target` table; the rs6000 column shows rs6000's):

| Task type              | Target-independent skills                         | rs6000 adds |
|------------------------|---------------------------------------------------|-------------|
| Any rs6000 change      | —                                                 | `rs6000-target` |
| Implement feature/builtin | `implement-feature`, `rtl-patterns`, `dejagnu` | `rs6000-implement-feature`, `rs6000-builtins` |
| Review patch           | `review-patch`, `sashiko-review`, `rtl-patterns`  | `rs6000-review-patch` |
| Any code change        | `sashiko-review` (before the first edit)          | |
| Fix register bug       | `register-allocation`, `rtl-patterns`             | `rs6000-register-allocation` |
| Write optimization     | `optimization`, `rtl-patterns`                    | `rs6000-optimization` |
| Fix regression         | `regression-analysis`                             | |
| Write tests            | `dejagnu`                                         | `rs6000-dejagnu` |
| Write/update docs      | `documentation`                                   | `rs6000-documentation` |
| Write commit message   | `commit-message`                                  | |
| After the patch: notes | `patch-notes` (then bootstrap last)               | |
| Post / ping a patch    | `patch-submission`                                | |
| Pattern never matches  | `rtl-canonical-forms`, `rtl-pass-order`           | `rs6000-rtl-patterns` |
| Multi-mode pattern     | `md-iterators-splits`                             | `rs6000-md-iterators` |
| Edit `match.pd`        | `match-pd` (then every target's expanders)        | |
| Add / read target hook | `target-hooks`                                    | |
| Add `-m` option        | `option-files`, `documentation`                   | `rs6000-option-files` |
| ChangeLog / style check| `contrib-git-tools`                               | |
| Compare test results   | `test-results`                                    | |
| vanila/patched trees   | `parallel-workflow`, `test-results`               | |
| Fix an ICE             | `workflows/fix-ice.md`, `gcc-debugging`           | |
| Reduce a testcase      | `reduce-testcase` (cvise, else creduce)           | |
| Debug cc1, find pass   | `gcc-debugging`                                   | `rs6000-target` (`-mdebug=`) |
| Change costs           | `rtl-canonical-forms`, `target-hooks`             | `rs6000-cost-tuning` |
| Prompt names a PR      | `bugzilla` (runs `bin/bz.py`)                     | |
| Any code change/review | `karpathy-guidelines` (also in `CLAUDE.md`)       | |

Do not pre-load all skills. Load only what the current task requires.


---

## Extending the Framework

- **Add a skill:** Create `skills/<topic>/SKILL.md` following the format of existing skills.
  A skill for one target is named `<cpu>-<topic>` and holds only that target's rules; the
  method stays in the target-independent skill it extends.
- **Add a target:** create `skills/<cpu>-target/SKILL.md` (scope, file map, topic-skill
  table, siblings, tests) on the model of `rs6000-target`, then `<cpu>-<topic>` skills as
  needed, and list the target under "Target Routing" in `AGENTS.md`.
- **Add a template:** Create `templates/<type>/TEMPLATE.md` with empty placeholders only.
- **Add a workflow:** Create `workflows/<name>.md` following the existing format.
- **Never add task-specific content** to `skills/`, `templates/`, or `workflows/`.
- All task-specific information goes in `work/<task-name>/`.

---

## Important Notes

- This framework covers **GCC 17** (trunk as of this writing).
- Targets with skills: rs6000 (`gcc/config/rs6000/`, `gcc/testsuite/gcc.target/powerpc/`).
- For file locations, consult `repo-map.md` before searching the repository.
- When uncertain about an implementation, search the repository — do not assume.
