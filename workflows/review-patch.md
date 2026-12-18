# Workflow: Review Patch

Use this workflow when reviewing an rs6000 backend patch, including your own.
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

## Step 3: Load additional skills if needed

| Changed file type | Load skill |
|-------------------|-----------|
| `.md` patterns | `rtl-patterns` |
| `rs6000-builtin.cc` / `.def` | `rs6000-builtins` |
| `ira*.cc` / `lra*.cc` / `rs6000.h` register classes | `register-allocation` |
| `extend.texi` / `invoke.texi` | `documentation` |
| Test files | `dejagnu` |
| `match.pd` | `match-pd` |
| `.md` iterators / splits | `md-iterators-splits` |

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
- Every finding names its trigger: RTL shape, mode, `-mcpu`, flags, endianness, word size.
- Dismiss a concern only with code that makes it impossible. If you cannot find it,
  state the open question ("if X can reach here, Y happens") instead of dropping it.
- Mark a problem in untouched code as pre-existing.
- Credit what is done well, but keep it brief.
