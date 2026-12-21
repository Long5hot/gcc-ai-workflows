# Workflow: Fix ICE

Trigger: an internal compiler error. The bug has keyword `ice-on-valid-code`,
`ice-on-invalid-code` or `ice-checking`, the output says `internal compiler error`, or
the user says "fix ICE". This is `fix-bug.md` with ICE-specific steps 2-4; steps 1 and
5-11 are the same as there.

---

## Step 1: Fetch and set up

As `fix-bug.md` Step 1 (Host Gate, `bz.py <N>`, `templates/bug/`). Record the full ICE
text from the report: the `internal compiler error:` line, the `during ... pass:` line,
the options (target options too), the target triplet, and the GCC revision.

## Step 2: Reproduce

Steps 2-4 use the `<build>` compiler and the work directory from `reduce-testcase`
("Where"): `patched-build/testcase/pr<N>/` in the vanila/patched layout,
`.ai/work/pr<N>/` otherwise. `<src>`/`<build>`: `AGENTS.md` "Source and Build Trees".

- Testcase from the report → `.ai/work/pr<N>/pr<N>.c` (`bugzilla` skill for attachments).
- Reproduce with the reported options (Host Gate) and write the reproduce record
  (`reduce-testcase` step 0) in `TASK.md`. Same message, same function, same pass?
  A different ICE is a different bug: record both, work on the reported one.
- Does not reproduce: try the reported revision and `--enable-checking` level (a
  `checking`-only ICE needs a checking build; trunk builds have it by default). Still
  nothing: report that, with what was tried, and stop.
- `NO_BUILD`: work from the backtrace and dumps in the report; list the reproduce commands
  for the user.

## Step 3: Reduce (if larger than a screenful)

Only after Step 2 reproduces. `reduce-testcase` skill: cvise, or creduce when cvise is
missing. The interestingness script is built from the reproduce record and matches the ICE
message and pass. Reproduce the reduced file again with the Step 2 command. Save the
script and the result in the work directory. The reduced file becomes the test in Step 6.

## Step 4: Locate (`gcc-debugging` skill)

1. Classify from the message:
   | Message | Look at |
   |---------|---------|
   | `in <func>, at <file>:<line>` | the assert at that line: which invariant failed, and who broke it |
   | `unrecognizable insn:` | the RTL printed: which pass created it (dumps), and why no pattern matches (`rtl-patterns`, `rtl-canonical-forms`) |
   | `insn does not satisfy its constraints:` | constraints and alternatives of the matched pattern, LRA (`register-allocation`) |
   | `Segmentation fault` | backtrace in gdb (`break internal_error`, `bt`) |
   | `RTL check:` / `tree check:` / `gimple check:` | the accessor at the reported location got the wrong code |
2. Find the first pass whose dump shows the bad state (`-fdump-tree-all`,
   `-fdump-rtl-all`). The pass that asserts is often not the pass that broke the
   invariant.
3. Decide where it belongs:
   (`AGENTS.md`, "Target Routing"; the backtrace names the file, the Bugzilla target is
   only a hint):
   - One target's code (`gcc/config/<cpu>/`, a builtin, an `.md` pattern): fix there, with
     that target's `<cpu>-target` skill (rs6000: `rs6000-target`).
   - Target-independent code: middle-end first, with the Sashiko notes `INDEX.md` maps that
     file to. Check whether other targets ICE the same way (the same construct in another
     backend) before calling it one target's bug. Then list in `TASK.md` the targets the fix
     can reach and check each with its skills.
4. Regression (it worked before): find the change (`regression-analysis` skill, bisect).
5. Write the root cause in one sentence in `TASK.md`: "X produces Y, which violates Z,
   checked at F". No root cause, no patch.

## Step 5: Fix

As `fix-bug.md` Step 5. ICE-specific:
- Fix the cause, not the assert. Removing or weakening a `gcc_assert` is a fix only when
  the invariant itself is wrong, and then it needs proof from the code (`sashiko-review`).
- Bailing out (`return false`, `FAIL` in an expander, a stricter predicate) must remove the
  trigger without disabling the transformation for valid cases. Check that the code the
  bailout skips still compiles to what it did before for other inputs.
- `ice-on-invalid-code`: the fix is a proper diagnostic (`error_at` with the right
  location and format), not silently accepting the code.
- Check the siblings: other modes, each word size and endianness of the target (rs6000:
  `-m32`/`-m64`, BE/LE), the other builtins or patterns that share the code.

## Step 6: Test

`dejagnu` skill; the directory follows `AGENTS.md` "Target Routing" step 4. One target's
bug: `gcc.target/<dir>/pr<N>.c` with the target's test skill. For example rs6000
(`rs6000-dejagnu`), `gcc.target/powerpc/pr<N>.c`:
```c
/* PR target/<N> */
/* { dg-do compile } */
/* { dg-options "-O2 -mdejagnu-cpu=power10" } */
```
Use the options the ICE needs, and the effective-target guards the code needs. For an
ICE, a compile test is enough: it fails as an ICE without the fix. `ice-on-invalid-code`:
`dg-error` on the line of the diagnostic. Target-independent bug: put the test in
`gcc.dg/` (or `g++.dg/`, `c-c++-common/`), not `gcc.target/`.

## Step 7: Verify

As `fix-bug.md` Step 7 (fast checks only; no bootstrap yet). Also compile the test with `-fchecking=2` if the ICE was a checking
failure, and run `-fcompare-debug` on it when the fix touches a pass.

## Steps 8-11: Patch, notes, bootstrap last, report

As `fix-bug.md` Steps 8-11: style, `sashiko-review` final check, commit message ending
`[PR<N>]` and the patch; then the patch notes (`patch-notes`); then, last, the bootstrap and
full regression test; then the report. The notes and the report name the root cause, not
"fixed the ICE".
