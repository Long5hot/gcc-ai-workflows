---
name: parallel-workflow
description: Detect and follow a side-by-side vanila/patched GCC workspace (vanila-gcc, patched-gcc, their build and bootstrap trees): where to edit, where to test, how to compare.
---
# Skill: parallel-workflow

Some workspaces keep an unmodified GCC next to the one being changed, so the two
compilers can be compared side by side. "vanila" (one "l") is the directory spelling.

```
<workspace>/
├── vanila-gcc/              # unmodified source: the baseline
├── patched-gcc/             # source being changed (this framework may live in patched-gcc/.ai/)
├── vanila-build/            # build tree of vanila-gcc
├── patched-build/           # build tree of patched-gcc
├── vanila-bootstrap-build/  # optional: bootstrap of vanila-gcc
└── patched-bootstrap-build/ # optional: bootstrap of patched-gcc
```

## Detect (after the Host Gate)

Look in the current directory and in the parent of the GCC source tree
(`git rev-parse --show-toplevel`, then `..`):
```sh
ls -d vanila-gcc patched-gcc vanila-build patched-build vanila-bootstrap-build patched-bootstrap-build 2>/dev/null
```
Active when the four non-bootstrap directories exist, or when the user says so.
Otherwise use the normal single-tree workflow from `AGENTS.md`.

Record in `TASK.md`:
```
Parallel workflow: YES
  vanila-gcc  @ <hash>      patched-gcc base @ <hash>     Base: SAME / DIFFERENT
  vanila-build  configure: <line>    testcase/: <n> files
  patched-build configure: <line>    testcase/: <n> files    Configure: SAME / DIFFERENT
  Bootstrap trees: vanila EXISTS/NOT FOUND, patched EXISTS/NOT FOUND
```

## Flow (every change)

1. **Edit** code, docs and new DejaGnu tests in `patched-gcc/` only
   (tests in `patched-gcc/gcc/testsuite/`, `dejagnu` skill).
2. **Build** `patched-build/` from it: `make -C patched-build/gcc -j$(nproc)` rebuilds
   `xgcc`/`cc1`. Never build the change anywhere else.
3. **Test** with `patched-build/`: the new and affected tests run there
   (`make -C patched-build check-gcc RUNTESTFLAGS="<exp>=<test>.c"`; `dejagnu`: which `.exp`).
4. **Code generation changed** (a `.md` pattern, cost, expander or anything that alters
   emitted assembly): for each affected testcase
   - compile it with the `vanila-build` compiler to get the baseline `.s`;
   - compile it with the `patched-build` compiler, same file and same flags, to get the new `.s`;
   - `diff -u` the two, and record in `TASK.md` that the difference is what the change
     intends and nothing else (commands under "Commands" below).
5. Repeat 1-4 until correct. Then the `sashiko-review` final check, the patch, and the
   patch notes (`patch-notes`, `.ai/work/<task>/notes/`).
6. Last, once: the bootstrap trees (see below). Never bootstrap while still iterating.

## Rules

| Directory | Use |
|-----------|-----|
| `patched-gcc/` | the only place code, tests and docs are changed |
| `vanila-gcc/` | read only: the baseline. Never edit, commit, rebase or reset it |
| `patched-build/` | builds and test runs for the change, new tests, iteration; reproducing, reducing (`reduce-testcase`) and debugging (`gcc-debugging`), in `patched-build/testcase/<task>/` |
| `vanila-build/` | baseline only: compile a testcase for comparison, or produce baseline `.sum` files; never a work directory |
| `*-bootstrap-build/` | last, once: after the patch is final, passed in `patched-build/`, and the patch notes are written |

- **Same base.** `patched-gcc` must be `vanila-gcc`'s commit plus the patch, nothing else.
  The two HEADs differ once the patch is committed, so compare bases, not HEADs:
  ```sh
  V=$(git -C vanila-gcc rev-parse HEAD)
  git -C patched-gcc merge-base --is-ancestor "$V" HEAD && echo SAME-BASE
  git -C patched-gcc log --oneline "$V"..HEAD     # must list only the patch's commits
  ```
  Base differs: **stop** and report both hashes. Comparisons between the trees are not
  valid until the user moves one of them; do not rebase or reset either tree yourself.
- **Same configure.** Read each tree's configure line:
  `grep -m1 '^  \$ ' <build>/config.log`. Different options (other than `--prefix`) make the
  comparison invalid: say so.
- **Testcases.** `vanila-build/testcase/` and `patched-build/testcase/` may differ: the
  first reproduces the baseline, the second tests the change. Not DejaGnu tests: a test
  that ships with the patch still goes in `patched-gcc/gcc/testsuite/` (`dejagnu` skill).
- Every rule of `AGENTS.md` and `sashiko-review` still applies inside `patched-gcc/`.

## Commands (Host Gate first)

| Policy | Allowed here |
|--------|--------------|
| `NO_BUILD` | read, diff and analyse all six trees; write the commands below for the user |
| `COMPILE_ONLY` | the existing `xgcc` of either build tree with `-S` on single files |
| `ASK_FIRST` | all of it, each action after the user approves it; bootstrap needs its own approval |

Compare code generation (same file, same flags):
```sh
vanila-build/gcc/xgcc  -Bvanila-build/gcc/  -O2 -S t.c -o t-vanila.s
patched-build/gcc/xgcc -Bpatched-build/gcc/ -O2 -S t.c -o t-patched.s
diff -u t-vanila.s t-patched.s
```
For C++ use `xg++ -B<build>/gcc/`; it compiles with `-S`, but linking needs the build's libstdc++.

Rebuild and test the change:
```sh
make -C patched-build/gcc -j$(nproc)
make -C patched-build check-gcc RUNTESTFLAGS="<exp>=pr<N>.c"
```

Regression comparison (`test-results` skill): run the same `make -k check` in both trees,
then
```sh
contrib/compare_tests vanila-build patched-build      # from patched-gcc/
```
After the patch is final and the notes are written (last step, once): `make bootstrap
-j$(nproc)` and `make -k check` in each bootstrap tree, then `compare_tests vanila-bootstrap-build patched-bootstrap-build`.

## Pitfalls

- Editing or running `git` commands that change `vanila-gcc/`: it stops being a baseline.
- Comparing compilers built from different bases or configure options.
- `xgcc` without `-B<build>/gcc/` runs the installed `cc1`, not the one just built.
- Reporting a comparison or test as done when it was not run in this session (`NOT RUN (host)`).
