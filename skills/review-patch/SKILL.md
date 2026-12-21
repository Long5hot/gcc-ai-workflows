---
name: review-patch
description: Review a GCC patch for any target or the middle-end - scope and routing, siblings and callers, RTL/IR correctness, guards, tests, docs, severity-ranked report. Target checklists live in <cpu>-review-patch.
---
# Skill: review-patch

Target-independent method. Load the `sashiko-review` skill too: its seven lenses,
severity scale and proof rules apply to every review. For each target the patch touches or
reaches (`AGENTS.md`, "Target Routing"), load its checklist (rs6000 → `rs6000-review-patch`).

## Purpose
Review a GCC patch for correctness, completeness, regression risk and submission readiness.

## When to Use
- Reviewing a patch before posting to gcc-patches@gcc.gnu.org
- Evaluating a patch received for comment
- Self-reviewing before committing

---

## Instructions

### 1. Understand the patch scope and route it
- Read the patch header and commit message.
- Identify which files are modified; use `repo-map.md` (and the target's `<cpu>-target`
  file map) for the role of each.
- Route it: which targets does it touch, and which can a target-independent part reach?
  Review the middle-end part first, then each target ("Target Routing" step 3).
- Read the Sashiko notes `.ai/reference/sashiko-gcc/INDEX.md` maps each modified file to.

### 2. Read the affected functions
- Use `FindSymbol` to locate changed functions. Read their full bodies.
- Also read unmodified code when a check needs it: sibling patterns, builtins and overloads
  in the same file (symmetry), and every caller of a changed function (`git grep`) before
  claiming a value can or cannot occur. Read nothing else.

### 3. Correctness checks

**Predicates** (`rtl-patterns`):
- Every `match_operand` and `match_operator` uses the right predicate, checked against the
  backend's `predicates.md`.
- Predicates are not too broad (accept invalid RTL) or too narrow (reject valid RTL).

**Constraints:**
- Constraints match the predicate's intent (the backend's `constraints.md`).
- Alternatives are consistent: no alternative is always worse than another in a way that
  causes reloads.

**RTL correctness:**
- Modes consistent across all operands.
- Each new `UNSPEC_*` name is added to a `define_c_enum "unspec"` list and is not already
  used (`grep -n UNSPEC_<NAME> gcc/config/<cpu>/*.md`).
- `define_expand` patterns set up RTL correctly before `emit_insn`.
- Scratch registers declared with the right constraints.
- Every hard register the emitted instructions write is set or clobbered (carry, flags,
  condition registers; the target's list: its checklist).
- Earlyclobber `=&` on an output written before all inputs are read.
- A split or expander that calls `gen_reg_rtx` cannot run after reload, or checks `can_create_pseudo_p ()`.
- Pattern names `addv<mode>3`, `subv<mode>3`, `usubv<mode>3`, `mulv<mode>3`, `negv<mode>2` only for patterns that trap on overflow.
- Vector lane numbers and `SUBREG` byte offsets right for each endianness the target has.

**Target-independent code:** right for every target it reaches (`match-pd` "every
target", `rtl-canonical-forms`); target hooks instead of `#ifdef` (`target-hooks`);
`poly_int` predicates, not `.to_constant ()`.

**Symmetry (missed siblings are introduced bugs):**
- Every mode of the iterator, both comparison directions, signed and unsigned, each
  endianness and word size of the target, and sibling patterns or builtins doing the same job.

**Register allocation impact** (`register-allocation`):
- New hard-register constraints that could increase spill pressure.
- Register classes referenced match the backend's definitions.

**TARGET guard:**
- Every ISA-specific pattern is guarded by a `TARGET_*` flag in its condition, or by the
  per-alternative attribute, at the ISA level of every instruction it emits; the flag is the
  right one (the target's `.opt` file and CPU tables).

**Builtins:** the definition matches the modes of the pattern it names; overloads and
documentation are complete (the target's builtin skill).

### 4. Optimization impact
- Patterns that feed existing optimizations.
- Peephole interactions.
- Combine interactions: the operands and RTL shape must match what combine generates.

### 5. Bootstrap risk
- Any patch needs a full bootstrap and regression test before submission, as the final
  check on the final code (`AGENTS.md`, "Finishing Order"); an incremental build is only a
  first check. A bootstrap result from an earlier version of the patch does not count. Core backend files (`<cpu>.cc`, `<cpu>.h`, the main `.md`)
  and middle-end files affect every compilation.
- Flag changes to fundamental data structures or enum values.

### 6. Test coverage (`dejagnu`)
- At least one new test, in the directory "Target Routing" step 4 gives.
- `dg-require-effective-target` if ISA-specific.
- A `scan-assembler`, dump scan or execution check; `dg-do compile` with no scan is
  insufficient for new codegen paths.
- The test exercises the new code path (the expected instruction appears).
- The test fails without the fix; diagnostic directives sit on the reported line; size- or
  endian-dependent results have a selector; a PR test starts with `/* PR <component>/N */`.
- Review the test's directives, not its code: odd or invalid code in a test is deliberate.
- A scan count you derive from the diff is a prediction; say so.

### 7. Documentation (`documentation`)
- `extend.texi` updated for new builtins; `invoke.texi` for new options.
- Documentation matches the implementation exactly (types, argument order, restrictions).

---

## Relevant Source Files
- The changed files, and the backend's `predicates.md`, `constraints.md`, `<cpu>.h`,
  `.opt` and builtin files (the target's checklist names them).
- `gcc/doc/md.texi` (patterns, standard names), `gcc/doc/extend.texi`, `gcc/doc/invoke.texi`.

---

## Expected Output

A structured review with sections:
1. **Summary** — what the patch does
2. **Correctness** — issues found (predicates, constraints, modes, guards, targets reached)
3. **Register allocation** — impact assessment
4. **Optimization** — impact assessment
5. **Tests** — coverage assessment, gaps
6. **Documentation** — completeness
7. **Bootstrap risk** — low / medium / high with rationale
8. **Verdict** — OK / Needs changes / Not OK

Each issue carries a Sashiko severity (`Critical`/`High`/`Medium`/`Low`, see `sashiko-review`),
its trigger (RTL shape, mode, target options, endianness, word size) and a suggested fix.
For a reply on gcc-patches, use the plain-text inline format in `sashiko-review` instead.
Every dismissed concern cites the code that rules it out.

---

## Common Pitfalls
- Reviewing a middle-end change against one target only.
- Forgetting to guard a pattern with its `TARGET_*` flag.
- A constraint that permits more register classes than the predicate allows.
- A `define_expand` that emits patterns no `define_insn` recognizes.
- A test that compiles but does not scan for the expected output.
- Builtin prototype types that do not match the named pattern's modes.
- Dismissing a concern as "harmless", "a safe fallback" or "callers never do that" without code proof.
- Reporting style or whitespace as a finding.
