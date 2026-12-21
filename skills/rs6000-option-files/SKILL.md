---
name: rs6000-option-files
description: rs6000-only option facts - rs6000.opt, rs6000_isa_flags masks, rs6000-cpus.def mask sets, rs6000_opt_masks for target attribute/pragma, the invoke.texi node. Use with option-files.
---
# Skill: rs6000-option-files

Method: `option-files`. Entry point: `rs6000-target`.

## Files
- `gcc/config/rs6000/rs6000.opt` (+ `rs6000.opt.urls`, regenerated).
- `gcc/config/rs6000/rs6000-cpus.def` — CPU names and the ISA mask sets per CPU.
- `gcc/common/config/rs6000/rs6000-common.cc` — option handling shared with the driver
  (e.g. `-mdebug=`).

## ISA flag example
```
mpcrel
Target Mask(PCREL) Var(rs6000_isa_flags)
Generate (do not generate) pc-relative memory addressing.
```
`Mask(PCREL) Var(rs6000_isa_flags)` generates `OPTION_MASK_PCREL` and `TARGET_PCREL`.

## Checklist additions for a new rs6000 ISA flag
1. Add it to the mask sets in `rs6000-cpus.def` (`ISA_*_MASKS*`, `POWERPC_MASKS`) so
   `-mcpu=` turns it on.
2. Add it to `rs6000_opt_masks[]` in `rs6000.cc` so the `target` attribute and pragma accept it.
3. `gcc/doc/invoke.texi`, node "RS/6000 and PowerPC Options", and the summary list
   (`rs6000-documentation`).

## Pitfalls
- A new mask missing from `rs6000-cpus.def`: `-mcpu=` never enables it.
- Using `-mpower8-vector`, `-mpower9-vector` or `-mpower10` in tests or docs: they are
  `WarnRemoved` (only their mask bits remain, set through `-mcpu=`). Use `-mcpu=powerN`.
