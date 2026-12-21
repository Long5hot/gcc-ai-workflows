---
name: option-files
description: Add or change a target -m option or other .opt record in any backend (.opt record syntax, invoke.texi entry, opt.urls regeneration). Target masks and option tables live in <cpu>-option-files.
---
# Skill: option-files

Reference: `gcc/doc/options.texi`. A target's options: `gcc/config/<cpu>/<cpu>.opt`.
Target specifics (mask variables, CPU tables): its skill (rs6000 → `rs6000-option-files`).

## Record = 3 parts, blank line between records
```
mfoo
Target Mask(FOO) Var(<cpu>_isa_flags)
Generate (do not generate) foo instructions.
```
`Mask(FOO)` generates `OPTION_MASK_FOO` and `TARGET_FOO` (with `Var`, in that variable;
without it, in `target_flags`). The variable name is the target's.

| Property | Meaning |
|----------|---------|
| `Target` | target option (always for `-m`) |
| `Mask(N)` / `InverseMask(N)` | flag bit in `Var`, or `target_flags` |
| `Var(v)` `Init(n)` | backing variable and default |
| `Save` | saved/restored in `cl_target_option` |
| `Joined` / `Separate` / `JoinedOrMissing` | takes argument: `-mfoo=x` / `-mfoo x` |
| `RejectNegative` | no `-mno-` form |
| `Negative(other)` | this option turns off `other` |
| `Enum(name)` | argument from an `Enum`/`EnumValue` record set |
| `UInteger` `IntegerRange(a,b)` | numeric argument |
| `Undocumented` | deliberately undocumented; hidden from `--help` |
| `WarnRemoved` / `Ignore` | removed option, warns on use / option is ignored |
| `Alias(opt)` | synonym |
| `Condition(c)` | accepted only if preprocessor condition `c` is true |

## Checklist for a new option
1. Record in `<cpu>.opt`, modelled on a neighbour.
2. Whatever else the target needs so CPU selection and the `target` attribute/pragma
   handle it: the target's skill.
3. `gcc/doc/invoke.texi`, the target's options node, and the option summary list
   (`documentation` skill). `@opindex` lines go BEFORE `@item`.
4. Regenerate `<cpu>.opt.urls`: `make -C <build>/gcc regenerate-opt-urls` (needs the HTML
   docs built); commit it.
5. Rebuild: `make -C <build>/gcc` (`options.h` regenerates; most objects recompile).

Naming and wording rules: `gcc/doc/ux.texi` "Guidelines for Options".
