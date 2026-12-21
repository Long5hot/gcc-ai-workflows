# Workflow: Implement Feature

Use this workflow when implementing a new GCC feature: in one backend, or in the
middle-end. Load the `implement-feature` skill before starting, and route the task
(`AGENTS.md`, "Target Routing"):
- One target: load its `<cpu>-target` skill and its feature skill (rs6000:
  `rs6000-target`, `rs6000-implement-feature`, `rs6000-builtins`).
- Middle-end: design and write the middle-end part first; then list in `TASK.md` the
  targets it reaches and check each with its `<cpu>-target` skill (or its code and Sashiko
  note when it has no skills).

---

## Step 1: Read the specification

- Identify the ISA spec section or user request.
- Note the instruction mnemonic(s), operand types, and conditions.
- Record in the task workspace.

## Step 2: Search for existing similar implementation

```sh
# Example: find similar instruction patterns in the target
grep -rn 'define_insn.*<similar-insn>' gcc/config/<cpu>/
# Example: find a similar middle-end transformation
git grep -n '<similar-construct>' gcc/*.cc gcc/match.pd
```
Target-specific searches (rs6000 builtin stanzas and so on): the target's skill.

- Read the similar implementation completely.
- Note which files it touches — your implementation will touch the same files.

## Step 3: Identify the minimal change set

Using the similar implementation as a guide, list every file to be changed.
Record this list in `TASK.md` under "Affected Files".

## Step 4: Implement in order

Load `sashiko-review` first and read the Sashiko notes `.ai/reference/sashiko-gcc/INDEX.md` maps the files to change to. Add the siblings to the list in `TASK.md` (every mode, each endianness and word size,
every overload variant), and write each file to its "While writing" rules.
Follow this order to avoid forward references:

1. Middle-end part first, if any (optab, internal function, `match.pd`, pass), with the
   target-independent skills.
2. Then each target, in the order its skill gives. For a backend: option and CPU
   tables, header, `.md` pattern, predicates, builtin tables and expansion, hooks.
   rs6000's order and files: `rs6000-implement-feature`.
3. Documentation.
4. Test.

## Step 5: Incremental build check

Host Gate (`AGENTS.md`) applies to Steps 5, 6 and 8: where it does not allow them, skip the
commands and list them for the user.

After each major change:
```sh
make -C <build>/gcc -j$(nproc) 2>&1 | head -50
```

Catch errors early; do not accumulate build errors.

## Step 6: Write the test

Follow the `dejagnu` skill (and the target's, e.g. `rs6000-dejagnu`); the directory follows
"Target Routing" step 4.
Verify the test actually triggers the new code path by examining the assembly.

```sh
<build>/gcc/xgcc -B<build>/gcc/ <the test's dg-options> test.c -S -o test.s
grep "<expected-instruction>" test.s
```

## Step 7: Write documentation

Follow the `documentation` skill (and the target's, e.g. `rs6000-documentation`).
Update `extend.texi` and/or `invoke.texi` as needed.

## Step 8: Verify (fast checks only)

```sh
cd <build>          # AGENTS.md "Source and Build Trees"
# Run the new test (dejagnu: which .exp)
make check-gcc RUNTESTFLAGS="<exp>=<test>.c"

# Run that whole .exp (e.g. the target's suite)
make check-gcc RUNTESTFLAGS="<exp>"
```
No bootstrap yet: it is the last step (`AGENTS.md`, "Finishing Order").

## Step 8b: Final check

Run the `sashiko-review` "Final check" on the full diff. Fix every Critical, High and
Medium issue, and re-run Step 8, before Step 9.

## Step 9: Write the commit message and create the patch

Follow the `commit-message` skill; leave the testing paragraph until Step 9c.
Record the final commit message in `TASK.md`. Save the patch in the task workspace
(`git -C <src> diff > .ai/work/<task-name>/<task-name>.patch`, or a commit if the user asks).

## Step 9b: Write the patch notes

`patch-notes` skill: `.ai/work/<task-name>/notes/v1.md` — each change, why it was needed,
tests, what was validated and what was NOT RUN.

## Step 9c: Bootstrap last

Once, on the final patch: `workflows/bootstrap.md` Steps 4-6 (Host Gate). Record the result
in the notes, `TASK.md` and the commit message's testing paragraph. A code change after
this: back to Step 4, and bootstrap again at the end.

## Step 10: Submit

Post to `gcc-patches@gcc.gnu.org`.
CC the maintainers of each area changed (`grep -n '<area>' MAINTAINERS`; the target's
skill names its port line). Follow the `patch-submission` skill.
Record the mailing list URL in `TASK.md`.
