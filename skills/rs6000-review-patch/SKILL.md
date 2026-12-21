---
name: rs6000-review-patch
description: rs6000-only review checklist - CA_REGNO/CR clobbers, rs6000 predicates/constraints/register classes, TARGET_*/isa guards against rs6000.opt and rs6000-cpus.def, builtin .def and overload entries, BE/LE and -m32/-m64, powerpc tests. Use with review-patch.
---
# Skill: rs6000-review-patch

Method: `review-patch` and `sashiko-review`. Entry point: `rs6000-target`.

## rs6000 checks
- **Clobbers:** carrying instructions clobber `CA_REGNO` (`(clobber (reg:GPR CA_REGNO))`);
  record (dot) forms set a CR field (`rs6000-rtl-patterns`).
- **Predicates/constraints:** against `gcc/config/rs6000/predicates.md` and `constraints.md`;
  no new uses of legacy `wd wf wi ws ww`; `%x<n>` for `wa` operands.
- **Register classes:** match `rs6000.h` (`rs6000-register-allocation`); no needless
  GPR↔VSR moves.
- **UNSPEC:** `grep -n UNSPEC_<NAME> gcc/config/rs6000/*.md` before accepting a new one.
- **Guards:** the `TARGET_*` flag (from `Mask()` in `rs6000.opt`) or the alternative's `isa`
  value covers every instruction emitted, checked against `rs6000-cpus.def`
  (`rs6000-md-iterators`, `rs6000-option-files`).
  Derived flags are in `rs6000.h`.
- **Bootstrap:** changes to `rs6000.cc`, `rs6000.h` or core `.md` files need a full bootstrap
  on a Power host (LE; BE too when endian-sensitive), last and once, on the final code.
- **Builtins (`rs6000-builtins`):** the `rs6000-builtins.def` prototype matches the modes of
  the pattern it names and sits in the right `[stanza]`; an overloaded builtin has its
  `rs6000-overload.def` entry; `extend.texi` documents it (`rs6000-documentation`).
- **Siblings:** BE and LE, `-m32` and `-m64`, every `-mcpu` level that enables the pattern
  (`rs6000-target`).
- **Tests (`rs6000-dejagnu`):** in `gcc.target/powerpc/`, `-mdejagnu-cpu=`, the right
  effective target, `*_hw` guard on run tests, `/* PR target/N */`.

## Files usually involved
`rs6000.cc`, `rs6000.md` and feature `.md` files, `predicates.md`, `constraints.md`,
`rs6000-builtin.cc`, `rs6000-builtins.def`, `rs6000-overload.def`, `rs6000.h`,
`rs6000-cpus.def`, `gcc/doc/extend.texi`, `gcc/doc/invoke.texi`.

## Pitfalls
- A missing `rs6000-overload.def` entry for a new overloaded builtin.
- `.def` prototype types that do not match the named pattern's modes.
- A fix checked on LE `-m64` only.
