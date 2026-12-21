# Workflow: Regression Analysis

Use this workflow when investigating a failing GCC test.
Load the `regression-analysis` skill before starting.

---

Host Gate (`AGENTS.md`): Steps 1, 3, 4 and 7 run a build or the compiler. Where it does not
allow them, work from the `.sum`/`.log`/dump files the user provides and ask for missing ones.

## Step 0: Fetch the report

If a PR number is given: `python3 .ai/bin/bz.py <N>` (`bugzilla` skill). Take the failing
test, options, target and first bad revision from it.

## Step 1: Reproduce the failure

```sh
make -C <build> check-gcc RUNTESTFLAGS="<exp>=<failing-test>.c"    # AGENTS.md "Source and Build Trees"
```

Confirm the failure is reproducible. If it is not, classify as **flaky** and stop.

## Step 2: Read the failure message

Identify the failure type:
- `scan-assembler` — instruction not generated or wrong count
- `compile` — compilation error or ICE
- `run` — wrong runtime result or crash
- `XPASS` — unexpected pass (xfail needs removal)

## Step 3: Inspect the actual output

```sh
# For scan-assembler failures:
<build>/gcc/xgcc -B<build>/gcc/ <options-from-test> <test>.c -S -o out.s
cat out.s
```

Compare actual output against what the test expected.

## Step 4: Determine if the failure is newly introduced

If unsure whether the failure predates the current work:

vanila/patched layout: run the test in `vanila-build` instead; no stash needed.
```sh
git -C <src> stash
make -C <build> -j$(nproc)
make -C <build> check-gcc RUNTESTFLAGS="<exp>=<test>.c"
git -C <src> stash pop
```

If it fails on the clean tree: **pre-existing**. Document and move on.
If it passes on the clean tree: **newly introduced** by the current work.

For bisection across multiple commits:
```sh
git bisect start
git bisect bad HEAD
git bisect good <last-known-good>
```

## Step 5: Identify the responsible code

Based on the failure type:

| Failure | Where to look |
|---------|--------------|
| Wrong instruction | Pattern conditions in `.md` file; combine interactions |
| Missing instruction | Pattern not matching; predicate too narrow |
| ICE | Stack trace; the crashing function |
| Wrong runtime result | RTL mode error; endianness; UB in test |
| Reload/LRA error | Constraint or register class issue |

Use `repo-map.md` to locate the relevant file.
Use `FindSymbol` to read the relevant function.

## Step 6: Formulate root cause hypothesis

Write a one-sentence root cause hypothesis in `TASK.md`.
Collect evidence (assembly diff, RTL dump, bisect result).

## Step 7: Fix and validate

- Implement the minimal fix.
- Re-run the failing test.
- Run the test's whole `.exp` (`make check-gcc RUNTESTFLAGS="<exp>"`; `dejagnu`: which `.exp`), and for a target-independent fix the suites of the targets it reaches where the Host Gate allows
- Ensure no new failures are introduced.

No bootstrap during this step: it is the last check (`AGENTS.md`, "Finishing Order").

## Step 8: Write the commit message and create the patch

Follow the `commit-message` skill.
Include the root cause in the commit message body. Save the patch in the task workspace.

## Step 9: Write the patch notes

`patch-notes` skill: `.ai/work/<task-name>/notes/v1.md`.

## Step 10: Bootstrap last

Once, on the final patch: `workflows/bootstrap.md` Steps 4-6 (Host Gate). Record the result
in the notes and the commit message.
