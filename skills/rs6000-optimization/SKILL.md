---
name: rs6000-optimization
description: rs6000-only optimization facts - rs6000 target passes (p8swap, pcrel-opt), string/memory expansion, pass registration files, -mcpu levels to check. Use with optimization.
---
# Skill: rs6000-optimization

Method: `optimization`. Entry point: `rs6000-target`. Costs: `rs6000-cost-tuning`.

## rs6000 optimization code
| File | What |
|------|------|
| `gcc/config/rs6000/rs6000-string.cc` | inline block move/clear, `memcmp`, `strncmp`/`strcmp` expansion |
| `gcc/config/rs6000/rs6000-p8swap.cc` | POWER8 little-endian doubleword-swap (`xxswapdi`) removal (`pass_analyze_swaps`), before `cse1` |
| `gcc/config/rs6000/rs6000-pcrel-opt.cc` | optimizes a `PCREL_GOT` load of an external address followed by one load or store through it (`pass_pcrel_opt`), before `sched2` |
| `gcc/config/rs6000/rs6000-passes.def` | rs6000 pass registration (`PASSES_EXTRA` in `t-rs6000`) |
| `gcc/config/rs6000/t-rs6000` | build rules for the rs6000 `.cc` files |
| `gcc/config/rs6000/rs6000.md` and feature `.md` files | `define_peephole2` patterns |
| `gcc/config/rs6000/rs6000.cc` | cost functions, target hooks, optimization flags |

## A new rs6000 pass
Model it on `rs6000-p8swap.cc`: it scans with `NONDEBUG_INSN_P`, so `-fcompare-debug`
holds. Register it in `rs6000-passes.def`, declare `make_pass_<name>` in
`rs6000-protos.h`, add the object to the rs6000 `extra_objs` in `gcc/config.gcc` and a
rule in `t-rs6000`. Gate on the `TARGET_*` flag.

## Checking a missed optimization
Reproduce with the reported `-mcpu=powerN` and `-m32`/`-m64`. Check the other `-mcpu`
levels that enable the same patterns, and both endiannesses for vector code
(`rs6000-target`, "Siblings").

## Pitfalls
- A vector optimization tested only on little-endian: `rs6000-p8swap.cc` exists because
  POWER8 LE vector loads and stores swap doublewords.
- Benchmarks on one POWER generation presented as general.
