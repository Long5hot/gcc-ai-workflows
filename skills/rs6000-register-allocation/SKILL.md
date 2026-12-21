---
name: rs6000-register-allocation
description: rs6000-only register-allocation facts - IRA+LRA only, register classes and constraint letters, rs6000_secondary_reload, move costs, GPR/VSR moves. Use with register-allocation.
---
# Skill: rs6000-register-allocation

Method: `register-allocation`. Entry point: `rs6000-target`.

## Allocator
rs6000 runs IRA then LRA. It does not override `TARGET_LRA_P` (default: LRA), and `-mlra`
has been an ignored stub since 2017 (commit 7a5cbf29beb). `reload.cc`/`reload1.cc` never
run for rs6000. Old release branches (GCC 7 and earlier) did have `-mno-lra`.

| Name | rs6000 |
|------|--------|
| `TARGET_SECONDARY_RELOAD` | `rs6000_secondary_reload` |
| secondary reload helper patterns | `reload_<mode>_<...>` in `rs6000.md`, `mma.md` |
| `TARGET_REGISTER_MOVE_COST` / `TARGET_MEMORY_MOVE_COST` | `rs6000_register_move_cost` / `rs6000_memory_move_cost` (`rs6000.cc`; `rs6000-cost-tuning`) |

## Register classes
`gcc/config/rs6000/rs6000.h`, `enum reg_class` and `REG_CLASS_CONTENTS`.

| Class | Contents | Constraint |
|-------|----------|------------|
| `GENERAL_REGS` | GPRs r0–r31 | `r` |
| `FLOAT_REGS` | FPR = VSR 0–31 | `f`, `d` |
| `ALTIVEC_REGS` | VMX = VSR 32–63 | `v` |
| `VSX_REGS` | all VSRs 0–63 | `wa` |
| `LINK_REGS` | LR | — |
| `CTR_REGS` | CTR | — |
| `CR_REGS` | condition registers | — |
| `CA_REGS` | carry bit | — |

Also `NO_REGS` (empty) and the unions in `enum reg_class`.

Files: `rs6000.h` (classes), `constraints.md` (letters → classes; `f`/`d` share
`RS6000_CONSTRAINT_d`, `wa` and its legacy aliases share `RS6000_CONSTRAINT_wa`),
`predicates.md`, `rs6000.cc` (`rs6000_init_hard_regno_mode_ok` fills `rs6000_constraints[]`
and the mode/class tables; move costs).

Subset relations follow from `REG_CLASS_CONTENTS`; query with `reg_class_subset_p`.
`-mdebug=reg` prints the classes and modes chosen at startup (`rs6000-target`).

## Pitfalls
- Moving a value between VSR and GPR is expensive; avoid gratuitous cross-class moves.
- Changing `REG_CLASS_CONTENTS` in `rs6000.h` shifts the cost of every pattern using that class; benchmark before committing.
- Looking for an `-mno-lra` option on trunk: there is none.
