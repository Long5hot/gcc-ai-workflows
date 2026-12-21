---
name: documentation
description: Document a builtin (extend.texi), an option (invoke.texi) or a pattern/hook in GCC's Texinfo manuals, in the form the neighbouring entries use. Target nodes and builtin forms live in <cpu>-documentation.
---
# Skill: documentation

Both big files are huge (32k / 38k lines): grep for the node, read only nearby entries,
copy their form exactly. Target-specific nodes: the target's skill (rs6000 →
`rs6000-documentation`).

| File | Content |
|------|---------|
| `gcc/doc/extend.texi` | builtins, attributes, pragmas; target builtins grouped in per-target nodes |
| `gcc/doc/invoke.texi` | options; one node per target for `-m` options, plus the option summary list |
| `gcc/doc/md.texi` | constraints (per-target tables), standard pattern names |
| `gcc/doc/tm.texi` | target hooks: GENERATED, see `target-hooks` |
| `gcc/doc/sourcebuild.texi` | effective-target keywords and test directives |

## Builtin (extend.texi)
Find the node: `grep -n '^@node' gcc/doc/extend.texi | grep -i <target or topic>`.
```texinfo
@defbuiltin{{long long} __builtin_foo (void)}
@defbuiltinx{int __builtin_foo_32 (void)}
Description.  State the required ISA / option.
@enddefbuiltin
```
Multi-word return types go in an extra brace pair: `{{long long} name (args)}`.
One prototype per accepted type combination; it matches the implementation.

## Option (invoke.texi)
```texinfo
@opindex mfoo
@opindex mno-foo
@item -mfoo
@itemx -mno-foo
Generate (do not generate) foo instructions.  State the default and what it requires.
```
- `@opindex` lines go BEFORE `@item`; one per spelling, without the leading `-`.
- Valued option: `@item -mbar=@var{value}`; literal values in `@samp{}`; state the default.
- Add the option to the summary list too.
- The name equals the record name in the `.opt` file; then regenerate `.opt.urls` (`option-files`).

## Markup
`@code{}` code/types, `@var{}` metasyntactic names, `@option{}` options, `@samp{}` literal
values. Two spaces after a sentence-ending period.

## Consistency checklist
- [ ] Return and parameter types match the builtin's real signature.
- [ ] The required ISA or option is stated.
- [ ] The entry is under the right node, next to related entries.
- [ ] One `@opindex` per option spelling, before `@item`.
- [ ] The option name equals the `.opt` record name; the summary list is updated.
- [ ] Restrictions (endianness, word size, alignment) are documented.

## Check
- Build the manuals: `make -C <build>/gcc info`. Fix every warning in the touched region.
- Same patch as the implementation; ChangeLog: `* doc/extend.texi (<node name>): Document ...`.

## Relevant files
- `gcc/doc/extend.texi`, `gcc/doc/invoke.texi` — search, never read whole.
- The target's `.opt` file (option names) and builtin tables (names, signatures): its skill.

## Expected output
- `extend.texi` and/or `invoke.texi` updated in the right node, in the form of the adjacent entries.
- No new Texinfo warnings.

## Pitfalls
- `@opindex` after `@item` (old style; not used any more).
- Prototype types differing from the implementation.
- Entry placed under the wrong node.
- Restrictions (endianness, word size, alignment, required ISA) left out.
