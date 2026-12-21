---
name: patch-notes
description: After the patch is created, write the task's patch notes in .ai/work/<task-name>/notes/ - what changed, why each change was needed, tests, what was validated and what was NOT RUN. Any target or the middle-end.
---
# Skill: patch-notes

## When
After the patch exists: the change is verified, the `sashiko-review` "Final check" is done,
and the commit message and patch are written (`AGENTS.md`, "Finishing Order" steps 1-3).
Not before: notes written while the code is still moving describe a patch that no longer
exists. The bootstrap comes after the notes; add its result to them when it has run.

## Where
`.ai/work/<task-name>/notes/`, one file per patch version, from
`.ai/templates/notes/TEMPLATE.md`:
```sh
mkdir -p .ai/work/<task-name>/notes
cp .ai/templates/notes/TEMPLATE.md .ai/work/<task-name>/notes/v1.md   # v2.md for [PATCH v2], ...
```
A later version gets a new file that starts with what changed since the previous one; never
rewrite the notes of a version that was sent.

## What goes in
1. **Patch:** subject line, the patch file or commit, base revision (`git -C <src> rev-parse HEAD~1` or the base the user names).
2. **Problem:** the bug or feature, with the PR number; the root cause in one sentence (from `TASK.md`).
3. **Changes:** one entry per changed file and function, pattern or test: what changed and
   **why it was needed**: the case that failed or was missing without it. Name siblings
   covered (modes, endianness, word sizes, targets reached) and why others need no change.
4. **Alternatives rejected** and why (one line each), if any were considered.
5. **Tests:** each new or changed test, what it checks, and that it fails without the patch.
6. **Validation:** every command that ran in this session and its result (incremental
   build, tests, assembly comparisons, then the bootstrap and regression run); everything
   else as `NOT RUN (host)`, with the command for the user. Never write a result that did not run.
7. **Open points:** final-check concerns left open, questions for reviewers.

## Rules
- Facts only, from the diff, `TASK.md` and the command output; cite files and functions.
- Explain "why" from the code (the failing input, the invariant), not "to fix the bug".
- Notes are task files: never copy them into the framework, the GCC tree or the commit.
- Keep them consistent with the commit message; the commit message stays the authority for
  what is submitted.
