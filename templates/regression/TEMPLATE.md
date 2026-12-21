# Regression Task Template

Copy this file to `.ai/work/<task-name>/TASK.md` and fill in each section.
Delete this instruction line before use.

---

## Summary

<!-- One sentence: what regression is being investigated? -->


## Task Name

<!-- Short identifier: e.g., pr120384-regress, vec-add-regression -->


## Status

<!-- Investigating / Root cause found / Fix in progress / Fixed / Closed -->


## Failing Testcase

<!-- Paste the test name and failure message from DejaGnu. -->

Test:
```
FAIL: gcc.target/<dir>/<test>.c <scan>
```

Failure detail:
```
```

How to reproduce:
```sh
make check-gcc RUNTESTFLAGS="<exp>=<test>.c"
```


## Expected Behavior

<!-- What should happen? What did this test verify before the regression? -->


## Observed Behavior

<!-- What actually happens now? -->

Actual assembly / output:
```
```


## Failure Classification

<!-- Mark one: -->

- [ ] Newly introduced (caused by a recent change)
- [ ] Pre-existing (was failing before the current work)
- [ ] Unrelated (infrastructure, board, or environment)
- [ ] Flaky (non-deterministic)


## Bisect Log

<!-- Record git bisect results. -->

Bad commit:
Good commit:
Bisect result:

```sh
git bisect start
git bisect bad <commit>
git bisect good <commit>
```


## Investigation Log

### <!-- YYYY-MM-DD -->

-


## Target Routing

<!-- AGENTS.md "Target Routing". Fill in before editing. -->
- Code touched: <!-- one target: gcc/config/<cpu>/ | target-independent: files -->
- Target skills loaded: <!-- e.g. rs6000-target, ...; "none exist for <cpu>" -->
- Targets a target-independent change can reach, and why: <!-- optab/IFN expanders, canonical RTL, hook, cost, shared header -->


## Root Cause

<!-- Describe the root cause once identified. -->

Responsible file:
Responsible function / pattern:
Nature of the bug:


## Fix

<!-- Describe the fix. Paste the diff or link to a file in this directory. -->


## Validation

- [ ] Failing test now passes
- [ ] No new failures introduced by the fix
- [ ] `make check-gcc RUNTESTFLAGS="<exp>"` passes (the target's suite; rs6000: `powerpc.exp`)
- [ ] Patch notes in `notes/` (after the patch; `patch-notes` skill)
- [ ] Last: bootstrap passes (once, on the final patch)


## References

- Bugzilla: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=
- Suspect commit:
- Mailing list thread:
