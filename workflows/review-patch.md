# Workflow: Review Patch

Use this workflow when reviewing a GCC patch (any backend or the middle-end), including your own.
Load the `review-patch` and `sashiko-review` skills before starting, and read the Sashiko
notes `.ai/reference/sashiko-gcc/INDEX.md` maps the changed files to.

---

## Step 1: Read the patch header

- Read the commit message for intent and scope.
- Note which files are changed.

## Step 2: Identify affected components

Using `repo-map.md`, determine what each changed file does:
- Machine description (patterns, predicates, constraints)?
- Builtin implementation?
- Register allocation / costs?
- Documentation?
- Tests?

## Step 3: Route and load skills

Route the patch (`AGENTS.md`, "Target Routing"):
- Files in one target only: the target-independent skills below plus that target's
  `<cpu>-target` skill and checklist (rs6000: `rs6000-target`, `rs6000-review-patch`).
- Target-independent files: review the middle-end part first with the skills below. Then
  list the targets it can reach and review each with its `<cpu>-target` skill (or its code
  and Sashiko note when it has no skills).

| Changed file type | Load skill | rs6000 adds |
|-------------------|-----------|-------------|
| `.md` patterns | `rtl-patterns` | `rs6000-rtl-patterns` |
| `.md` iterators / splits | `md-iterators-splits` | `rs6000-md-iterators` |
| builtin files | the target's builtin skill | `rs6000-builtins` |
| `ira*.cc` / `lra*.cc` / a target's register classes | `register-allocation` | `rs6000-register-allocation` |
| `.opt` files | `option-files` | `rs6000-option-files` |
| costs | `rtl-canonical-forms`, `target-hooks` | `rs6000-cost-tuning` |
| `extend.texi` / `invoke.texi` | `documentation` | `rs6000-documentation` |
| Test files | `dejagnu` | `rs6000-dejagnu` |
| `match.pd` | `match-pd` | — |

## Step 4: Read the changed functions

Use `FindSymbol` to locate each changed function or pattern.
Read the changed functions, not entire files. Also read sibling patterns, builtins
and overloads (symmetry) and the callers of changed functions (`git grep`) when a
check depends on them.

## Step 5: Apply the checklists

Run the seven lenses of `sashiko-review` over every hunk, then the `review-patch` skill:
- Correctness (predicates, constraints, modes, TARGET guards, clobbers, symmetry)
- Optimization impact
- Register allocation impact
- Bootstrap risk
- Test coverage
- Documentation

## Step 6: Produce the review

Use the section list under "Expected Output" in the `review-patch` skill.
Give every item a severity (`Critical`/`High`/`Medium`/`Low`); Critical, High and
Medium are blocking. For a reply on gcc-patches, use the plain-text inline format in `sashiko-review`.

Record the review in the task workspace (`TASK.md` or `review-notes.md`), including
the concerns you dismissed and the code that rules each out.

## Guidance

- Do not comment on formatting unless the patch introduces formatting errors.
- Every finding names its trigger: RTL shape, mode, target options, flags, endianness, word size.
- Dismiss a concern only with code that makes it impossible. If you cannot find it,
  state the open question ("if X can reach here, Y happens") instead of dropping it.
- Mark a problem in untouched code as pre-existing.
- Credit what is done well, but keep it brief.
