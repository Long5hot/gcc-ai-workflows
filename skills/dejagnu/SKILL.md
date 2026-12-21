---
name: dejagnu
description: Write, run or debug a GCC DejaGnu test for any target or for target-independent code (where the test goes, dg directives, effective targets, anchored assembler and dump scans). Target keywords and CPU options live in <cpu>-dejagnu.
---
# Skill: dejagnu

Keywords: `gcc/testsuite/lib/target-supports.exp`. Directive reference:
`gcc/doc/sourcebuild.texi` (its keyword lists are incomplete; trust `target-supports.exp`).
Target specifics (test directory, CPU option, effective targets, `.exp` file): the
target's skill (rs6000 → `rs6000-dejagnu`).

## Where the test goes (`AGENTS.md`, "Target Routing" step 4)
| Code changed | Directory | Run with |
|--------------|-----------|----------|
| one target's code generation | `gcc.target/<dir>/` (`g++.target/<dir>/` for C++) | that target's `.exp` |
| target-independent, C | `gcc.dg/` (and its subdirs: `torture/`, `vect/`, `tree-ssa/`) | `dg.exp`, `dg-torture.exp`, `vect.exp`, `tree-ssa.exp` |
| target-independent, C and C++ | `c-c++-common/` | runs as C and C++ |
| C++ | `g++.dg/` | `dg.exp` |

A target-independent test that needs a target feature is guarded by an effective target
(`vect_int`, `int128`, ...) or a `{ target ... }` selector, not moved to `gcc.target/`.

## Compile test (codegen)
```c
/* PR <component>/NNNNNN */
/* { dg-do compile } */
/* { dg-options "-O2" } */
/* { dg-require-effective-target <keyword> } */

/* What this test verifies.  */
...
/* { dg-final { scan-assembler-times {\m<insn>\M} 1 } } */
```

## Run test
```c
/* { dg-do run } */                  /* add { target <hw keyword> } where hardware is needed */
/* { dg-options "-O2" } */
```
Fail with `abort ()`; return 0 on success.

## Rules
- Scans: brace-quoted and word-anchored, `{\mfoo\M}`. An unanchored `"foo"` also matches `foobar`.
- `dg-do compile` + scan for codegen; `dg-do run` only when the result needs executing.
- One feature per test. Name `pr<N>.c` for a PR, otherwise descriptive.
- Do not scan for register numbers unless the test is about them.
- A test for a fix fails without the fix. Check that the scan cannot match the code the unfixed compiler emits.
- A PR test names the PR and component before the code: `/* PR <component>/NNNNNN */` (`target` for backend bugs).
- `dg-error`/`dg-warning`/`dg-bogus` go on the line the compiler reports, which may be the declaration rather than the call; for another line use `{ target *-*-* } .-1`. A `dg-bogus` on the wrong line passes without the fix.
- A count or result that depends on type size, word size or endianness needs a selector: `{ target lp64 }`, `{ target ilp32 }`, `{ target le }`.
- Do not edit any `ChangeLog` file; the commit message lists the test as `New test.` (`commit-message` skill).

These are the testsuite checks Sashiko applies (`sashiko-review` skill). For tests outside
`gcc.target/` (`gcc.dg`, `c-c++-common`, `g++.dg`) also follow
`.ai/reference/sashiko-gcc/maintainers/testsuite.md`: `c-c++-common` tests run as C and C++,
and a C++ test that needs a language level says so in `dg-do`.

## Choosing the test type
| Scenario | `dg-do` |
|----------|---------|
| Verify an instruction is (or is not) emitted | `compile` + scan |
| Verify an instruction count | `compile` + `scan-assembler-times` |
| Verify a transformation in a pass | `compile` + `scan-tree-dump` / `scan-rtl-dump` |
| Verify a run-time result | `run`, guarded by a hardware effective target where needed |

Prefer `compile` tests for code generation: they run on any test machine of the target.
Use `run` tests when correctness, not code generation, is what must be validated.

## Writing robust tests
- `-O2` by default; `-O0` only when testing unoptimized expansion.
- Select the CPU with the target's test option rather than individual feature flags where
  possible (the target's skill).
- One feature per test; do not combine independent features.
- Descriptive file name (`pr<N>.c` for a PR); a comment at the top saying what the test validates.
- Scan for the specific new instruction or dump line, not a generic pattern that would match without the change.
- Do not hard-code register names unless the test is about register assignment.
- Make sure the computation under test cannot be optimized away (function arguments and
  return values; `volatile` or `__attribute__((noipa))` where needed).

## Effective targets
Common target-independent keywords: `lp64` `ilp32` `int128` `be` `le` `vect_int`
(and the other `vect_*`). Target keywords: the target's skill.

Before using a keyword, check it exists in `gcc/testsuite/lib/target-supports.exp`:
`grep -n 'proc check_effective_target_<kw> \|"<kw>" ' gcc/testsuite/lib/target-supports.exp`.
Most keywords are `check_effective_target_<kw>` procedures; some (e.g. hardware `*_hw`
keywords) are cases in the `is-effective-target` switch.

## Scan directives
```c
/* { dg-final { scan-assembler {\mfoo\M} } } */
/* { dg-final { scan-assembler-times {\mfoo\M} 2 } } */
/* { dg-final { scan-assembler-not {\mbar\M} } } */
/* { dg-final { scan-assembler-times {\mfoo\M} 1 { target le } } } */
/* { dg-final { scan-tree-dump "pattern" "optimized" } } */   /* needs -fdump-tree-optimized */
/* { dg-final { scan-rtl-dump "pattern" "combine" } } */      /* needs -fdump-rtl-combine */
```

## Run
Host Gate (`AGENTS.md`): a host of the target only, after the user approves. Otherwise
give the commands to the user. In `<build>` (`AGENTS.md` "Source and Build Trees"):
```sh
make check-gcc RUNTESTFLAGS="dg.exp=my-test.c"
make check-gcc RUNTESTFLAGS="<target>.exp=my-test.c"
make check-gcc RUNTESTFLAGS="--target_board=unix/<options> <exp>=my-test.c"
```
Results: `<build>/gcc/testsuite/gcc/gcc.sum` and `gcc.log` (`test-results`); C++:
`<build>/gcc/testsuite/g++/g++.sum`.

## Debug a failure
1. (Needs a compiler for the target: Host Gate.) Compile by hand with the test's
   `dg-options` and `-S`; read the `.s`.
2. `UNSUPPORTED`: the effective target is false on this machine.
3. Wrong count in `scan-assembler-times`: check for unrolling/vectorization or a looser regex.

## Expected output
- One test file per feature or fix, in the directory "Where the test goes" gives.
- It contains `dg-do`, `dg-options`, `dg-require-effective-target` (if ISA-specific) and a `dg-final` scan or a run check.
- It passes on the intended target and is skipped (`UNSUPPORTED`), not failed, elsewhere.

## Pitfalls
- Unknown effective-target keyword: the test errors instead of being skipped.
- Missing `dg-require-effective-target`: the test fails on targets without the ISA.
- A scan regex that also matches other instructions (anchor with `\m...\M`).
- A hard-coded register number that changes with allocation decisions.
- Count that depends on optimization level or endianness without a selector.
- `dg-do run` with no hardware guard: fails on older hardware.
