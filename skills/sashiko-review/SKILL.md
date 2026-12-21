---
name: sashiko-review
description: The GCC review standard of Sashiko, an LLM patch reviewer (bug classes, severity, seven lenses, proof rules, testsuite contract). Load BEFORE the first edit of any GCC code change and apply it while writing; then run its short final check. Also use to review someone else's patch.
---
# Skill: sashiko-review

Sashiko is an open-source LLM patch reviewer (`sashiko review --project gcc`). GCC
maintainers recommend addressing its findings before they comment on a patch. Apply its
rules while writing: code written to them
needs only the short final check, not a full review and rewrite.

Source: Sashiko `projects/gcc/prompts/` (`review-core.md`, `severity.md`,
`false-positive-guide.md`, `inline-template.md`, `maintainers/*.md`) and the stage
prompts in `src/workflows/gcc_patch_review.rs`. Backends have code notes `config-<cpu>`
where Sashiko built one (`INDEX.md`); without one, it applies the `general`, `rtl-backend`
and `testsuite` maintainer notes and the stage checklists below. Target-specific examples
and checks are in each target's skills (rs6000: `rs6000-target`).

Sashiko's GCC review procedure, maintainer notes and code notes are copied, unmodified, in
`.ai/reference/sashiko-gcc/`. `INDEX.md` there maps each GCC source path to its notes. It covers
the middle-end, front ends, libstdc++ and the backends.

This skill is an adaptation. Where it disagrees with the originals in
`.ai/reference/sashiko-gcc/`, the originals win (order of authority: `AGENTS.md`).

## While writing (before the first edit)
0. **Read the notes for the files you will change.** Look up each file's path in
   `.ai/reference/sashiko-gcc/INDEX.md`, then read the matching maintainer note and code note.
   Read only the sections about the functions you will touch. Code notes describe one trunk
   revision, so check a note against the source before relying on it, especially on a release branch.
1. **List the siblings in `TASK.md` "Implementation Plan" before editing.** These are every case the change
   must cover: modes of the iterator, comparison directions, signed and unsigned, each
   endianness and word size the target has, sibling patterns, builtins and overloads, and,
   for target-independent code, the targets it reaches (`AGENTS.md`, "Target Routing"). Find them with one
   `git grep`. Writing the list up front is cheaper than finding a missed sibling in review.
2. **Apply the rules for what you are about to write:**

| You are writing | Apply |
|-----------------|-------|
| `.md` pattern, split, peephole2 | lens 7; `rtl-patterns` steps 6-9; `md-iterators-splits` pitfalls; the target's `<cpu>-rtl-patterns` |
| C++ in a backend (`gcc/config/<cpu>/*.cc`) | lenses 3, 4, 5; lens 7 for diagnostics; the target's skills |
| target RTL pass, or code that rewrites or deletes insns | lens 6; `optimization` correctness list |
| `match.pd`, `simplify-rtx.cc`, `combine.cc` | lenses 5, 6; `match-pd` pitfalls and "every target"; other backends' patterns |
| GIMPLE pass that deletes blocks, edges or SSA names | lenses 3, 6; `procedure/review-core.md` sections "Guard Completeness and IR Deletion Safety" and "IR Teardown and Complemented Analysis" |
| any other file | its maintainer note and code note from `INDEX.md` |
| builtin or overload | lens 2 (every overload variant, each endianness); lens 7 |
| test | Testsuite contract |
| commit message | it matches the diff and says why |

3. **Record proofs as you go.** When the code relies on an invariant (an operand is a `REG`, every
   caller passes a constant, a mode is never `BLKmode`), add one line to `TASK.md` "Review Notes"
   naming the code that proves it (`file:function`). The final check reads that line instead of
   re-deriving it. If no code proves it, handle the case in the code.

## Final check (after writing; replaces a full self-review)
Read the diff once, and check only what writing cannot settle:
1. Every sibling on the list is handled. Run one `git grep` for siblings the list missed.
2. Every invariant the code relies on has a proof line. Check callers for any that lack one.
3. No new guard or bailout skips the cases the patch is meant to handle.
4. The test fails without the fix: its scan cannot match the old output.
5. The commit message claims nothing the diff does not do.

Run all seven lenses over every hunk only in these cases: target-independent files, a new pass, a diff you did
not write, or a final check that found a problem.

After the final check passes: create the patch, write the patch notes (`patch-notes`), and
only then run the bootstrap, last (`AGENTS.md`, "Finishing Order").

## What it reports
1. `wrong-code`: a transformation, split or pattern that changes what a valid program does.
2. ICE: `gcc_assert`/`gcc_unreachable`, RTL/tree check failure, `unrecognizable insn`,
   `insn does not satisfy its constraints`, NULL dereference, IR verifier failure.
3. `rejects-valid` / `accepts-invalid` (front ends, and backend front-end hooks such as builtin overload resolution).
4. `-fcompare-debug` divergence: debug insns/statements change a decision.
5. Compiler memory safety: GGC/`GTY`/PCH, `vec`/`hash_map` reallocation, leaks, host UB.
6. `compile-time-hog`: rewrite ping-pong, unbounded walks.

It does not report formatting, isolated grammar slips, or ChangeLog dates.

## Severity
| Level | Meaning | Examples (target examples: `<cpu>-target`) |
|-------|---------|-----------------|
| Critical | wrong-code, ABI break, runtime library (`libgcc`) corruption | missing clobber of a hard register an instruction writes (carry, flags); missing earlyclobber `=&`; wrong BE/LE lane or `SUBREG` byte offset; FP rewrite ignoring NaN/-0.0; calling-convention mismatch |
| High | ICE on valid code, rejects-valid, `-fcompare-debug`, host memory corruption, host UB, bootstrap break | unrecognizable insn from a split; `INTVAL` on a non-`CONST_INT`; pointer into a `vec` across `safe_push`; `1 << n` with `n >= 32` |
| Medium | ICE on invalid code, accepts-invalid or bogus warning, compile-time hog, host leak, other-target or `-Werror` build break | helper used only under `#ifdef` defined outside it; `BITMAP_ALLOC` without `BITMAP_FREE` on an early return |
| Low | no crash, no miscompile, no build break | wrong `location_t`; diagnostic quoting not `%qs`/`%<...%>`/`%qE`; dead code |

GCC trusts its input source (`SECURITY.txt`), so an ICE is a quality bug and wrong-code is the worst outcome.

## The seven lenses
Write by them. When reviewing (see "Final check" for when), run each one over every hunk,
use `git grep` to read siblings and callers, and do not stop at the first issue.

1. **Goal.** Right phase (expand, combine, split, peephole2, target pass, `match.pd`)?
   Does a new guard or bailout skip the very case the patch claims to handle?
   What does the design assume (LE only, 64-bit only, constant vector length,
   one predecessor, constant operand) that some valid input or target option breaks?
2. **Implementation and symmetry.** The code does what the commit message says.
   Code motion leaves no duplicate call behind. The fix covers every sibling:
   `LT`/`LE` and `GT`/`GE`, `EQ`/`NE`, `AND`/`IOR`/`XOR`, signed and unsigned,
   every mode of the iterator, each endianness and word size, sibling patterns,
   builtins and overloads in the same file. Callers and callees agree on what each
   parameter means: element mode or vector mode, bit or byte offset, inclusive or
   exclusive bound. A missed sibling counts as a bug the patch introduces.
3. **Execution flow.** NULL results: `single_set`, `SET_DEST`/`SET_SRC`, `find_reg_note`,
   `gimple_bb`. `reversed_comparison_code` can return `UNKNOWN`. Checked accessors:
   `INTVAL` needs `CONST_INT_P`, `REGNO` needs `REG_P` (strip `SUBREG` first),
   `tree_to_shwi` needs `tree_fits_shwi_p`, `TYPE_PRECISION` on a `VECTOR_TYPE`
   fails the tree check. Off-by-one bounds, `continue` skipping a loop-tail update, `switch` fallthrough.
4. **Resources and lifetimes.** `vec` from `.create`, `BITMAP_ALLOC`, `XNEW`, `mpz_init`
   freed on every path (prefer `auto_vec`, `auto_bitmap`, `auto_sbitmap`). No pointer or
   reference into a `vec`/`hash_map` held across `safe_push`, `reserve` or `get_or_insert`.
   A static or global `rtx`/`tree` needs `GTY(())`. Never modify a shared `rtx` in place
   (`copy_rtx` first). Global state you change (`input_location`, `cfun`, flags) is restored on
   every return. Tentative changes are rolled back on failure (`validate_change` group with
   `cancel_changes`).
5. **Types and math.** `wide_int` operands of different precision: use `wi::to_widest`.
   `poly_int` `.to_constant ()` only after `.is_constant ()`. `CONST_INT` is `VOIDmode`.
   Host shifts: `HOST_WIDE_INT_1U << n`, not `1 << n`. Overflow: `TYPE_OVERFLOW_WRAPS`
   vs `TYPE_OVERFLOW_UNDEFINED`, `INT_MIN / -1`, shift count `>= precision`. FP: `HONOR_NANS`,
   `HONOR_SIGNED_ZEROS`, `HONOR_INFINITIES`, `flag_trapping_math`, `flag_rounding_math`.
6. **Stale state and determinism.** After rewriting an insn, drop or fix `REG_EQUAL`/`REG_EQUIV`
   notes and keep df up to date (`df_insn_rescan`). In GIMPLE: `update_stmt`,
   `reset_flow_sensitive_info` when a value's range can widen. A new `match.pd`,
   `simplify-rtx` or `combine` rule must not undo an existing canonicalization (infinite loop).
   Debug insns never change a decision or a count: use `NONDEBUG_INSN_P`. Never let iteration over a pointer-keyed hash table decide emitted code.
7. **Target constraints, ABI, diagnostics, portability.**
   - Every hard register the emitted instructions write is set or clobbered in the pattern
     (carry, flags, condition registers; each target's registers: its `<cpu>-rtl-patterns`).
   - Earlyclobber `=&` when an output is written before all inputs are read.
   - A split or expander that calls `gen_reg_rtx` cannot run after reload, or checks `can_create_pseudo_p ()`.
   - Predicates and constraints agree; `type`, `length` and `isa` attributes match each alternative.
   - `addv<mode>3`, `subv<mode>3`, `usubv<mode>3`, `mulv<mode>3`, `negv<mode>2` are reserved
     for patterns that trap on overflow (`-ftrapv`); use another name otherwise.
   - The `TARGET_*` condition, or the alternative's `isa` value, covers the ISA level of every
     instruction the pattern emits.
   - Diagnostics use `error_at` with `%qs`, `%<...%>`, `%qE`; no raw quotes or backticks.
   - In `match.pd`, `#if GIMPLE`, never `#ifdef GIMPLE`.
   - Nothing defined outside an `#if`/`#ifdef` that is used only inside it (`-Werror=unused-*` on other targets).

## Proof rules
- **Concrete trigger.** A finding names the RTL/IR shape, mode, target options and flags, endianness and word size that trigger it.
- **Anti-charity.** A concern is dismissed only by code that makes it impossible, quoted with
  file and function. "Callers never pass that" needs `git grep` over every caller.
- **Not valid dismissals:** "harmless", "safe fallback", "overwritten later", "GGC collects it",
  "only one caller today", applied to a duplicate call, an incomplete symmetric fix, tentative state
  that is not rolled back, stale notes or ranges, or an unchecked sentinel (`UNKNOWN`, `NULL_RTX`).
  A guard that only narrows the trigger is not a fix.
- **Not bugs:**
  - a `gcc_assert` of a condition a dominating check already established;
  - GGC objects (`gen_rtx_*`, `build_*`, `make_node`) that are never freed;
  - `auto_vec`/`auto_bitmap` with no explicit release;
  - the code inside testsuite files.
- **Partial-fix claims** need the original failure shown still reachable, not assumed.
- **Pre-existing** only if the bug is in code the patch does not touch and its reachability is unchanged.
- **Code beats authority.** Check mailing-list claims, including a maintainer's, against the source.
- **Code notes are background, not proof.** Never use a note in `reference/sashiko-gcc/` to dismiss a concern; quote the source instead.

## Testsuite contract
Review the directives, not the test's code.
- The test fails without the fix: the scan regex cannot match the old output, and `dg-bogus` sits on the line the warning is reported on.
- `dg-error`/`dg-warning`/`dg-bogus` go on the line the compiler reports; use `{ target *-*-* } .-1` for another line.
- A result that depends on type size or endianness has a selector: `lp64`, `ilp32`, `int128`, `le`, `be`.
- A PR comment comes before the test code: `/* PR <component>/NNNNNN */` (backend bugs: `target`).
- The patch does not edit `ChangeLog` files. The commit message lists the test as `New test.` under `gcc/testsuite/ChangeLog:`.
- A test the patch does not touch is in scope only if the diff changes code it exercises or its directive can no longer match. A predicted `scan-assembler-times` count is a prediction; say so.

## Maintainer preferences (`general`, `rtl-backend`)
- The commit message matches the diff and says why, not only what.
- RAII containers (`auto_vec`, `auto_bitmap`, `auto_sbitmap`) when there is an early return.
- Target hooks (`targetm.*`) rather than new `#ifdef TARGET_*` blocks in generic code.
- `poly_int` predicates (`known_eq`, `maybe_eq`, `ordered_p`) in target-independent code.
- A canonical-form change in `simplify-rtx.cc` or `combine.cc`: check patterns and `TARGET_RTX_COSTS` on several backends (aarch64, arm, i386, riscv, avr), not only the one you work on.

## Fixing what the final check finds
- Fix every Critical, High and Medium issue the patch introduces. Report pre-existing ones separately.
- A concern no code rules out stays open: fix it, or report it to the user.
- Optional, only when the user approves: `sashiko review --project gcc HEAD` in the GCC checkout.
  It sends the diff and surrounding source to the configured LLM provider and costs tokens.

## Review reply for gcc-patches
Sashiko writes its reviews this way; use it when drafting a list reply:
- Plain text, no Markdown. Wrap prose at 78 columns.
- Start with a header block: `commit <sha>`, `Author: <name>`, the subject and a 1-3 sentence summary.
- Quote only the relevant diff lines with `> `, and mark snipped parts with `[ ... ]`.
- Under the quoted lines put `[Severity: <Critical|High|Medium|Low>]`, then the problem, its trigger and a suggested fix.
- Do not cite raw line numbers. Phrase comments as polite technical questions. No ALL CAPS except identifiers.
- Say explicitly when a problem was not introduced by the patch.
- Finding titles are under 80 characters and start with a component, e.g. `target:` or `rtl-optimization:`.
