# Bug Task Template

Copy this file to `.ai/work/<task-name>/TASK.md` and fill in each section.
Delete this instruction line before use.

---

## Summary

<!-- One sentence: what is the bug? -->


## Task Name

<!-- Short identifier: e.g., pr120384, vec-sel-le-bug -->


## Status

<!-- In progress / Under review / Fixed / Closed -->


## Target Routing

<!-- AGENTS.md "Target Routing". Fill in before editing. -->
- Code touched: <!-- one target: gcc/config/<cpu>/ | target-independent: files -->
- Target skills loaded: <!-- e.g. rs6000-target, ...; "none exist for <cpu>" -->
- Targets a target-independent change can reach, and why: <!-- optab/IFN expanders, canonical RTL, hook, cost, shared header -->


## Affected Files

<!-- List files that are relevant to this bug. -->

- [ ] `gcc/config/<cpu>/` or the middle-end files
- [ ] `gcc/testsuite/gcc.target/<dir>/` or `gcc.dg/`
- [ ] `gcc/doc/`


## Root Cause

<!-- Describe the root cause once identified.
     Leave blank until investigation is complete. -->


## Investigation Log

<!-- Date-stamped notes. Add new entries at the top. -->

### <!-- YYYY-MM-DD -->

-


## Reproduction

```sh
# Minimal compiler invocation to reproduce the bug.
<build>/gcc/xgcc -B<build>/gcc/ -O2 <target options> <flags> test.c -S
```

Expected output:
```
```

Actual output:
```
```


## Implementation Plan

<!-- Siblings to cover (`sashiko-review`, before editing): modes, comparison directions, signed/unsigned, each endianness and word size (rs6000: BE/LE, -m32/-m64), sibling patterns/builtins/overloads. -->

<!-- Steps to fix, in order. Check off as completed. -->

- [ ]
- [ ]
- [ ]


## Patch

<!-- Paste the patch diff here once written, or link to a file in this directory. -->


## Testing

<!-- List all testcases. -->

New test:
- [ ] `gcc/testsuite/gcc.target/<dir>/<test>.c` (or `gcc.dg/`)

Existing tests to re-run:
- `make check-gcc RUNTESTFLAGS="<exp>=<test>.c"`


## Patch Notes

<!-- After the patch is created: .ai/work/<task-name>/notes/v<N>.md (patch-notes skill). -->
- [ ] Notes written:


## Bootstrap

<!-- Last step, once, on the final patch: after verification, the sashiko-review final check,
     the patch and the patch notes (AGENTS.md "Finishing Order"). -->

<!-- Record bootstrap result. -->

- [ ] Incremental build passes
- [ ] Full bootstrap passes
- [ ] Regression suite: no new failures


## Review Notes

<!-- `sashiko-review`: one line per invariant the code relies on, with the code that proves it (file:function); final-check results. -->

<!-- Notes from the patch review cycle. -->


## References

<!-- Bug report URL, mailing list thread, upstream commit, etc. -->

- Bugzilla: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=
- Thread:
