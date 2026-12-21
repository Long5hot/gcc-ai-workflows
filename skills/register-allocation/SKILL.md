---
name: register-allocation
description: Debug IRA/LRA problems in any backend - spills, "insn does not satisfy its constraints", register classes, move costs, secondary reloads. Target register classes live in <cpu>-register-allocation.
---
# Skill: register-allocation

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/rtl-backend.md`, `.ai/reference/sashiko-gcc/notes/rtl-optimization.md` (IRA, `regcprop.cc` and `recog.cc` contracts).

Target-independent method. The target's register classes, constraints and move costs are
in its skill (rs6000 → `rs6000-register-allocation`).

## When to Use
- Spill code, "insn does not satisfy its constraints", "unable to find a register to spill"
- Hard-register conflicts
- Allocation costs for a register class
- A pattern that stops matching after allocation

## Pipeline

```
RTL after instruction selection
        │
       IRA  (gcc/ira.cc) — global allocator using allocation regions
        │
  LRA or reload — local constraint satisfaction; pass and dump name: reload
        │
 RTL with hard registers
```

`do_reload` in `gcc/ira.cc` runs `lra ()` or the old `reload ()` according to
`targetm.lra_p ()`. The default is LRA; a few backends still override `TARGET_LRA_P`
(`grep -rln TARGET_LRA_P gcc/config/`). Check which one the target uses before reading
`reload.cc`/`reload1.cc`.

"Reload" names that apply to LRA too:

| Name | What it is |
|------|------------|
| pass `reload`, `-fdump-rtl-reload` | the pass that runs LRA (or reload) |
| `reload_completed` | true after it; used in split conditions (`"&& reload_completed"`) |
| `lra_in_progress` | true while LRA runs |
| `TARGET_SECONDARY_RELOAD` | tells the allocator when a move needs a scratch or intermediate register |
| "a reload" | a copy the allocator inserts to satisfy a constraint |

## Investigating a spill
1. `-fdump-rtl-ira` and `-fdump-rtl-reload`.
2. Find pseudos assigned to memory.
3. Find the constraint that forced it.
4. Check whether the pseudo's live range crosses a hard-register requirement.

## "insn does not satisfy its constraints" / "unable to find a register to spill"
1. Find the insn in the dump.
2. Find the operand whose constraint cannot be met.
3. Check the constraint against the register class it should allow.
4. Check that the pattern has enough alternatives; a memory alternative often gives the
   allocator a way out.

## Hard-register constraints
Hard-register constraints (`{r3}`-style, `gcc/doc/md.texi`) narrow the choice. Use them
only where the ABI or encoding needs them; otherwise use a class. Where one is
unavoidable, a `clobber` or `use` keeps the register from being live across it.

## Costs
IRA costs come from `ira-costs.cc`, fed by `TARGET_REGISTER_MOVE_COST` and
`TARGET_MEMORY_MOVE_COST` (the target's implementation: its `<cpu>.cc`).

## LRA
- Constraint satisfaction: `gcc/lra-constraints.cc`; assignment: `gcc/lra-assigns.cc`.
- A reload creates a new pseudo and a copy; no valid class for it → ICE.

## Debug flags
| Flag | Purpose |
|------|---------|
| `-fdump-rtl-ira` | after IRA |
| `-fdump-rtl-reload` | after LRA/reload (there is no `-fdump-rtl-lra`) |
| `-fdump-rtl-all` | every RTL pass |
| `-fira-verbose=N` | IRA dump verbosity (default 5; N ≥ 10 writes to stderr) |
| `-flra-remat` / `-fno-lra-remat` | LRA rematerialization |

## Relevant Source Files
- `gcc/ira.cc` (top level, `do_reload`), `gcc/ira-costs.cc` (costs), `gcc/ira-color.cc` (coloring)
- `gcc/lra.cc` (top level), `gcc/lra-constraints.cc`, `gcc/lra-assigns.cc`
- The target's register classes (`<cpu>.h`), constraints (`constraints.md`), predicates
  (`predicates.md`) and move costs (`<cpu>.cc`): its `<cpu>-register-allocation` skill.

## Expected Output
- The constraint or class that causes the failure.
- Minimal fix: constraint, alternative, or cost; a test (compile test showing no spill, or execution test).

## Pitfalls
- One alternative only: forces a single class.
- Hard-register clobbers in call patterns must cover all ABI-clobbered registers.
- Changing a target's register class contents shifts the cost of every pattern using it; benchmark before committing.
