---
name: gcc-debugging
description: Debug the compiler itself: find the cc1 command, read the ICE, locate the pass with dumps, -fdisable/-fdbg-cnt, gdb with GCC's hooks (pr, pt, pgg).
---
# Skill: gcc-debugging

Every command here runs the compiler: Host Gate first. `NO_BUILD`: give the commands to
the user, or work from the output quoted in the bug. `$B` is `<build>` and
`<src>` its source tree, resolved as in `AGENTS.md` ("Source and Build Trees"):
`patched-build/` in the vanila/patched layout, otherwise the build directory of the tree
being changed. Keep files in the work directory `reduce-testcase` names. A baseline build
(`vanila-build/`, or one the user names) is only for comparing.

## 1. Get the cc1 command

The driver (`xgcc`) runs `cc1`/`cc1plus`; debug those, not the driver.
```sh
$B/gcc/xgcc -B$B/gcc/ -O2 -mcpu=power10 -S t.c -###     # print the commands, run nothing
$B/gcc/xgcc -B$B/gcc/ -O2 -mcpu=power10 -S t.c -v       # print and run them
```
Or run the whole driver under gdb: `xgcc ... -wrapper gdb,--args` runs every
subprogram under `gdb --args`.

## 2. Read the ICE

| Output | Meaning |
|--------|---------|
| `internal compiler error: in <func>, at <file>:<line>` | `gcc_assert` or `gcc_unreachable` failed (both call `fancy_abort`) |
| `internal compiler error: Segmentation fault` | a signal; the `<func>` is in the backtrace |
| `unrecognizable insn:` + RTL | an insn no pattern matches: a pattern's predicate or condition, or a pass that built it |
| `insn does not satisfy its constraints:` + RTL | it matched a pattern, but the operands fit no alternative: constraints or register allocation |
| (both of the above) | then `internal compiler error: in <func>, at <file>:<line>` names the function that checked, not the one that built the insn |
| `during RTL pass: <name>` / `during GIMPLE pass: <name>` | the pass that was running |
| `RTL check: ...` / `tree check: ...` / `gimple check: ...` | a checking-build accessor caught the wrong code or operand |

A release build (`--enable-checking=release`) still keeps `gcc_assert`, but drops
`gcc_checking_assert` and the RTL/tree checks. A trunk build defaults to `yes,extra`. An
ICE seen only with checking is still a bug. `-fchecking=2` enables more checks.
`-freport-bug` writes a preprocessed reproducer on an ICE.

## 3. Find the pass that goes wrong

```sh
xgcc ... -fdump-passes                        # pass list and which are on (stderr)
xgcc ... -fdump-tree-all -fdump-rtl-all       # every dump: t.c.NNNt.<pass>, t.c.NNNr.<pass>
xgcc ... -fdump-tree-<pass>-details           # one pass, with details
xgcc ... -fdump-rtl-<pass>-slim               # one RTL pass, compact form
xgcc ... -fdump-unnumbered                    # no insn numbers or addresses: diffable dumps
```
- Walk the dumps in order; the first dump where the bad form appears names the pass.
  For a difference between two compilers (baseline vs. `<build>`), diff the same dump
  from both with `-fdump-unnumbered`.
- `-fdump-tree-<pass>-folding` shows `match.pd` patterns applied (`match-pd` skill).
- `-fdump-rtl-combine` (no extra option) prints each attempt with
  `allowing|rejecting combination of insns ...` and the original and replacement costs.
- Switch a pass off to prove it is the cause: `-fdisable-tree-<pass>`,
  `-fdisable-rtl-<pass>` (also `-fdisable-ipa-<pass>`, and `-fenable-...`). Names are the
  dump names.
- Narrow to one transformation: `-fdbg-cnt-list` prints the debug counters
  (`gcc/dbgcnt.def`). `-fdbg-cnt=<name>:<upper>` allows only the first `<upper>` events;
  bisect `<upper>` to the event that breaks the code.
- `-fcompare-debug` (debug info changes the code) and `-fdump-final-insns=<file>` for
  `-g`/`-g0` divergence.

## 4. gdb

`configure` writes `$B/gcc/.gdbinit`. It sources `gcc/gdbinit.in` and loads
`gcc/gdbhooks.py` (pretty-printers). gdb refuses it until the directory is trusted; add
to `~/.gdbinit` once:
```
add-auto-load-safe-path /abs/path/to/<build>/gcc
```
Then run from `$B/gcc` (that is where gdb looks for `.gdbinit`); gdb prints
`Successfully loaded GDB hooks for GCC`:
```sh
cd $B/gcc
gdb --args ./cc1 -fpreprocessed t.i -quiet -O2 -mcpu=power10 -o t.s   # the cc1 line from -###
(gdb) break fancy_abort          # assert / unreachable
(gdb) break internal_error       # every ICE, signals included
(gdb) run
(gdb) bt
```
GCC's commands (`help-gcc-hooks` lists them):
| Command | Calls |
|---------|-------|
| `pr X` | `debug_rtx`: one rtx or insn |
| `prl X` | `debug_rtx_list` from an insn (`debug_rtx_count` controls how many) |
| `pt X` | `debug_tree` |
| `pgg X` | `debug_gimple_stmt` |
| `pgs X` / `pge X` | `debug_generic_stmt` / `debug_generic_expr` |
| `pp X` | the overloaded `debug ()` for any type that has one |
| `pel X` | `expand_location` |
| `trt X` | `TREE_TYPE` |
| `pcfun` | the current function |
| `break-on-diagnostic` | stop at each diagnostic emitted |
| `rh` | reload `gdbhooks.py` after editing it |
With no argument they print `$`, the last value gdb printed. `p *insn` shows the raw
structure; `p/r` turns the pretty-printers off.

Debug a `cc1` built with `-O0 -g` when values show as `<optimized out>`: configure a
separate build with `CFLAGS='-O0 -g' CXXFLAGS='-O0 -g'` (and `--disable-bootstrap`).
That is a new build: it needs the user's approval.

## 5. rs6000 debug output

`-mdebug=<what>` prints rs6000 internals to stderr: `stack`, `arg`, `reg`, `addr`, `cost`,
`target`, `builtin`, `all` (`common/config/rs6000/rs6000-common.cc`). `!name` turns one off
(`-mdebug=all,!cost`). `-mdebug=cost` prints the selected cost table at startup, then wraps
`rs6000_rtx_costs` and the address cost and prints each query (`rs6000-cost-tuning`).
`-mdebug=reg` prints the register classes and modes chosen at startup.

## Pitfalls
- Debugging `xgcc` instead of `cc1`: the driver does not compile.
- Running `cc1` without `-fpreprocessed` on a `.i` file: it preprocesses again.
- Dumps from compilers with different options or bases: they differ for unrelated reasons.
- `-fdisable-<pass>` hides the symptom: it proves which pass shows it, not that the pass is wrong. The root cause can be an earlier pass that produced bad input.
