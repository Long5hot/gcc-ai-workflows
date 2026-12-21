---
name: rs6000-documentation
description: rs6000-only documentation facts - PowerPC builtin nodes in extend.texi, vec_* overload form, the RS/6000 and PowerPC Options node, constraint table. Use with documentation.
---
# Skill: rs6000-documentation

Method: `documentation`. Entry point: `rs6000-target`.

| File | rs6000 place |
|------|--------------|
| `gcc/doc/extend.texi` | PowerPC builtins, grouped by ISA: `grep -n '^@node.*PowerPC' gcc/doc/extend.texi` (e.g. "PowerPC AltiVec Built-in Functions Available on ISA 3.1") |
| `gcc/doc/invoke.texi` | node "RS/6000 and PowerPC Options"; summary list: `grep -n '@emph{RS/6000 and PowerPC Options}' gcc/doc/invoke.texi` |
| `gcc/doc/md.texi` | constraint table "PowerPC and IBM RS6000" |

## `vec_*` overloads (extend.texi): prototype list, then prose
```texinfo
@smallexample
@exdent int vec_test_lsbb_all_ones (vector signed char);
@exdent int vec_test_lsbb_all_ones (vector unsigned char);
@exdent int vec_test_lsbb_all_ones (vector bool char);
@end smallexample
@findex vec_test_lsbb_all_ones

The builtin @code{vec_test_lsbb_all_ones} returns 1 if the least significant
bit in each byte is equal to 1.  It returns 0 otherwise.
```
`__builtin_*` functions use `@defbuiltin` (`documentation`). Prototypes match
`rs6000-overload.def` / `rs6000-builtins.def` (`rs6000-builtins`).

## Option example
```texinfo
@opindex mfoo
@opindex mno-foo
@item -mfoo
@itemx -mno-foo
Generate (do not generate) foo instructions.  The @option{-mfoo}
option requires that the option @option{-mcpu=power10} (or later)
is enabled.
```
The name equals the record name in `rs6000.opt` (`rs6000-option-files`).

## Relevant files
- `gcc/config/rs6000/rs6000.opt` — source of truth for option names.
- `gcc/config/rs6000/rs6000-builtins.def`, `rs6000-overload.def` — builtin names and signatures.

## Checklist
- [ ] The ISA requirement is stated (`-mcpu=power10`, `-mvsx`, ...).
- [ ] The entry is under the right ISA node, next to related entries.
- [ ] Restrictions (endianness, 64-bit only, alignment) are documented.

## Pitfalls
- Citing removed options (`-mpower8-vector`, `-mpower9-vector`, `-mpower10`); use `-mcpu=powerN`.
- Entry under the wrong ISA node.
