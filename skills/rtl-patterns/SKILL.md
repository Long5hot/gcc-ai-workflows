---
name: rtl-patterns
description: Write or debug define_insn/define_expand patterns in any backend (anatomy, predicates vs. constraints, conditions, side effects, standard names, recognition failures). Target specifics live in <cpu>-rtl-patterns.
---
# Skill: rtl-patterns

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/rtl-backend.md`, `.ai/reference/sashiko-gcc/maintainers/general.md`.

Target-independent method. The target's predicates, constraints, registers and UNSPEC
lists are in its skill: rs6000 → `rs6000-rtl-patterns`. Other targets: read the backend's
`predicates.md`, `constraints.md` and its Sashiko code note (`AGENTS.md`, "Target Routing").
Reference: `gcc/doc/md.texi`.

## Pattern Anatomy

### define_insn
```
(define_insn "<name>"
  [(set (match_operand:<MODE> 0 "<predicate>" "<output-constraint>")
        (unspec:<MODE>
          [(match_operand:<MODE> 1 "<predicate>" "<input-constraint>")
           (match_operand:<MODE> 2 "<predicate>" "<input-constraint>")]
          UNSPEC_<NAME>))]
  "<condition>"
  "<template>"
  [<attributes>])
```

- **name**: used by `gen_<name>()` in C code; unique across the backend's `.md` files. A
  standard name (`gcc/doc/md.texi`, "Standard Names") is what optabs and the middle-end
  call; any other name is internal. `*name` has no `gen_` function.
- **predicate**: which RTL forms the operand may have (`predicates.md`).
- **constraint**: which registers or memory the allocator may use (`constraints.md`). The
  output constraint starts with `=` (or `+` for read-write).
- **condition**: C expression; ISA-specific patterns use the target's `TARGET_*` flags.
- **template**: assembler text with `%0`, `%1`, ...; operand modifiers (`%x0`, ...) are
  defined per target, by the `TARGET_PRINT_OPERAND` hook or the older `PRINT_OPERAND`
  macro.
- **UNSPEC**: a name from a `define_c_enum "unspec"` list in the backend.

### define_expand
```
(define_expand "<name>"
  [(set (match_operand:<MODE> 0 "<predicate>")
        ...)]
  "<condition>"
{
  /* C code to emit RTL. */
  emit_insn (gen_<underlying_insn> (operands[0], operands[1]));
  DONE;
})
```

- Use `define_expand` when the operation cannot be expressed as a single RTL template.
- Constraints are not used in `define_expand`; omit them.
- End the C body with `DONE;` when it emitted all the RTL itself. Without `DONE`, the RTL template is emitted after the C code runs. `FAIL` is valid only where the caller can try another strategy; `gcc/doc/md.texi` documents it for binary and bit-field operations, so check the standard name's documentation before using it.
- All emitted patterns must match a `define_insn`.

---

## Writing a new define_insn

1. **Find a similar pattern** in the same backend and use it as a template.
2. **Predicate:** reuse one from `predicates.md`; add a new one only when none fits.
3. **Constraint:** existing letters from `constraints.md`; predicate and constraint must
   accept the same operands.
4. **Condition:** the most specific `TARGET_*` flag. Never `""` for an ISA-specific pattern.
5. **UNSPEC:** `grep -n UNSPEC_xxx gcc/config/<cpu>/*.md`; a new one goes in the
   `define_c_enum "unspec"` list of the file that uses it.
6. **Modes:** every operand's mode is consistent. Mismatches give `unrecognizable insn` or wrong code.
7. **Side effects:** set or clobber every hard register the template writes (carry, flags,
   condition registers, link register). A missing clobber is wrong-code.
8. **Earlyclobber:** a multi-instruction template that writes an output before it has read
   every input marks the output `=&`.
9. **Name:** `addv<mode>3`, `subv<mode>3`, `usubv<mode>3`, `mulv<mode>3`, `negv<mode>2` are
   standard names for overflow-trapping arithmetic (`-ftrapv`). Do not use them for
   non-trapping patterns.

## Writing a new define_expand

Use one when the operation needs several instructions, new pseudos (`gen_reg_rtx`), a
mode conversion, or operand preparation (`force_reg`). The expander's name is what optabs
call.
- `gen_reg_rtx` only while `can_create_pseudo_p ()`; an expander that can be called after reload must check it.
- Build RTL with `simplify_gen_*` or in canonical order (`rtl-canonical-forms`); do not modify an operand `rtx` in place, since it may be shared.
- Vector lane numbers and byte offsets depend on endianness (`BYTES_BIG_ENDIAN`); handle both where the target supports both.

## Debugging recognition failures

1. **Condition:** is the `TARGET_*` flag true for the options used?
2. **Predicate:** does the operand pass it?
3. **Constraint:** is the assigned register in the right class?
4. `-fdump-rtl-all` to see the RTL at each pass (`gcc-debugging`).
5. `-dp` annotates the assembly with the pattern name used.

## Expected Output
- New or modified `define_insn` / `define_expand` in the right `.md` file.
- New predicate (only if needed) and `UNSPEC_*` name in the backend's lists.

## Common Pitfalls
- Reusing an existing `UNSPEC_*` name for a different operation.
- A non-canonical RTL shape (`rtl-canonical-forms`): combine never produces it.
- Mode mismatch between `define_expand` operands and the `define_insn` it emits.
- `""` condition on an ISA-specific pattern.
- Forgetting `=` on the output constraint.
- A predicate that accepts memory when the pattern does not handle it.
- Not rebuilding after pattern changes (`make -C <build>/gcc` regenerates the `insn-*.cc` files).
- Missing hard-register clobber or earlyclobber (both wrong-code, Critical in `sashiko-review`).
- Fixing one mode or one endianness and not the siblings of the same iterator or file.
- A condition that checks a lower ISA than an instruction the template emits.
