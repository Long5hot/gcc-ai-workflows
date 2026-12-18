---
name: match-pd
description: Write or debug GIMPLE/GENERIC simplifications in gcc/match.pd (syntax, flags, predicates, testing).
---
# Skill: match-pd

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/middle-end.md`, `.ai/reference/sashiko-gcc/notes/match-fold.md`.

Reference: `gcc/doc/match-and-simplify.texi`. `gcc/match.pd` → `genmatch` →
`gimple-match-*.cc`, `generic-match-*.cc`. Target-independent: test ≥2 architectures.

## Syntax
```
(simplify
 (bit_and:c (bit_not @0) @1)        ; match
 (if (INTEGRAL_TYPE_P (type))       ; optional C condition; `type` = result type
  (bit_xor @0 @1)))                 ; replacement
```
| Syntax | Meaning |
|--------|---------|
| `@0` `@name` | capture; same capture twice = equal operands |
| `@@0` | match by value (through conversions) |
| `pred@0` | operand must satisfy predicate (`integer_zerop`, `INTEGER_CST`) |
| `:c` | also match commuted |
| `:s` | fail if marked expr has >1 use and result is not a single op |
| `op!` (result) | apply only if this result expr folds to a simple operand |
| `cond^` | also match PHI |
| `convert?` `convert1?` `convert2?` | optional conversion |
| `{ C expr }` | C code yielding a tree that is a valid GIMPLE operand (e.g. a constant), not an expression |
| `(for op (plus minus) ...)` | repeat per operator; lists iterate in parallel |
| `(define_operator_list N a b)` | named operator list |
| `(switch (if c1 r1) (if c2 r2) default)` | chained conditions |
| `(with { tree t = ...; } ...)` | C locals; `(convert:t @0)` sets result type |
| `(match (name @0) pattern)` | define predicate, usable as `gimple_name` |
| `#if GIMPLE` / `#if GENERIC` | restrict IR |

Constants are already canonicalized to operand 2 before matching.

## Workflow
1. `grep -n` match.pd for the operator; extend a nearby pattern or `for` list.
2. Rebuild: `make -C gcc` in the build dir.
3. Confirm it fires: `-fdump-tree-all-folding`, search `Applying pattern match.pd:<line>`.
4. Test in `gcc/testsuite/gcc.dg/` with `scan-tree-dump "optimized"`; add a target test if codegen matters.

## Pitfalls
- A general identity goes in `match.pd`, not as an ad-hoc fold in `fold-const.cc` or a pass-local folder.
- Range conditions use the Ranger interfaces (`range_of_expr`, `range_of_stmt`, `gimple_match_range_of_expr`), not legacy global range queries.
- Missing `:s` duplicates work when the inner expr has other uses.
- Missing `:c` on a commutative operator with asymmetric operands misses the swapped form.
- Check `TYPE_OVERFLOW_*`, `HONOR_NANS`, saturating/fixed-point types before arithmetic rewrites.
- `#if GIMPLE` / `#if GENERIC`, never `#ifdef`: genmatch defines both, to 0 or 1.
- An outer `(if (c) ...)` covers only up to its matching `)`; later patterns are not guarded and no warning is given.
- A `#define` inside `(with { ... })` stays defined for later patterns unless `#undef`'d.
- A new rule must not undo an existing canonicalization in `match.pd` or `fold-const.cc` (infinite folding, compile-time hog).
- Constants of possibly different precision: compare with `wi::to_widest`, not `wi::to_wide`.
- Vector lane counts: `.is_constant ()` before `.to_constant ()`.
- A new `negate` or reassociation of signed values: do it in `unsigned_type_for (type)` and convert back.
- Division and modulo rules: check the divisor is not zero; guard `INT_MIN / -1`.
- `real_zerop`/`real_onep` also match `VECTOR_CST`/`COMPLEX_CST`; check `TREE_CODE == REAL_CST` before `TREE_REAL_CST`.
- Boolean types can have precision > 1 (vector masks); `~x` is a negation only when `TYPE_PRECISION == 1 && TYPE_UNSIGNED`.
