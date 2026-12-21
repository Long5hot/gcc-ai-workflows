# How to Use This Framework with IBM Bob

This document explains how to set up and use the `.ai/` framework
in any GCC worktree (middle-end or any backend; target skills exist for PowerPC) so that IBM Bob is immediately productive
and consumes the minimum number of tokens.

---

## Prerequisites

- IBM Bob is available in your editor or IDE.
- This framework directory exists at the root of your GCC checkout, named `.` + your assistant (`.bob`, `.claude`, `.copilot`, ...). This document writes it as `.ai/`; type the real name in commands and in the custom instructions below.
- To reuse the framework in a new worktree or branch:
  ```sh
  cp -r /path/to/original-gcc/.ai /path/to/new-gcc-worktree/
  ```
  Nothing in `.ai/` is branch-specific. It copies cleanly.

---

## One-Time Setup: Bob Custom Instructions

Add the following to **Bob → Settings → Custom Instructions**.
This makes the framework automatic — you do not need to repeat
these instructions at the start of every conversation.

```
For GCC tasks in this workspace:

- Always read .ai/AGENTS.md at the start of a conversation if not already loaded.
- Run `sh .ai/bin/env-check.sh` first and obey its policy= line. Never configure, build or test GCC unless it says ASK_FIRST and I approve.
- Always consult .ai/repo-map.md before searching the repository.
- When I name a PR or bug number, run `python3 .ai/bin/bz.py <N>` first and work from its output.
- Load skills from .ai/skills/ on demand only. Never pre-load all skills.
- Route every task as AGENTS.md "Target Routing" says: skills without a prefix are target-independent, <cpu>- skills are for that target only. For a middle-end change, check the middle-end first, then the skills of every target the change can reach.
- Store all task-specific notes in .ai/work/<task-name>/TASK.md. After the patch is created, write the patch notes (what changed and why) in .ai/work/<task-name>/notes/.
- Bootstrap only as the last check, once, on the final patch; use incremental builds and targeted tests while developing.
- Never modify .ai/AGENTS.md, skills/, templates/, or workflows/.
- Read only the functions needed — never entire source files.
- Use FindSymbol and grep rather than reading whole files.
- Search the repository before asking questions.
- Before the first edit of any code change, load the sashiko-review skill and write to its rules; run its final check before handing over.
```

---

## Automatic Host Detection

`bin/env-check.sh` prints the host, any build directory or PowerPC cross compiler it
finds, which `contrib/` scripts can run, and one `policy=` line. `AGENTS.md` tells the
assistant to run it first. To name a build directory explicitly:
`export GCC_BUILD_DIR=/path/to/build`.

To make it automatic in Claude Code (no reliance on the model remembering), add a
session-start hook to `.claude/settings.json` in the GCC checkout; its output is put
into the model's context at the start of every session (here the framework is named `.claude`):

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "sh .claude/bin/env-check.sh" } ] }
    ]
  }
}
```

---

## Starting a New Task (Step by Step)

### Step 1 — Open a new Bob conversation

Tell Bob:

```
Read .ai/AGENTS.md. I am starting a new task: <one sentence description>.
```

Bob reads ~280 lines and is oriented on the project, coding style,
and workflow. This is the full standing context cost.

---

### Step 2 — Identify the task type

Choose the type that fits your work:

| Type | Use when |
|------|----------|
| **Bug** | Fixing a correctness, crash, or code quality defect |
| **Feature** | New ISA support, builtin, or option |
| **Optimization** | Improving generated code quality |
| **Regression** | A test that was passing now fails |
| **Backport** | Bringing a trunk fix to a release branch |
| **Investigation** | Understanding behavior without a fixed deliverable |

---

### Step 3 — Create the task workspace

Tell Bob:

```
Create a workspace for this task using the <type> template.
Task name: <short-hyphenated-name>
```

Bob will copy `.ai/templates/<type>/TEMPLATE.md` to
`.ai/work/<task-name>/TASK.md` and fill in the summary.

You can also do it manually:

```sh
cp .ai/templates/bug/TEMPLATE.md .ai/work/pr120384/TASK.md
```

---

### Step 4 — Load the relevant skills

Bob routes the task first (`AGENTS.md`, "Target Routing"):
- A change inside one target: the target-independent skills plus that target's
  `<cpu>-target` skill (rs6000: `rs6000-target`), which lists its topic skills.
- A middle-end change: the middle-end skills first; then Bob lists the targets the change
  can reach and checks each with its `<cpu>-target` skill.
- A target without skills: the target-independent skills, its code and its Sashiko note;
  Bob says that no target skills exist for it.

Then the skills for the task type (full table in `README.md`). Use only what the current
task needs:

| Task | Target-independent | rs6000 adds |
|------|--------------------|-------------|
| Implement builtin/feature | `implement-feature`, `rtl-patterns`, `dejagnu` | `rs6000-implement-feature`, `rs6000-builtins`, `rs6000-dejagnu` |
| Review a patch | `review-patch`, `sashiko-review`, `rtl-patterns` | `rs6000-review-patch` |
| Any code change (load before editing) | `sashiko-review` | |
| Fix register bug | `register-allocation`, `rtl-patterns` | `rs6000-register-allocation` |
| Write optimization | `optimization`, `rtl-patterns` | `rs6000-optimization` |
| Fix regression | `regression-analysis` | |
| Write tests only | `dejagnu` | `rs6000-dejagnu` |
| Write/update docs | `documentation` | `rs6000-documentation` |
| Write commit message | `commit-message` | |
| After the patch is created | `patch-notes` (notes in `.ai/work/<task>/notes/`), then bootstrap last | |
| vanila/patched workspace | `parallel-workflow` | |
| Fix an ICE | `gcc-debugging`, `reduce-testcase` (workflow `fix-ice.md`) | |
| Reduce a testcase | `reduce-testcase` | |
| Change costs | `rtl-canonical-forms`, `target-hooks` | `rs6000-cost-tuning` |

Example prompt:

```
Load the rs6000-target, rs6000-builtins and rs6000-dejagnu skills. Then implement the builtin.
```

Bob reads those skill files and proceeds.

---

### Step 5 — Work the task

Bob will:
1. Consult `repo-map.md` to find relevant files without a repository-wide search.
2. Use `FindSymbol` and `grep` to read only the functions needed.
3. Write all findings and decisions into `.ai/work/<task-name>/TASK.md`.
4. Never read unrelated files or frontends.

You can guide Bob by being specific (rs6000 examples):

```
Search rs6000-builtins.def for an existing Power10 vector builtin to model after.
```

```
Read only the rs6000_expand_builtin function in rs6000-builtin.cc.
```

```
Write the scan-assembler test following the dejagnu skill.
```

---

### Step 6 — Resume a task in a new conversation

At the start of the next session, tell Bob:

```
Read .ai/AGENTS.md and .ai/work/<task-name>/TASK.md. Continue from where we left off.
```

Bob reads ~330–360 lines total and is fully oriented.
No re-explaining. No re-investigating already-resolved questions.

At the end of a task Bob follows `AGENTS.md` "Finishing Order": verify with incremental
builds and tests, final check, patch, then the patch notes in `.ai/work/<task-name>/notes/`,
and the bootstrap last, once, on the final code.

Before ending a session, ask Bob to update `TASK.md`:

```
Update TASK.md with the current status, root cause, and next step.
```

---

## Framework File Reference

| File | When to reference it |
|------|---------------------|
| `.ai/AGENTS.md` | Start of every conversation |
| `.ai/repo-map.md` | Before any file search |
| `.ai/reference/sashiko-gcc/INDEX.md` | Before editing a file: which Sashiko notes apply to it |
| `.ai/skills/<name>/SKILL.md` | When the task requires that topic |
| `.ai/work/<task>/TASK.md` | At start of follow-up conversations |
| `.ai/workflows/<name>.md` | For structured multi-step tasks (`fix-bug.md`: "fix bug <N>") |
| `.ai/templates/<type>/TEMPLATE.md` | When creating a new task workspace |

---

## Token Budget in Practice

| What Bob reads | Approximate lines |
|----------------|------------------|
| `AGENTS.md` (always) | ~280 |
| `repo-map.md` (always) | ~95 |
| `<cpu>-target` (tasks in a target with skills) | ~190 (`rs6000-target`) |
| One skill file | ~30–215 (`implement-feature`: ~405) |
| Task workspace (`TASK.md`) | ~50–80 |
| A single function via `FindSymbol` | ~30–100 |
| **Total per session** | **~490–960** |

Compare this to loading `rs6000.cc` in full: about **29,600 lines**.

The framework keeps Bob productive at roughly **1–2% of the token cost**
of an unstructured session on the same codebase.

---

## Rules That Must Always Be Followed

- **Never modify** `.ai/AGENTS.md`, `skills/`, `templates/`, or `workflows/`
  for a specific task. These are permanent framework files.
- **All task-specific content** belongs in `.ai/work/<task-name>/`.
- **One workspace per task.** Never reuse a workspace for a different task.
- **Copy the framework** to a new worktree at the start of new branches.
  Do not regenerate it — it is already correct.

---

## Copying to a New Worktree

```sh
# Create a new worktree for a release branch
git worktree add ../gcc-gcc14 releases/gcc-14

# Copy the framework
cp -r .ai ../gcc-gcc14/

# Remove any task workspaces that are not relevant to the new branch
rm -rf ../gcc-gcc14/.ai/work/*

# Start working
cd ../gcc-gcc14
```

The framework requires no modification for the new branch.
Only the task workspaces under `work/` are branch-specific.
