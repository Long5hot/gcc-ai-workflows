# Workflow: Bootstrap Validation

Use this workflow to validate a change before submission. The full bootstrap (Steps 4-5)
is the **final check**: run it once, after the change is verified with incremental builds
and tests, the `sashiko-review` "Final check" is done, the patch is created and the patch
notes are written (`AGENTS.md`, "Finishing Order"). Never bootstrap an intermediate version;
if the code changes afterwards, verify again and bootstrap the new final version.
Steps 1-3 are the fast checks used during development.
**Host Gate (`AGENTS.md`):** only on a host of the target being validated (or with a
compiler setup the user names), and only after the user approves each build or test run.
Where the Host Gate does not allow it, stop here and give the user Steps 2–5 as commands.
A target-independent change is validated on each target listed under "Target Routing"
step 3 that the user can test.

---

## Step 1: Determine the rebuild scope

`<src>` and `<build>`: `AGENTS.md` "Source and Build Trees".

One `.cc` file: `make -C <build>/gcc <file>.o` (e.g. `rs6000.o`, `combine.o`) is a quick compile check. Anything else:

```sh
make -C <build>/gcc -j$(nproc)
```

For any change before submission: full bootstrap, as the last step (Step 4).

## Step 2: Run an incremental build

```sh
make -C <build> -j$(nproc) 2>&1 | tail -20
```

Fix any build errors before proceeding.

## Step 3: Run the target's test suite

```sh
make -C <build> check-gcc RUNTESTFLAGS="<exp>" 2>&1 | grep -E "FAIL|ERROR|PASS|XFAIL"
```
`<exp>`: the target's `.exp` (rs6000: `powerpc.exp`; `dejagnu` skill). A target-independent
change: also the `.exp` files of its new tests (`dg.exp`, ...).

Compare the result against the baseline build (`vanila-build` in the vanila/patched
layout; otherwise one the user names): `test-results` skill.
Record any new FAILs in the task workspace.

## Step 4: Full bootstrap

Bootstrap directory: `patched-bootstrap-build/` in the vanila/patched layout; otherwise
`<build>` if it was configured for bootstrap, or a new empty directory the user names.
Never configure inside `<src>`.

```sh
cd <bootstrap-build>
# If not already configured:
<src>/configure --enable-languages=c,c++ --disable-multilib \
    --prefix=/tmp/gcc-test

make bootstrap -j$(nproc) 2>&1 | tail -50
```

A successful bootstrap ends with the stage 2 and stage 3 object files comparing identical.
If they differ, the patched compiler miscompiled itself.

## Step 5: Post-bootstrap regression test

```sh
make -C <bootstrap-build> -k check -j$(nproc)
```

Compare against the baseline bootstrap's results (`vanila-bootstrap-build` in the
vanila/patched layout; otherwise one the user names):
```sh
<src>/contrib/compare_tests <baseline-bootstrap-build> <bootstrap-build>
```

Every new FAIL is a regression: investigate before submitting (`test-results` skill).

## Step 6: Record the result

In `TASK.md`:
```
## Bootstrap

- [x] Incremental build passes
- [x] Full bootstrap passes
- [x] Regression suite: N new failures (list them, or: no new failures)
```
Also add the result to the patch notes (`.ai/work/<task-name>/notes/`, Validation) and to the
commit message's testing paragraph.

## Escalation

If a stage 2/3 comparison failure occurs:
1. Identify which compilation unit differs: `make compare` shows the diverging file.
2. Compile that file with `-fdump-rtl-final` at stage 2 and stage 3.
3. Diff the two dumps to find the diverging instruction.
4. Follow the `regression-analysis` workflow from step 5.
