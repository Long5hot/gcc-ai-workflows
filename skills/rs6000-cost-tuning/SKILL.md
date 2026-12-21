---
name: rs6000-cost-tuning
description: Read or change rs6000 cost models (rs6000_rtx_costs, rs6000_insn_cost, the cost attribute, per-CPU processor_costs tables, register/memory move and vectorizer costs) and check the effect on generated code.
---
# Skill: rs6000-cost-tuning

Entry point: `rs6000-target`.

Costs decide between equivalent code sequences; they never make code correct. A cost
change moves code generation for every program on every CPU that shares the table: treat
it as a target-wide change. Read the `sashiko-review` "While writing" rules first.

## Where the costs are (`gcc/config/rs6000/`)

| Hook / data | Implementation | Used for |
|-------------|----------------|----------|
| `TARGET_RTX_COSTS` | `rs6000_rtx_costs` (rs6000.cc) | cost of an rtx expression: expand (`set_src_cost`, multiply synthesis in `expmed.cc`), cse, fwprop and others |
| `TARGET_INSN_COST` | `rs6000_insn_cost` (rs6000.cc) | cost of a recognized insn: combine, ifcvt, dse, cfgrtl and others via `insn_cost ()` |
| `TARGET_ADDRESS_COST` | `hook_int_rtx_mode_as_bool_0` | every address costs 0 |
| `TARGET_REGISTER_MOVE_COST` | `rs6000_register_move_cost` | IRA/LRA class choice |
| `TARGET_MEMORY_MOVE_COST` | `rs6000_memory_move_cost` | IRA/LRA spill vs. register (`rs6000-register-allocation`) |
| `TARGET_VECTORIZE_BUILTIN_VECTORIZATION_COST` | `rs6000_builtin_vectorization_cost` | per-statement vector costs |
| `TARGET_VECTORIZE_CREATE_COSTS` | `rs6000_vectorize_create_costs` → `class rs6000_cost_data` | loop costs, density penalty, suggested unroll factor |
| `struct processor_costs` | rs6000.h; tables `power8_cost`, `power9_cost`, `power10_cost`, ... in rs6000.cc | multiply/divide/FP latencies used by both cost hooks; cache sizes and prefetch streams set the `param_*` prefetch defaults |
| `cost`, `num_insns`, `type`, `size`, `length` attributes | rs6000.md and other `.md` files | inputs to `rs6000_insn_cost` |

### Which table is used
`rs6000_option_override_internal` sets `rs6000_cost`:
- `optimize_size` (`-Os`, `-Oz`): `size64_cost` or `size32_cost`, regardless of CPU.
- Otherwise by `rs6000_tune`: `-mtune`, else `-mcpu`, else the configured default.
  `PROCESSOR_POWER10` and `PROCESSOR_POWER11` both use `power10_cost`.

### How `rs6000_insn_cost` decides
1. Not recognized → 0.
2. Optimizing for size (`!speed`) → `get_attr_length (insn)`.
3. `cost` attribute > 0 → that value (e.g. the fusion patterns in `fusion.md` set `"cost" "8"`).
4. Otherwise `n` = the `num_insns` attribute, or `length / 4` with the extra length of
   prefixed instructions removed. Then by `type`: loads `COSTS_N_INSNS (n + 1)`;
   `mul`/`div` use `rs6000_cost->mulsi*`/`muldi`/`divsi`/`divdi` by the `size` attribute;
   FP types multiply `n` by `fp`/`dmul`/`sdiv`/`ddiv`; `sync`, `load_l`, `mfcr`, `mfcrf`
   `COSTS_N_INSNS (n + 2)`; anything else `COSTS_N_INSNS (n)`.
A new multi-instruction pattern with the wrong `length` or no `num_insns` gets the wrong
cost; that is the most common cost bug in a new `.md` pattern.

## Changing a cost

1. Find the decision. Combine: `-fdump-rtl-combine` prints
   `allowing|rejecting combination of insns ...` with the original and replacement costs.
   It rejects a combination when both costs are > 0 and the new cost is higher. Expand and
   others: `-mdebug=cost` prints every `rs6000_rtx_costs` query (mode, outer code, total,
   `speed`) to stderr, and the selected table at startup (`rs6000-target`, `gcc-debugging`).
2. Change the narrowest thing: the pattern's `cost`/`num_insns`/`length`, or one case in
   `rs6000_rtx_costs`, before a table entry. A table entry affects every tuning that uses it.
3. List the siblings in `TASK.md`: other modes, `-m32`/`-m64`, the CPUs sharing the table,
   `-Os`, `speed == false` paths, and `rs6000_insn_cost` vs. `rs6000_rtx_costs` when both
   see the same construct.
4. Compare code generation before/after with the same flags, for every `-mcpu` the change
   can affect: baseline compiler vs. `<build>` (`vanila-build` vs. `patched-build` in the
   `parallel-workflow` layout). No baseline build: ask (`AGENTS.md`, "Source and Build Trees").
5. Test (`rs6000-dejagnu`): `scan-assembler` / `scan-assembler-not` with an explicit
   `-mdejagnu-cpu=`, plus `scan-rtl-dump` on the combine dump when the test is about a
   combine decision. Run the whole `powerpc.exp` as well: cost changes move other tests.
6. Performance claims need measurements on Power hardware (SPEC or a benchmark the user
   names). The AI does not invent numbers: write "not measured" and give the commands.

## Pitfalls
- Changing `power10_cost` changes POWER11 too.
- Fixing a missed combine by lowering a cost instead of fixing the pattern or the canonical
  form (`rtl-canonical-forms` skill): other code gets worse.
- `rs6000_rtx_costs` returns `true` (cost final) or `false` (also add the operands' costs);
  returning the wrong one double-counts or drops the operands.
- `-Os` uses the size tables and `length`, not the speed costs: test it separately when the
  change touches size.
- The vectorizer density parameters (`--param=rs6000-density-pct-threshold=`,
  `rs6000-density-size-threshold=`, `rs6000-density-penalty=`) are undocumented tuning
  knobs. Use them to experiment, not as a fix.
