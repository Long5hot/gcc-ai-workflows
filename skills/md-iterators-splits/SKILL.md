---
name: md-iterators-splits
description: Machine-description iterators, attributes and define_insn_and_split in any backend; one pattern covering many modes/codes, splitting before/after reload. Target iterator names and ISA attributes live in <cpu>-md-iterators.
---
# Skill: md-iterators-splits

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/rtl-backend.md`.

Reference: `gcc/doc/md.texi` nodes "Iterators", "Insn Splitting", "Insn Attributes".
Target-independent method; the backend's own iterators and attributes are in its skill
(rs6000 → `rs6000-md-iterators`). Reuse existing iterators; list them with
`grep -n 'define_\(mode\|code\|int\)_\(iterator\|attr\)' gcc/config/<cpu>/*.md`.

## Iterators
```
(define_mode_iterator SDI [SI (DI "TARGET_64BIT")])   ; per-mode condition (name and flag are examples)
(define_mode_attr sfx [(SI "w") (DI "d")])
(define_code_iterator any_extend [sign_extend zero_extend])
(define_int_iterator  UNSPEC_X [UNSPEC_A UNSPEC_B])
```
- In patterns: `:SDI` mode, `<MODE>` upper, `<mode>` lower, `<sfx>` attr, `<SDI:mode>` to disambiguate.
- Name starting `@` (`"@foo<mode>"`) also generates `gen_foo (mode, ...)`.
- Name starting `*` is unnamed: no `gen_` function.
- A pattern name built from iterators (`"<code><mode>3"`) is a standard name for each
  expansion: grep for the RTL code, not only the literal name (`match-pd`, "every target").

## define_insn_and_split
```
(define_insn_and_split "*name"
  [<pattern>]
  "<insn condition>"
  "#"                              ; "#" = must split
  "&& reload_completed"            ; leading && = insn condition AND this
  [<new insns>]
  { <prep C>; }                    ; optional; DONE / FAIL allowed
  [(set_attr "type" "...") (set_attr "length" "8")])
```
- `"&& 1"` splits as early as possible; `reload_completed` if hard regs are needed.
- A split body that calls `gen_reg_rtx` must not run after reload: check `can_create_pseudo_p ()`,
  or take the temporary from a `match_scratch` operand (`if (GET_CODE (operands[N]) == SCRATCH)`).
- The split output preserves every clobber of the input pattern that its instructions still write.
- `length` is in bytes, for the unsplit insn; how many bytes an instruction takes is the target's.

## Attributes
- `type`: scheduling class; copy from a similar insn.
- `length`: bytes; drives branch shortening and, on some targets, costs.
- Per-alternative enabling (`enabled` attribute, often through a target `isa`/`arch`
  attribute): one value per alternative. Each target defines its own values.
- Whole-pattern gate stays in the condition string (`TARGET_...`).

## Pitfalls
- A conditional iterator mode ANDs with the pattern condition; do not repeat it.
- Every split output must match some `define_insn`.
- `.md` edits regenerate `insn-*.cc`; rebuild with `make -C <build>/gcc`.
- A fix in an iterated pattern must hold for every mode the iterator produces; a change to one pattern must be checked against siblings using the same iterator.
- The per-alternative gate must cover the ISA of every instruction an alternative emits, including after splitting.
