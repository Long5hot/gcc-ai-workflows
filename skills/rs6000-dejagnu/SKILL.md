---
name: rs6000-dejagnu
description: rs6000-only test facts - gcc.target/powerpc, powerpc.exp, -mdejagnu-cpu, PowerPC effective targets and *_hw run guards, example compile test. Use with dejagnu.
---
# Skill: rs6000-dejagnu

Method: `dejagnu`. Entry point: `rs6000-target`.

Tests: `gcc/testsuite/gcc.target/powerpc/` (C++: `g++.target/powerpc/`); run with
`powerpc.exp`. `gcc/doc/sourcebuild.texi`'s PowerPC keyword list is incomplete; trust
`target-supports.exp`.

## Compile test (codegen)
```c
/* { dg-do compile } */
/* { dg-options "-O2 -mdejagnu-cpu=power9 -mvsx" } */
/* { dg-require-effective-target powerpc_vsx } */

/* What this test verifies.  */
#include <altivec.h>

vector int
foo (vector int a, vector int b)
{
  return vec_add (a, b);
}

/* { dg-final { scan-assembler-times {\mvadduwm\M} 1 } } */
```

## Run test
```c
/* { dg-do run { target power10_hw } } */
/* { dg-options "-O2 -mdejagnu-cpu=power10" } */
```

## Rules
- CPU: `-mdejagnu-cpu=powerN` in `dg-options`, not `-mcpu=`. It is a driver spec in
  `rs6000.h` (testsuite only): it removes every `-mcpu=`/`-mtune=` (including one from
  `--target_board`) and passes `-mcpu=powerN`. `-mdejagnu-tune=` does the same for `-mtune=`.
- Select the ISA with `-mdejagnu-cpu=powerN` rather than individual `-m` feature flags where possible.
- Scans anchored: `{\mxxland\M}`; an unanchored `"xxland"` also matches `xxlandc`.
- Prefer `compile` tests for code generation: they run on any PowerPC test machine.
- Run tests: guard with a `*_hw` keyword (below); fail with `abort ()`.
- A PR test: `/* PR target/NNNNNN */` (component `target`).

## Scan examples
```c
/* { dg-final { scan-assembler {\mxxland\M} } } */
/* { dg-final { scan-assembler-times {\mvadduwm\M} 2 } } */
/* { dg-final { scan-assembler-not {\mlvx\M} } } */
/* { dg-final { scan-assembler-times {\mvstribr\M} 1 { target le } } } */
```

## Effective targets
| Compile-time | Meaning |
|--------------|---------|
| `powerpc_altivec` | AltiVec enabled |
| `powerpc_vsx` | current options generate VSX |
| `power10_ok` | target supports `-mcpu=power10` |
| `powerpc_htm_ok` | target supports `-mhtm` |
| `has_arch_pwr8` `has_arch_pwr9` `has_arch_pwr10` | `-mcpu` in effect is at least that |
| `has_arch_ppc64` `powerpc64` | 64-bit instructions / executing them |
| `lp64` `ilp32` `int128` | ABI / type availability |
| `powerpc_pcrel` `powerpc_prefixed_addr` | PC-relative / prefixed insns generated |
| `be` `le` | endianness; `{ target le }`, `{ xfail be }` |

The run-time keywords below are cases in the `is-effective-target` switch of
`target-supports.exp` (`check_<kw>_available`), not `check_effective_target_*` procedures.

| Run-time (hardware) | Executes |
|---------------------|----------|
| `vmx_hw` | AltiVec |
| `vsx_hw` | VSX |
| `p8vector_hw` | power8 vector |
| `p9vector_hw` | power9 vector |
| `power10_hw` | power10 |

## Run
```sh
make check-gcc RUNTESTFLAGS="powerpc.exp=my-test.c"
make check-gcc RUNTESTFLAGS="powerpc.exp"
make check-gcc RUNTESTFLAGS="--target_board=unix/-mcpu=power10 powerpc.exp=my-test.c"
```
Debugging by hand: use the test's `dg-options` with `-mdejagnu-cpu=` replaced by `-mcpu=`.

## Pitfalls
- `-mcpu=` in `dg-options` instead of `-mdejagnu-cpu=`.
- A run test without a `*_hw` guard: fails on older POWER hardware.
- A count that differs between BE and LE or `-m32`/`-m64` without a selector.
