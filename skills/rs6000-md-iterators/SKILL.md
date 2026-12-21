---
name: rs6000-md-iterators
description: rs6000-only iterator names, the isa attribute values, length and clobbers in rs6000 splits. Use with md-iterators-splits.
---
# Skill: rs6000-md-iterators

Method: `md-iterators-splits`. Entry point: `rs6000-target`.

## Iterators
List them: `grep -n 'define_\(mode\|code\|int\)_\(iterator\|attr\)' gcc/config/rs6000/<file>.md`.
- Common: `GPR` `P` `SDI` `INT` `SFDF` (rs6000.md), `VEC_A` (vector.md), `VSX_F` `VSX_L`
  `VI2` (vsx.md), `VM` (altivec.md).
- `GPR` is `[SI (DI "TARGET_POWERPC64")]`: the DI form exists only with 64-bit
  instructions, so a `GPR` pattern covers `-m32` and `-m64` differently.

## `isa` attribute (per alternative)
Values: `any p5 p6 p7 p7v p8 p8v p9 p9v p9kf p9tf p10 future mma dmf`
(`define_attr "isa"` in `rs6000.md`). `[(set_attr "isa" "*,p9v")]` — one value per
alternative, `*` = default. The whole-pattern gate stays in the condition (`TARGET_...`).

## Splits
- `length` = 4 bytes per instruction, written as if none were prefixed. The `prefixed`
  attribute (ISA 3.1) is computed when `TARGET_PREFIXED` and `maybe_prefixed` allow it, for
  types `load` `fpload` `vecload` `fused_load_cmpi` `store` `fpstore` `vecstore` `integer`
  `add`; another pattern that emits a prefixed instruction sets it, and `max_prefixed_insns` when there are
  several. `ADJUST_INSN_LENGTH` (`rs6000_adjust_insn_length`) adds the extra bytes.
- A split output keeps every `CA_REGNO` or CR clobber the input pattern had that its
  instructions still write.

## Pitfalls
- Repeating `TARGET_POWERPC64` in a `GPR` pattern's condition (the iterator already has it).
- An `isa` value lower than an instruction the alternative emits after splitting.
