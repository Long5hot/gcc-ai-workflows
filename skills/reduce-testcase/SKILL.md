---
name: reduce-testcase
description: Reduce a GCC testcase (ICE, wrong assembly, wrong code, a difference between two compilers) with cvise, or creduce when cvise is missing: reproduce first, preprocess, interestingness script, run, reproduce the result.
---
# Skill: reduce-testcase

Tools: cvise (https://github.com/marxin/cvise) and creduce
(https://github.com/csmith-project/creduce). Both shrink a file while an
*interestingness test* keeps returning 0.

## Pick the tool

```sh
if command -v cvise >/dev/null; then R=cvise
elif command -v creduce >/dev/null; then R=creduce
else echo "neither cvise nor creduce is installed"; fi
```
Use cvise if it is installed, otherwise creduce. Neither: tell the user and stop. Do not
install anything unless the user asks (`AGENTS.md`). The interestingness script is the
same for both.

## Host Gate

A reduction runs the compiler thousands of times.
| Policy | Do |
|--------|----|
| `NO_BUILD` | write the script and the commands; the user runs them on a host for the target |
| `COMPILE_ONLY` | only a script that runs the existing compiler for the target with `-S`; ask first (long run) |
| `ASK_FIRST` | ask, naming the command; wrong-code (it runs binaries) only here |

## Where

`<src>` and `<build>` as resolved in `AGENTS.md` ("Source and Build Trees").
- Compiler: `<build>/gcc/xgcc -B<build>/gcc/`, with absolute paths in the script.
- Work directory: `<build>/testcase/<task>/` in the vanila/patched layout (that is
  `patched-build/testcase/<task>/`); `.ai/work/<task>/` otherwise. Put the original file,
  `pr.i`, the script and the reduced result there, and run `cvise`/`creduce` from there.
  Copy the final script, the reduced file and the reproduce record to `.ai/work/<task>/`.
- A second compiler is used only by a two-compiler difference script: the baseline build
  (`vanila-build` in that layout, or one the user names). It still runs from the work
  directory above; never write into the baseline's trees.
- `<build>` already contains a change that hides the failure (step 0 does not reproduce
  there, but does with the baseline compiler): say so, and ask the user whether to reduce
  with the baseline compiler, from the same work directory.

## Order: reproduce, then reduce, then reproduce again

Never start a reduction before the failure reproduces. The reduction is only as good as
the reproduce command it is built from.

## 0. Reproduce first

1. Run the failing compile exactly as reported (compiler, all options, target options)
   and capture what it prints.
2. Write the **reproduce record** in `.ai/work/<task>/TASK.md`:
   - the exact command (absolute compiler path);
   - the exact failure signature: the ICE line and `during ... pass:` line, or the
     instruction that is wrong in the `.s`, or the wrong output and the expected output;
   - the compiler revision (`git -C <src> rev-parse HEAD`);
   - for a difference between two compilers, both commands and which side shows it.
3. Run it a second time. Same signature both times? An intermittent failure (memory,
   timing) cannot be reduced reliably: record that and stop.
4. Does not reproduce: compare revision, options, checking level and configure line
   (`grep -m1 '^  \$ ' $B/config.log`) with the report. Still nothing: report what was
   tried, and stop. Do not reduce.

Under `NO_BUILD` the reproduce step is the user's: give the commands, and wait for the
output before writing the script.

## 1. Preprocess with the failing options

Macros depend on the target options and the rest, so preprocess with exactly the options that
fail:
```sh
$CC -B$B/gcc/ <failing options> -E pr.c -o pr.i       # C;  C++: xg++ ..., -o pr.ii
```
`$B` is `<build>`, `$CC` is `$B/gcc/xgcc` (C++: `$B/gcc/xg++`). Build-tree `xg++`
does not find the build's libstdc++ headers by itself; add
`$($B/<target>/libstdc++-v3/scripts/testsuite_flags --build-includes)`. Run the reproduce
command on `pr.i`: it must show the same signature. If it does not, the preprocessing
changed something (options, macros): fix that first. On an ICE, `-freport-bug` also writes a
preprocessed reproducer to a temporary file.

## 2. Write the interestingness script

Rules shared by both tools:
- Exit status 0 = interesting (keep this variant); anything else = not interesting.
- It runs in a fresh temporary directory that holds a copy of the file. Refer to the file
  by its plain name (`pr.i`), and to everything else (compiler, reference files) by
  absolute path.
- It takes no arguments and must be executable: `chmod +x reduce.sh`.
- Match the specific failure, not just "it failed": reductions slide to another bug or to
  invalid code otherwise.
- Use `timeout` around anything that can hang; a variant may loop forever.

**ICE** (match the message and the location; the line number may move, so match the
function and file):
```sh
#!/bin/bash
B=/abs/path/to/<build>
timeout 60 $B/gcc/xgcc -B$B/gcc/ -O2 <target options> -S pr.i -o /dev/null 2>err.txt
grep -q 'internal compiler error: in <function>, at <file>' err.txt   # from the reproduce record
```
An ICE prints `internal compiler error: in <function>, at <file>:<line>`
(`gcc_assert`, `gcc_unreachable`), `internal compiler error: Segmentation fault` (a
signal), or `unrecognizable insn:` / `insn does not satisfy its constraints:`, followed by
`during RTL pass: <pass>` or `during GIMPLE pass: <pass>`. Match the first line and the
pass name.

**Wrong assembly** (codegen regression; compile only):
```sh
#!/bin/bash
B=/abs/path/to/<build>
timeout 60 $B/gcc/xgcc -B$B/gcc/ -O2 <target options> -S pr.i -o pr.s 2>/dev/null || exit 1
grep -q '<bad insn>' pr.s               # the bad instruction is still there
```

**Difference between two compilers** (baseline vs. `<build>`; `vanila-build` vs.
`patched-build` in the `parallel-workflow` layout):
```sh
#!/bin/bash
V=/abs/path/to/<baseline-build> P=/abs/path/to/<build>
FL="-O2 <target options>"
timeout 60 $V/gcc/xgcc -B$V/gcc/ $FL -S pr.i -o v.s 2>/dev/null || exit 1
timeout 60 $P/gcc/xgcc -B$P/gcc/ $FL -S pr.i -o p.s 2>/dev/null || exit 1
grep -q '<insn>' v.s && ! grep -q '<insn>' p.s     # the specific change, not "files differ"
```

**Wrong code** (C; runs binaries: `ASK_FIRST` only). The reduced program must stay free
of undefined behaviour, or the "bug" becomes the reducer's invention. The warning gate
compiles at `-O2`, because `-Wmaybe-uninitialized` and `-Warray-bounds` need optimization:
```sh
#!/bin/bash
B=/abs/path/to/<build>
CC="$B/gcc/xgcc -B$B/gcc/"
W="-Wall -Wextra -Werror=uninitialized -Werror=maybe-uninitialized -Werror=return-type \
   -Werror=implicit-function-declaration -Werror=implicit-int -Werror=int-conversion \
   -Werror=array-bounds -Werror=div-by-zero"
timeout 60 $CC -O2 $W -c pr.c -o /dev/null 2>/dev/null || exit 1
timeout 60 $CC -O0 pr.c -o good 2>/dev/null || exit 1
timeout 60 $CC -O2 pr.c -o bad 2>/dev/null || exit 1
timeout 10 ./good > good.out 2>&1 || exit 1
timeout 10 ./bad  > bad.out  2>&1
[ $? -ne 124 ] || exit 1                       # bad timed out: not this bug
! cmp -s good.out bad.out
```
Run `-fsanitize=undefined,address` on the final result (and ideally inside the script) with
the host's installed gcc or clang: the build-tree `xgcc` may not find a matching
`libubsan`/`libasan`. The script names `pr.c`; use your file's name (a `.i` from step 1
works: it keeps the line markers that mark system headers).

Build the script from the reproduce record: the same compiler, the same options, and a
check for the same signature. Then check it in both directions before starting:
- on the unreduced file it must exit 0 (`./reduce.sh; echo $?` in a copy of the directory);
- on a file without the failure it must exit non-zero (for example an empty `int x;` file,
  or the fixed compiler if there is one). A script that exits 0 on everything reduces to
  nothing.

While reducing, both tools run the script on every candidate and keep a candidate only
when the script still exits 0. That is the "reproduce after every step"; it is exactly as
precise as the script's check of the signature.
(`./reduce.sh; echo $?` in a copy of the directory). Both tools refuse to start otherwise.

## 3. Run

The reduced result replaces the input file; the original is kept as `<file>.orig` (not with
`--tidy`). Reduce a copy.
```sh
cvise   ./reduce.sh pr.i              # script first, then file
creduce ./reduce.sh pr.i
```
| Option | cvise | creduce | Use |
|--------|-------|---------|-----|
| `--n N` | yes (also `-n`) | yes | parallel jobs (default: number of cores) |
| `--timeout S` | yes | yes | per-test timeout, default 300 s |
| `--tidy` | yes | yes | no `.orig` backup |
| `--not-c` | yes | yes | input is not C/C++ (e.g. a `.md` or Fortran file): skip C passes |
| `--sllooww` | yes | yes | try harder, slower |
| `--save-temps` | yes | yes | keep the `/tmp/cvise-*` or `/tmp/creduce-*` directories |
| `--also-interesting N` | yes | yes | also save variants for which the script exits `N` (64-113 is usual) |
| `--print-diff` | yes | yes | show each change (debugging the reduction) |
| `--debug` | yes | yes | debug output |
| `-c 'CMD'` / `--commands` | yes | **no** | give the test as a shell command string, no script file |
| `--skip-interestingness-test-check` / `-s` | yes | **no** | skip the initial check (do not use it to hide a broken script) |
| `--list-passes`, `--start-with-pass`, `--remove-pass a,b` | yes | **no** (`--remove-pass <pass> [sub-pass]` only) | pass schedule |
| `--clang-delta-std c++17` | yes | **no** | C++ standard for the clang_delta passes |

Temporary files go to `$TMPDIR`; a tmpfs is faster. With more than one job, creduce may
leave directories in `/tmp` when interrupted.

## 4. Check the result

- Reproduce again by hand with the reproduce command from step 0, not with the script:
  the same signature (same message, function, pass; same wrong instruction; same wrong
  output). A different signature means the script was too loose: tighten it and reduce
  again from the `.orig` file.
- Check the reduced file reproduces with the original options only; remove any option
  that is no longer needed, one at a time, and reproduce after each removal.
- Two-compiler difference: the reduced file still shows the difference between them,
  and, once there is a fix, the fixed compiler no longer fails on it.
- Wrong code: rerun with the sanitizers and the warning set above. Any report means the test
  is invalid. Reduce again with a stricter script.
- Make it readable: rename identifiers, format GNU style, keep it compilable. Do not edit
  the logic by hand afterwards without rerunning the script.
- Turn it into a DejaGnu test (`dejagnu` skill): ICE → `dg-do compile` with the failing
  options; wrong assembly → `scan-assembler`; wrong code → `dg-do run` with `abort ()` on a
  wrong result. The test must fail without the fix.
- Save the script and the reduced file in `.ai/work/<task>/`.

## Pitfalls
- Reducing before the failure reproduces, or from a reproduce command nobody wrote down.
- Script greps only "error": reduces to a syntax error.
- Script ignores the compiler's exit status on a crash in a different pass: reduces to a different ICE.
- Relative compiler path: the script runs in a temporary directory, so it does not find the compiler.
- Reducing with options other than the ones that fail (target options, `-O`): reduces a different problem.
- Wrong-code reduction without the UB checks: the result reads an uninitialized variable or overflows, and is not a bug.
