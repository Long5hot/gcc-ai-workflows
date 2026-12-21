---
name: target-hooks
description: Find, implement, add or document a target hook/macro in any backend (target.def, tm.texi.in, generated tm.texi; a backend's #undef/#define TARGET_X).
---
# Skill: target-hooks

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/general.md`.

## Where things live
| What | File |
|------|------|
| Hook declaration + doc string | `gcc/target.def` (`DEFHOOK (name, "doc", ret, (args), default)`) |
| Default implementation | `gcc/targhooks.cc` |
| A target's implementation | `gcc/config/<cpu>/<cpu>.cc`: `#undef TARGET_X` / `#define TARGET_X <cpu>_x` |
| Old-style macros | `gcc/config/<cpu>/<cpu>.h`; documented by hand in `gcc/doc/tm.texi.in` |
| Doc placement | `gcc/doc/tm.texi.in`: one `@hook TARGET_X` line |
| `gcc/doc/tm.texi` | GENERATED. Never edit by hand. |

## Read a hook's contract (do not load tm.texi: 13k lines)
```sh
grep -n 'deftypefn.*TARGET_X\b' gcc/doc/tm.texi     # then read only that block
grep -n 'TARGET_X$' -A3 gcc/config/<cpu>/<cpu>.cc        # one target
grep -rn 'define TARGET_X\b' gcc/config/                # every target that overrides it
```

## Add or change a hook
1. Edit `DEFHOOK` in `target.def` (doc string is Texinfo, lines end `\n\`).
2. New hook: add `@hook TARGET_X` in `tm.texi.in`; add default in `targhooks.cc`/`.h`.
3. Build. It stops with "copy it to .../doc/tm.texi": run
   `cp <build>/gcc/tm.texi <src>/gcc/doc/tm.texi`, rebuild.
4. Commit `target.def`, `tm.texi.in`, `tm.texi` together; ChangeLog entry for `doc/tm.texi` is `Regenerate.`

## Pitfalls
- Hand-editing `tm.texi` is caught by the build ("You should edit tm.texi.in").
- A middle-end hook change affects every target that overrides the hook or relies on the
  default: list them (`grep -rn 'define TARGET_X\b' gcc/config/`) and test ≥2 architectures
  (`AGENTS.md`, "Target Routing" step 3).
- Generic middle-end or front-end code queries a target hook (`targetm.*`); do not add a new `#ifdef TARGET_*` block there.
