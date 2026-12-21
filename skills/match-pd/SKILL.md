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
2. Rebuild: `make -C <build>/gcc`.
3. Confirm it fires: `-fdump-tree-all-folding`, search `Applying pattern match.pd:<line>`.
4. Test in `gcc/testsuite/gcc.dg/` with `scan-tree-dump "optimized"`; add a target test if codegen matters.

## When the change reaches an expander (every target)

A rule that creates, removes or reshapes a form that is expanded through a named pattern
changes code generation on every target, through each target's own `.md` patterns. Examples:
an internal function such as `.SAT_ADD` or `IFN_AVG_FLOOR`, or a tree code with an optab
such as `ROTATE` → `rotl<m>3` or `POPCOUNT` → `popcount<m>2`. Before writing it:

1. **Name the optab.** `gcc/internal-fn.def` maps the internal function to its optab
   (`DEF_INTERNAL_SIGNED_OPTAB_FN (SAT_ADD, ..., ssadd, usadd, binary)`); `gcc/optabs.def`
   gives the pattern name (`OPTAB_NL(usadd_optab, "usadd$a3", ...)`, `$a` = mode).
   `gcc/doc/md.texi`, node "Standard Names", says what the pattern must do and whether it
   may `FAIL`.
2. **Find it in every backend**, not only the one you work on. Pattern names are often built by
   iterators (aarch64 has `"<su_optab>s<addsub><mode>3"`, not `"usadd<mode>3"`), so one grep
   is not enough:
   ```sh
   git grep -nE 'define_(expand|insn)[^"]*"[^"]*usadd' -- 'gcc/config/*.md' 'gcc/config/*/*.md'  # literal names
   git grep -n 'us_plus' -- 'gcc/config/*.md' 'gcc/config/*/*.md'     # the RTL code, finds iterator-built names
   grep -n 'HAVE_usadd' <build>/gcc/insn-flags.h                       # exact, for a target you have a build of
   ```
   The `us_plus` grep is a superset (it also finds unnamed `*` patterns and builtin-only
   names, such as rs6000's `altivec_vaddu<VI_char>s`); keep the ones whose expanded name is
   the optab's. Record in `TASK.md` which targets have it, for which modes (scalar, vector), and under
   which condition (`TARGET_*` ISA flags).
3. **Read each expander.** Does it implement exactly what the new form promises: modes,
   signedness, operand order, saturating vs. wrapping, NaN and signed-zero behaviour? Can it
   `FAIL`, and is the fallback correct and no slower? A target whose expander differs from
   the documented semantics is a bug to report, not a reason to special-case the rule.
4. **Guard the rule** on the target being able to expand it, unless the generic expansion
   is no worse: `direct_internal_fn_supported_p (IFN_..., type, OPTIMIZE_FOR_BOTH)` for
   internal functions, `target_supports_op_p (type, CODE, optab_vector)` or
   `optab_handler (..._optab, TYPE_MODE (type)) != CODE_FOR_nothing` for codes (examples
   exist in `match.pd`). A target without the pattern must not get worse code.
5. **Check it works** (Host Gate for every compile):
   - The rule fires: `-fdump-tree-<pass>-folding` shows `Applying pattern match.pd:<line>`,
     and the new form is in `-fdump-tree-optimized`.
   - It expands to each listed target's pattern: `-fdump-rtl-expand`, then the assembly,
     with and without the ISA option that provides the pattern. For a target with skills,
     use its `<cpu>-target` skill for the options (`AGENTS.md`, "Target Routing" step 3).
   - Cover at least one target that has the pattern and one that does not. Targets other
     than the host's need cross compilers: ask the user, or list the commands and say in the
     patch mail which targets were checked.
   - Tests: a target-independent test in `gcc.dg/` guarded by effective targets
     (`target-supports.exp`, e.g. the `vect_*` keywords) or `{ target { ... } }` selectors,
     plus a `gcc.target/<dir>/` assembler test when one target's code generation is the point.
     Regression-test (`make check-gcc`) with and without the patch on each target you can.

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
