---
name: rs6000-target
description: Entry point for any work that touches the rs6000 (PowerPC/POWER) backend - gcc/config/rs6000, powerpc tests, powerpc*-*-* bugs. File map, ISA levels, rs6000 sibling dimensions, debug options, and which rs6000-* skill to load next.
---
# Skill: rs6000-target

Load this first whenever the task touches rs6000 code or tests, or a target-independent
change reaches rs6000 (`AGENTS.md`, "Target Routing"). It holds only rs6000 facts; the
general method is in the target-independent skills it points to.

## Scope

| What | Where |
|------|-------|
| Backend | `gcc/config/rs6000/`, `gcc/common/config/rs6000/rs6000-common.cc`, `libgcc/config/rs6000/` |
| Tests | `gcc/testsuite/gcc.target/powerpc/`, `gcc/testsuite/g++.target/powerpc/`; run with `powerpc.exp` |
| Triplets | `powerpc*-*-*`, `rs6000-*-*` (`cpu_type=rs6000` in `gcc/config.gcc`) |
| Bugzilla | component `target`; subject prefix `rs6000:` (`commit-message`) |
| Maintainers | `grep -n 'rs6000/powerpc port' MAINTAINERS` |
| Sashiko | no `config-rs6000` code note yet; it applies the `general`, `rtl-backend` and `testsuite` maintainer notes (`.ai/reference/sashiko-gcc/maintainers/`) |

## rs6000 skills (load by topic, after this one)

| Topic | Skill |
|-------|-------|
| `define_insn`/`define_expand`: predicates, constraints, clobbers, UNSPECs | `rs6000-rtl-patterns` (method: `rtl-patterns`) |
| iterators, `isa` attribute, splits | `rs6000-md-iterators` (method: `md-iterators-splits`) |
| builtins and overloads | `rs6000-builtins` |
| register classes, IRA/LRA, secondary reload | `rs6000-register-allocation` (method: `register-allocation`) |
| target passes, peephole2, string expansion, missed optimizations | `rs6000-optimization` (method: `optimization`) |
| costs | `rs6000-cost-tuning` |
| `-m` options, ISA masks | `rs6000-option-files` (method: `option-files`) |
| `extend.texi`/`invoke.texi` PowerPC nodes | `rs6000-documentation` (method: `documentation`) |
| tests in `gcc.target/powerpc` | `rs6000-dejagnu` (method: `dejagnu`) |
| reviewing an rs6000 patch | `rs6000-review-patch` (method: `review-patch`, `sashiko-review`) |
| new ISA feature, file set | `rs6000-implement-feature` (method: `implement-feature`) |

## Siblings every rs6000 change must cover

Endianness (`powerpc64le` and big-endian `powerpc64`/`powerpc`), word size (`-m32`,
`-m64`), every `-mcpu` level that enables the pattern (`isa` attribute, `TARGET_*`), every
mode of the iterator, and the sibling builtins and overloads. Vector lane numbers and
`SUBREG` byte offsets differ between BE and LE.

## Sashiko severity, rs6000 examples

| Level | Examples |
|-------|----------|
| Critical | missing `CA_REGNO` or CR-field clobber; missing earlyclobber `=&`; wrong BE/LE lane or `SUBREG` byte offset; calling-convention mismatch |
| High | unrecognizable insn from an rs6000 split; `INTVAL` on a non-`CONST_INT` in `rs6000.cc` |
| High | rejects-valid in `vec_*` overload resolution (`rs6000-c.cc`) |
| Medium | accepts-invalid in `vec_*` overload resolution (`rs6000-c.cc`) |

The general meaning of each level, and the non-target examples: `sashiko-review`.

## Checking a middle-end change on rs6000

When "Target Routing" step 3 lists rs6000: compile the test with and without the ISA that
provides the pattern (e.g. `-mcpu=power8` vs. `-mcpu=power10`), read `-fdump-rtl-expand`
and the assembly, and add a `gcc.target/powerpc/` test when rs6000 code generation is the
point (`rs6000-dejagnu`).

## Submission

- Subject: `[PATCH] rs6000: <title> [PR<n>]`, e.g. `[PATCH] rs6000: Fix vec_permx wrong-code [PR125138]`.
- Testing line (only if it ran): `Bootstrapped and regtested on powerpc64le-linux-gnu with
  no regressions.`; add `powerpc64-linux-gnu` (BE) when the change is endian-sensitive.
- CC the port maintainers: `grep -n 'rs6000/powerpc port' MAINTAINERS`.

## Debug output (`-mdebug=`)

`-mdebug=<what>` prints rs6000 internals to stderr: `stack`, `arg`, `reg`, `addr`, `cost`,
`target`, `builtin`, `all`, comma-separated; `!name` turns one off (`-mdebug=all,!cost`).
Parsed in `gcc/common/config/rs6000/rs6000-common.cc`. `-mdebug=cost` prints the selected
cost table at startup, then wraps `rs6000_rtx_costs` and the address cost and prints each
query (`rs6000-cost-tuning`). `-mdebug=reg` prints the register classes and modes chosen
at startup. General compiler debugging: `gcc-debugging`.

## Compilers

The host's own `gcc`/`cc` on a non-Power machine does not target PowerPC. Check code
generation only with a PowerPC compiler (`<build>/gcc/xgcc -B<build>/gcc/`), under the
Host Gate.

## File map

### Core Source

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/rs6000.cc` | Main backend: target hooks, ISA selection, costs, predicates, RTL helpers |
| `gcc/config/rs6000/rs6000.h` | Target machine header: register classes, modes, macros |
| `gcc/config/rs6000/rs6000-internal.h` | Internal declarations shared across rs6000 source files |
| `gcc/config/rs6000/rs6000-protos.h` | Function prototypes exposed to the rest of GCC |
| `gcc/config/rs6000/rs6000-opts.h` | Definitions needed for option handling (enums used by `rs6000.opt`) |
| `gcc/config/rs6000/rs6000.opt` | Compiler options (`-m` flags) |
| `gcc/config/rs6000/rs6000-cpus.def` | CPU names, ISA feature masks, tune flags |

### Calling Conventions and ABI

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/rs6000-call.cc` | Calling conventions, argument passing, return values |
| `gcc/config/rs6000/rs6000-logue.cc` | Function prologue/epilogue, frame layout, save/restore sequences |
| `gcc/config/rs6000/rs6000-c.cc` | C/C++ frontend hooks, pragmas, `vec_*` overload resolution |

### Builtins

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/rs6000-builtin.cc` | Builtin expansion (`rs6000_expand_builtin`) and GIMPLE folding (`rs6000_gimple_fold_builtin`) |
| `gcc/config/rs6000/rs6000-builtins.def` | Builtin definitions in `[isa]` stanzas (prototype, ID, pattern, attrs) |
| `gcc/config/rs6000/rs6000-overload.def` | Overloaded builtin resolution tables |
| `gcc/config/rs6000/rs6000-gen-builtins.cc` | Build-time tool: generates builtin tables from .def files |

### Machine Description

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/rs6000.md` | Top-level machine description: includes all other .md files |
| `gcc/config/rs6000/predicates.md` | RTL predicates for instruction patterns |
| `gcc/config/rs6000/constraints.md` | Constraint definitions |
| `gcc/config/rs6000/altivec.md` | VMX/Altivec instruction patterns (all ISA levels) |
| `gcc/config/rs6000/vsx.md` | VSX instruction patterns (POWER7 through POWER10 and later) |
| `gcc/config/rs6000/vector.md` | Generic vector patterns |
| `gcc/config/rs6000/power10.md` | Scheduling description for Power10/Power11 (not instruction patterns) |
| `gcc/config/rs6000/power9.md` | Scheduling description for POWER9 (not instruction patterns) |
| `gcc/config/rs6000/power8.md` | Scheduling description for POWER8 (not instruction patterns) |
| `gcc/config/rs6000/mma.md` | MMA (matrix multiply assist) patterns |
| `gcc/config/rs6000/crypto.md` | Cryptographic instruction patterns |
| `gcc/config/rs6000/dfp.md` | Decimal floating point patterns |
| `gcc/config/rs6000/htm.md` | Hardware Transactional Memory patterns |
| `gcc/config/rs6000/sync.md` | Atomic/sync instruction patterns |
| `gcc/config/rs6000/fusion.md` | Instruction fusion patterns (generated by `genfusion.pl`; do not edit by hand) |
| `gcc/config/rs6000/pcrel-opt.md` | PC-relative addressing patterns |
| `gcc/config/rs6000/rs6000-modes.def` | Machine mode definitions |

### Optimizations

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/rs6000-string.cc` | Block move, block clear, memcmp and strncmp/strcmp inline expansion |
| `gcc/config/rs6000/rs6000-p8swap.cc` | POWER8 little-endian doubleword-swap (`xxswapdi`) removal pass |
| `gcc/config/rs6000/rs6000-pcrel-opt.cc` | PC-relative load/store optimization pass |
| `gcc/config/rs6000/rs6000-passes.def` | Registration of custom rs6000 RTL passes |

### Platform/ABI Targets

| Subdirectory/file | Purpose |
|-------------------|---------|
| `gcc/config/rs6000/linux.h`, `linux64.h`, `linuxaltivec.h` | Linux (BE/LE) target headers |
| `gcc/config/rs6000/aix.h`, `aix71.h`, `aix72.h`, `aix73.h` | AIX target headers |
| `gcc/config/rs6000/darwin.h` | Darwin/macOS target header |
| `gcc/config/rs6000/sysv4.h`, `eabi.h` | System V.4 (ELF) and embedded ABI target headers |
| `gcc/config/rs6000/rs6000-linux.cc` | Linux-specific target hooks |

### Intrinsic Headers (installed with compiler)

| File | Purpose |
|------|---------|
| `gcc/config/rs6000/altivec.h` | VMX intrinsics |
| `gcc/config/rs6000/htmintrin.h`, `htmxlintrin.h` | HTM intrinsics |
| `gcc/config/rs6000/amo.h` | Atomic memory operation intrinsics |
| `gcc/config/rs6000/ppc-asm.h` | Assembly macros for PPC |

## Search anchors

| What to search for | Where to grep |
|--------------------|---------------|
| Builtin name (e.g. `__builtin_altivec_`) | `rs6000-builtins.def`, `rs6000-builtin.cc` |
| Instruction pattern (e.g. `define_insn "add<mode>3"`) | `altivec.md`, `vsx.md`, `vector.md`, `rs6000.md` |
| Predicate (e.g. `altivec_register_operand`) | `predicates.md` |
| Constraint (e.g. `"wa"`, `"v"`) | `constraints.md` |
| TARGET flag (e.g. `TARGET_VSX`) | `rs6000.opt` (`Mask(VSX)` generates it), `rs6000.h` |
| ISA mask (e.g. `OPTION_MASK_POWER10`) | `rs6000.opt` (`Mask(POWER10)` generates it), `rs6000-cpus.def` |
| Target hook (e.g. `TARGET_EXPAND_BUILTIN`) | `rs6000.cc` (search `#undef TARGET_`) |

## ISA levels

| ISA level | `-mcpu=` | Key features |
|-----------|---------|-------------|
| ISA 2.06 | power7 | VSX (64 registers, 128-bit), popcntd |
| ISA 2.07 | power8 | power8 vector, crypto, quad-word memory |
| ISA 3.0 | power9 | power9 vector, modulo, IEEE 128-bit float hardware |
| ISA 3.1 | power10 | MMA, prefixed instructions, PC-relative addressing |

Later: `power11` (`POWER11_MASKS_SERVER`), `future` (`FUTURE_MASKS_SERVER`). Exact flag sets:
`ISA_*_MASKS_SERVER` and those in `rs6000-cpus.def`; the `RS6000_CPU` lines map each `-mcpu=` to them.
