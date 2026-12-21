# Feature Task Template

Copy this file to `.ai/work/<task-name>/TASK.md` and fill in each section.
Delete this instruction line before use.

---

## Summary

<!-- One sentence: what feature is being implemented? -->


## Task Name

<!-- Short identifier: e.g., dmf-builtins, vec-add-new-mode -->


## Status

<!-- Planning / In progress / Under review / Committed -->


## Motivation

<!-- Why is this feature needed?
     Cite ISA spec, user request, or performance motivation. -->


## Target Routing

<!-- AGENTS.md "Target Routing". Fill in before editing. -->
- Code touched: <!-- one target: gcc/config/<cpu>/ | target-independent: files -->
- Target skills loaded: <!-- e.g. rs6000-target, ...; "none exist for <cpu>" -->
- Targets a target-independent change can reach, and why: <!-- optab/IFN expanders, canonical RTL, hook, cost, shared header -->


## Affected Files

<!-- Identify the minimal set of files to change. -->

<!-- From the similar implementation; the target's feature skill lists its file set
     (rs6000: rs6000-implement-feature). -->

- [ ] Middle-end files (if any)
- [ ] `gcc/config/<cpu>/` — option, CPU tables, header, `.md` patterns, predicates, builtins, hooks
- [ ] `gcc/doc/extend.texi` — builtin documentation
- [ ] `gcc/doc/invoke.texi` — option documentation
- [ ] `gcc/testsuite/gcc.target/<dir>/<test>.c` or `gcc.dg/` — test


## Implementation Plan

<!-- Siblings to cover (`sashiko-review`, before editing): modes, comparison directions, signed/unsigned, each endianness and word size (rs6000: BE/LE, -m32/-m64), sibling patterns/builtins/overloads. -->

<!-- Steps in order. -->

- [ ] Find similar existing implementation to model after
- [ ] Add ISA mask / TARGET macro (if applicable)
- [ ] Add instruction pattern(s)
- [ ] Add builtin definition and expansion (if applicable)
- [ ] Write test(s)
- [ ] Write documentation
- [ ] Verify (incremental build, tests) and sashiko-review final check
- [ ] Commit message and patch
- [ ] Patch notes in notes/ (patch-notes skill)
- [ ] Last: bootstrap and regression test, once


## Design Notes

<!-- Design decisions, tradeoffs, alternatives considered. -->


## Similar Implementation

<!-- What existing code did you model this after? -->

File:
Function / pattern:


## Patch

<!-- Paste the patch diff here, or link to a file in this directory. -->


## Testing

- [ ] New test: `gcc/testsuite/gcc.target/<dir>/<test>.c` (or `gcc.dg/`)
- [ ] `scan-assembler` checks the new instruction
- [ ] Execution test (if correctness validation needed)
- [ ] Run: `make check-gcc RUNTESTFLAGS="<exp>=<test>.c"`


## Patch Notes

<!-- After the patch is created: .ai/work/<task-name>/notes/v<N>.md (patch-notes skill). -->
- [ ] Notes written:


## Bootstrap

<!-- Last step, once, on the final patch: after verification, the sashiko-review final check,
     the patch and the patch notes (AGENTS.md "Finishing Order"). -->

- [ ] Incremental build passes
- [ ] Full bootstrap passes
- [ ] Regression suite: no new failures


## Documentation Checklist

- [ ] `extend.texi` updated (for builtins)
- [ ] `invoke.texi` updated (for options)
- [ ] Signature matches implementation
- [ ] ISA requirement stated


## Review Notes

<!-- `sashiko-review`: one line per invariant the code relies on, with the code that proves it (file:function); final-check results. -->


## References

- ISA specification:
- Mailing list thread:
- Related PR:
