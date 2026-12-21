---
name: rtl-pass-order
description: Actual RTL pass order and -fdump-rtl names; use to pick the pass an optimization belongs in and the dump to read.
---
# Skill: rtl-pass-order

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/notes/rtl-optimization.md` (per-pass contracts and pitfalls).

Source of truth: `gcc/passes.def` (order), `gcc/doc/passes.texi` (descriptions).
Dump flag = `-fdump-rtl-<name>`; file = `<file>.<NNN>r.<name>` (`<file>` = the compiled source file's name).

## Order (dump names, main passes only)
```
expand → vregs → subreg1 → [swaps] → cse1 → fwprop1 → cprop → ce1 → cse2
→ dse1 → fwprop2 → combine → late_combine → ce2 → split1 → sched1
→ ira → reload → postreload → late_combine → split2 → ree
→ pro_and_epilogue → dse2 → peephole2 → ce3 → cprop_hardreg
→ [pcrel_opt] → sched2 → final
```
`[...]` = target passes, inserted from the backend's `gcc/config/<cpu>/<cpu>-passes.def`
(the ones shown are rs6000's; other targets insert their own or none). `-fdump-passes`
prints the real list for the options used.
Repeated passes take a numeric suffix in the dump name: `cprop1`, `late_combine1`, `late_combine2`.

## Facts
- `simplify-rtx.cc` is a library, not a pass; combine, cse, fwprop call it.
- LRA runs as pass `reload`: dump is `-fdump-rtl-reload`. There is no `-fdump-rtl-lra`.
- Most targets use IRA + LRA; a few still use the old reload (`TARGET_LRA_P`). `reload_completed` and `TARGET_SECONDARY_RELOAD` are live with LRA too (`register-allocation` skill).
- `define_split` runs in `split1`..`split5` and inside combine; `define_peephole2` only in `peephole2` (hard regs; `match_scratch` allowed).
- Pseudos before `ira`; hard registers after `reload`.

## Which dump
| Question | Flag |
|----------|------|
| What RTL did expand make | `-fdump-rtl-expand` |
| Why did combine not merge | `-fdump-rtl-combine-all` (`Failed to match`) |
| Spills / reloads | `-fdump-rtl-ira -fdump-rtl-reload`, `-fira-verbose=5` |
| Which pattern emitted an insn | `-dp` (pattern name in asm comment) |
| Final RTL | `-fdump-rtl-final` |
| Everything | `-fdump-rtl-all` (large; avoid) |
