# Optimization Task Template

Copy this file to `.ai/work/<task-name>/TASK.md` and fill in each section.
Delete this instruction line before use.

---

## Summary

<!-- One sentence: what optimization is being implemented or investigated? -->


## Task Name

<!-- Short identifier: e.g., ira-spill-cost, p10-vec-fma-fusion -->


## Status

<!-- Planning / In progress / Under review / Committed -->


## Performance Issue

<!-- Describe the missed optimization or performance gap.
     What code pattern triggers it?
     What is the current compiler output?
     What is the desired output? -->

### Current codegen

```c
/* Minimal C reproducer */
```

Current assembly:
```asm
```

Expected / desired assembly:
```asm
```


## Benchmark

<!-- Record benchmark results here.
     Always include both baseline and patched numbers.
     Note the benchmark name, workload, and machine configuration. -->

| Benchmark | Baseline | Patched | Delta |
|-----------|----------|---------|-------|
| | | | |

Machine:
CPU:
Flags:


## Root Cause

<!-- What prevents GCC from generating optimal code?
     Which pass is responsible?
     Which pattern or cost is wrong? -->


## Target Routing

<!-- AGENTS.md "Target Routing". Fill in before editing. -->
- Code touched: <!-- one target: gcc/config/<cpu>/ | target-independent: files -->
- Target skills loaded: <!-- e.g. rs6000-target, ...; "none exist for <cpu>" -->
- Targets a target-independent change can reach, and why: <!-- optab/IFN expanders, canonical RTL, hook, cost, shared header -->


## Implementation Plan

<!-- Siblings to cover (`sashiko-review`, before editing): modes, comparison directions, signed/unsigned, each endianness and word size (rs6000: BE/LE, -m32/-m64), sibling patterns/builtins/overloads. -->

- [ ] Identify the responsible pass (combine / peephole / IRA / target hook)
- [ ] Find the code pattern in the relevant source file
- [ ] Design the minimal fix
- [ ] Verify correctness (especially for endianness and edge cases)
- [ ] Benchmark before and after
- [ ] Write test


## Implementation Notes

<!-- Notes on the chosen approach. -->


## Correctness Analysis

<!-- Does this optimization change semantics for:
     - NaN / Inf / -0.0?
     - Big-endian vs little-endian?
     - Different modes (V4SF vs V2DF vs ...)?
     - Any UB edge cases?
     -->

- [ ] Endianness checked
- [ ] Floating-point edge cases checked
- [ ] Affected modes enumerated


## Patch

<!-- Paste the patch diff here, or link to a file in this directory. -->


## Testing

- [ ] New test: `gcc/testsuite/gcc.target/<dir>/<test>.c` (or `gcc.dg/`)
- [ ] Test verifies the optimization fires (`scan-assembler`)
- [ ] Test verifies the optimization does not fire when invalid (`scan-assembler-not`)
- [ ] Execution test verifying correctness (if applicable)


## Patch Notes

<!-- After the patch is created: .ai/work/<task-name>/notes/v<N>.md (patch-notes skill). -->
- [ ] Notes written:


## Bootstrap

<!-- Last step, once, on the final patch: after verification, the sashiko-review final check,
     the patch and the patch notes (AGENTS.md "Finishing Order"). -->

- [ ] Incremental build passes
- [ ] Full bootstrap passes
- [ ] Regression suite: no new failures (especially no PASS → FAIL regressions)


## Review Notes

<!-- `sashiko-review`: one line per invariant the code relies on, with the code that proves it (file:function); final-check results. -->


## References

- Similar optimization:
- Mailing list thread:
