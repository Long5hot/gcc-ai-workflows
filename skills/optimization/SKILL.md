---
name: optimization
description: Add or debug a peephole2, a target-specific RTL pass or a missed optimization in any backend; correctness rules for passes that rewrite insns. Target passes and files live in <cpu>-optimization.
---
# Skill: optimization

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/rtl-backend.md`, `.ai/reference/sashiko-gcc/notes/rtl-optimization.md`, `.ai/reference/sashiko-gcc/maintainers/middle-end.md` (GIMPLE).

Target-independent method. The target's own passes, files and examples are in its skill
(rs6000 → `rs6000-optimization`).

## When to Use
- Adding a peephole optimization or a target-specific RTL pass
- Investigating a missed optimization
- Evaluating the performance impact of a change

## Where an optimization belongs

```
Source → GENERIC → GIMPLE (SSA) → RTL → Assembly
                      │               │
              GIMPLE passes      RTL passes
              (tree-*.cc,        (combine, cse, fwprop,
               match.pd)          target passes, peephole2)
```
A general identity belongs in `match.pd` (`match-pd`) or `simplify-rtx.cc`
(`rtl-canonical-forms`), for every target. Something only one target can do belongs in
that backend: a pattern, a split, a `define_peephole2`, a target pass, or a target hook.
A target-independent change then follows `AGENTS.md` "Target Routing" step 3.

## define_peephole2
```
(define_peephole2
  [(set (match_operand:MODE 0 ...)
        (match_operand:MODE 1 ...))
   (set (match_operand:MODE 2 ...)
        (match_operand:MODE 3 ...))]
  "<condition>"
  [(set (match_dup 2)
        ...)]
  {
    /* Optional C code to set up operands or test profitability. */
  })
```
- Runs after register allocation: operands are hard registers.
- A new temporary is requested with `match_scratch` in the input; it is granted only if a
  hard register is free there.
- Must not increase code size unless a profile or cost check allows it.

## A target-specific pass
1. Pass class in a `.cc` file of the backend; `make_pass_<name>` declared in `<cpu>-protos.h`.
2. Registered in the backend's `<cpu>-passes.def` (`INSERT_PASS_BEFORE` /
   `INSERT_PASS_AFTER`), which `t-<cpu>` adds to `PASSES_EXTRA`. Anchor points: `gcc/passes.def`.
3. A new source file: its object in `extra_objs` for the target in `gcc/config.gcc`, and a
   build rule in `t-<cpu>`.
4. `gate ()` checks the `TARGET_*` flag so the pass runs only when the feature is on.

## Evaluating a missed optimization
1. Reproduce with the exact target options.
2. `-fdump-rtl-combine-details`: what combine tried (`Failed to match this instruction`)
   and the cost decision (`gcc-debugging`).
3. `-fdump-rtl-peephole2`: which peepholes matched.
4. `-dp`: which pattern emitted each instruction.
5. Combine did not fold: does the RTL shape match an existing pattern? If not, add a
   pattern (`rtl-patterns`) in the canonical form (`rtl-canonical-forms`).
6. A cost rejected it: the target's cost skill.

## Profitability
- Measure on the target's hardware with a representative workload (SPEC CPU or one the
  user names); positive and negative cases. Record results in the task workspace, not the patch.
- Do not regress a common case to improve a rare one. Never invent numbers: "not measured".

## Correctness
- Correct for every affected mode, both endiannesses where the target has both, every word size.
- FP: `HONOR_NANS`, `HONOR_SIGNED_ZEROS`, `flag_trapping_math`, `flag_rounding_math`.
- A test that fails without the optimization and passes with it.
- `-fcompare-debug`: debug insns never change a decision or a count (`NONDEBUG_INSN_P`);
  never let iteration order of a pointer-keyed hash table decide output.
- After rewriting an insn: `df_insn_rescan`, and drop or fix stale `REG_EQUAL`/`REG_EQUIV` notes.
- Deleting or splitting an insn that can trap or has `REG_EH_REGION`: update the CFG
  (`delete_insn_and_edges`, `purge_dead_edges`).
- A tentative change that fails is undone (`validate_change` group with `cancel_changes`).
- Walks over def chains bound their depth or track visited nodes.
- GIMPLE: a general identity goes in `match.pd`; range checks use Ranger (`range_of_expr`,
  `range_of_stmt`); `is_gimple_debug` never changes a decision, UID or SSA version.

## Relevant Source Files
- `gcc/combine.cc` — how combine merges insns (what a pattern must match)
- `gcc/passes.def` — pass pipeline and anchor points; `gcc/doc/passes.texi` — pass descriptions
- `gcc/match.pd`, `gcc/simplify-rtx.cc` — target-independent simplifications
- The backend's passes, `<cpu>-passes.def`, `.md` peepholes: the target's skill

## Expected Output
- New or modified pattern, peephole or pass; a correctness test (execution preferred).
- Benchmark results in the task workspace; documentation if a new option or parameter is added.

## Pitfalls
- Peepholes that increase code size unconditionally.
- Correct for one endianness but not the other; missing NaN/Inf handling.
- A pass that runs when its `TARGET_*` flag is off.
- A new pattern that stops combine from matching a better fold.
- Not benchmarking the common case: a micro-optimization that slows typical code.
