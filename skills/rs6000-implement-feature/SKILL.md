---
name: rs6000-implement-feature
description: rs6000-only steps for a new feature - which rs6000 files a new ISA feature, instruction or builtin touches, ISA mask wiring, powerpc testing. Use with implement-feature.
---
# Skill: rs6000-implement-feature

Method: `implement-feature`. Entry point: `rs6000-target`.

## Find a model first
- Instruction patterns: `rs6000.md`, `altivec.md`, `vsx.md`, `mma.md`, `dfp.md` and the other
  feature `.md` files (`rs6000-rtl-patterns`).
- Builtins: `rs6000-builtins.def`, `rs6000-builtin.cc` (`rs6000-builtins`).
- Options: `rs6000.opt`, `rs6000-cpus.def` (`rs6000-option-files`).

## Order (avoids forward references)
1. `rs6000.opt` — option with `Mask(X) Var(rs6000_isa_flags)`; this generates `OPTION_MASK_X` and `TARGET_X` (if new ISA feature or option)
2. `rs6000-cpus.def` — add the new mask to the CPU mask sets (`ISA_*_MASKS*`, `POWERPC_MASKS`)
3. `rs6000.h` — only if a derived `TARGET_*` macro is needed
4. Feature `.md` file — instruction pattern
5. `predicates.md` — new predicate (if needed)
6. `rs6000-builtins.def` — builtin entry
7. `rs6000-overload.def` — overload entry (if overloaded)
8. `rs6000-builtin.cc` — only if the builtin needs special expansion or folding
9. `rs6000.cc` — initialization or hook update (if needed)
10. `gcc/doc/extend.texi`, `gcc/doc/invoke.texi` (`rs6000-documentation`)
11. Tests in `gcc.target/powerpc/` (`rs6000-dejagnu`)

Similar builtins: `grep -n -A12 '^\[power10\]' gcc/config/rs6000/rs6000-builtins.def`.

## Files to know
`rs6000.cc`, `rs6000.md` and the feature `.md` files, `predicates.md`, `constraints.md`,
`rs6000-builtins.def`, `rs6000-builtin.cc`, `rs6000-overload.def`, `rs6000.opt`, `rs6000.h`,
`rs6000-cpus.def` (all in `gcc/config/rs6000/`).

## ISA feature
- Option in `rs6000.opt` with `Mask(X) Var(rs6000_isa_flags)`; that generates
  `OPTION_MASK_X` and `TARGET_X` (`rs6000-option-files`).
- Add the mask to the CPU mask sets in `rs6000-cpus.def`, and to `rs6000_opt_masks[]` for
  the `target` attribute/pragma.
- Guard every pattern (`TARGET_X` or the `isa` attribute, `rs6000-md-iterators`).
- Check the interactions with existing ISA levels (`-mcpu=` older and newer).

## Builtins
`rs6000-builtins` skill: definition, overloads, expansion, folding, documentation,
argument handling, pass-by-reference semantics where applicable.

## Validation
```
make -C <build>/gcc rs6000.o
make -C <build> check-gcc RUNTESTFLAGS="powerpc.exp=<test>"
```
Tests: `rs6000-dejagnu`.

## Pitfalls
- A mask added to `rs6000.opt` but not to `rs6000-cpus.def`: `-mcpu=` never enables it.
- Patterns guarded on one ISA level while the builtin is available at another.
