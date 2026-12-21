# Workflow: Fix Bug

Trigger: "fix bug <N>", "fix PR <N>", "fix <N>". Work through every step without
asking the user to paste anything. Ask only when the Host Gate requires approval or
the report is truly ambiguous about what is wrong.

---

## Step 1: Fetch and set up

```sh
sh .ai/bin/env-check.sh
python3 .ai/bin/bz.py <N>
mkdir -p .ai/work/pr<N> && cp .ai/templates/bug/TEMPLATE.md .ai/work/pr<N>/TASK.md
```
Use `templates/regression/` instead when the summary says `Regression` or names a first bad revision.
Record in `TASK.md`: summary, keywords, target, component, policy line.
Already `RESOLVED FIXED`: say so, show the fixing commit, stop.

## Step 2: Extract the reproducer

- Testcase in a comment → write `.ai/work/pr<N>/pr<N>.c` (use `-c <n> --full` if cut). Attachment → `bz.py <N> -a <id>`.
- From the comments take: options (target options too), target triplet, expected vs actual output, first bad revision, any analysis or proposed fix by maintainers.
- Read `see_also` bugs as context only.

## Step 3: Classify and load skills

Skills below are target-independent. Route the bug as well (`AGENTS.md`, "Target Routing"):
the Bugzilla target is a hint, the root cause decides (Step 4). A root cause in one
target's code: load that target's `<cpu>-target` skill (rs6000: `rs6000-target`) and its
topic skills. A root cause in target-independent code: middle-end skills first, then list
in `TASK.md` the targets the fix can reach and load each one's `<cpu>-target` skill.

| Keyword / symptom | Start with |
|-------------------|------------|
| `ice-on-valid-code`, `ice-on-invalid-code`, `ice-checking` | follow `workflows/fix-ice.md` instead (reduce, locate the pass, fix the cause) |
| `wrong-code` | `rtl-patterns`, `rtl-canonical-forms`; check BE/LE and modes |
| `missed-optimization` | `rtl-pass-order`, `rtl-canonical-forms`, `optimization`; `match-pd` if GIMPLE; the target's cost skill if a cost decides it (rs6000: `rs6000-cost-tuning`) |
| `testsuite-fail` | `dejagnu`, `regression-analysis`; decide: compiler bug or test needs updating |
| LRA / constraint error | `register-allocation` |
| first bad revision given | `git show <rev>` first; the bug is usually in or exposed by that change |

## Step 4: Locate and find the root cause

Large testcase: reduce it first (`reduce-testcase`). Finding the pass: `gcc-debugging`.

1. `repo-map.md` (and the `<cpu>-target` file map) → candidate files. `git grep` for the pattern, builtin, function or error text from the report.
2. Read only the functions involved.
3. Write the root cause in one sentence in `TASK.md` before editing anything. No root cause, no patch.
   Record where it is (one target, or target-independent) and re-route if Step 3 guessed wrong.
4. Evidence needs compiler output (assembly, RTL dumps): Host Gate. Not allowed here → use the dumps quoted in the bug, or ask the user for the specific dump (`rtl-pass-order` skill names the flag).

## Step 5: Fix

- Load `sashiko-review` before the first edit and read the Sashiko notes `.ai/reference/sashiko-gcc/INDEX.md` maps the files to change to. List the siblings in `TASK.md` "Implementation Plan", then write to the "While writing" rules.
- Minimal change at the root cause; follow the nearest similar code.
- Fix the class, not the instance: check the same bug in sibling patterns, modes, comparison directions, each endianness and word size of the target (rs6000: BE/LE, `-m32`/`-m64`). A missed sibling is a review finding.
- A new guard or bailout must remove the trigger, not narrow it; it must not also skip the cases the patch should handle.
- Target-independent file (`combine.cc`, `simplify-rtx.cc`, `match.pd`): the change must be right for every target; check each target listed in Step 3 with its skills.
- GNU style: tabs for each 8 columns, 80 columns.

## Step 6: Test

- Add `pr<N>.c` where `AGENTS.md` "Target Routing" step 4 puts it: `gcc.target/<dir>/` for one target's code (rs6000: `gcc.target/powerpc/`, `rs6000-dejagnu`), `gcc.dg/` for target-independent code (`dejagnu` skill) from the reproducer: fails before the fix, passes after.
- Existing test with a wrong expectation: fix that test instead of adding one.

## Step 7: Verify (Host Gate; fast checks only)

Repeat Steps 5-7 until the change is right. No bootstrap here: it is the last step
(`AGENTS.md`, "Finishing Order").

| Policy | Do |
|--------|----|
| `NO_BUILD` | run nothing; write the commands under "Run on a <target> host:" |
| `COMPILE_ONLY` | compile `pr<N>.c` with `-S` and check the output; list the rest for the user |
| `ASK_FIRST` | ask, then incremental build → new test → `make check-gcc RUNTESTFLAGS="<exp>"` for the test's `.exp` |

Commands:
```sh
cd <build>          # AGENTS.md "Source and Build Trees"
make -C gcc -j$(nproc)
make check-gcc RUNTESTFLAGS="<exp>=pr<N>.c"     # dejagnu: which .exp
make check-gcc RUNTESTFLAGS="<exp>"
```

## Step 8: Confirm and create the patch

1. Style: `git diff | contrib/check_GNU_style.py -` (`contrib-git-tools` skill; skip if modules are missing and say so).
2. `sashiko-review` "Final check" on the diff (siblings, invariant proofs, guards, test, message); fix Critical/High/Medium, then re-run Step 7.
3. Commit message (`commit-message` skill): subject ends `[PR<N>]`, ChangeLog has `PR <component>/<N>`. Put it in `TASK.md`; leave the testing paragraph for Step 10.
4. The patch: `git -C <src> diff > .ai/work/pr<N>/pr<N>.patch` (or a commit, only if the user asks). Do not commit, push or send mail unless asked.

## Step 9: Write the patch notes

`patch-notes` skill: `.ai/work/pr<N>/notes/v1.md` from `templates/notes/TEMPLATE.md`, with
each change and why it was needed, the tests, and what was validated or NOT RUN.

## Step 10: Bootstrap last (Host Gate; once, on the final patch)

`workflows/bootstrap.md` Steps 4-6. `ASK_FIRST`: ask for the bootstrap and the full
regression test separately. Otherwise hand over:
```sh
make bootstrap -j$(nproc) && make -k check -j$(nproc)    # in <bootstrap-build>: bootstrap.md
<src>/contrib/compare_tests <baseline-bootstrap-build> <bootstrap-build>
```
Record the result (or `NOT RUN (host)`) in the notes, `TASK.md` and the commit message's
testing paragraph. A code change after this: back to Step 5, bootstrap again at the end.

## Step 11: Report

Root cause, what changed (files), new test, the notes file, what was validated and what was
NOT RUN, final-check concerns left open, commands for the user.

## Stop and report instead of patching when

- The root cause cannot be established from the report and the source.
- The fix needs a design decision (ABI, new option, behaviour change for other targets).
- A maintainer in the bug rejected the approach you would take.
