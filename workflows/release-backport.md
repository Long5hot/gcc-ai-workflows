# Workflow: Release Backport

Use this workflow when backporting a trunk fix to a GCC release branch.
Load the `regression-analysis` skill if the backport is for a regression fix.

---

## Step 1: Verify the backport is appropriate

GCC release branch policy:
- **Allowed**: regression fixes, serious correctness bugs, ICE fixes.
- **Not allowed**: new features, optimizations, non-critical cleanups.
- When in doubt: ask the Release Manager (RM).

Confirm that the upstream commit message describes a fix that meets these criteria.

## Step 2: Identify the upstream commit

```sh
git log --oneline --grep="<keywords>" -- <paths the fix touched>     # e.g. gcc/config/<cpu>/
```

Record the commit hash and subject in `TASK.md`.

## Step 3: Dependency analysis

Check whether the upstream fix depends on other trunk commits that are not on the branch:

```sh
git show --stat <trunk-commit>          # files the fix touches
# trunk commits to those files that the branch does not have:
git log --oneline releases/gcc-XX..<trunk-commit> -- <files>
```

For each dependency:
- Is it already on the release branch?
- Must it be backported first?
- Can the backport be adapted to avoid the dependency?

Record the dependency table in `TASK.md`.

## Step 4: Apply the patch

```sh
git checkout releases/gcc-XX
git gcc-backport <trunk-commit>   # = git cherry-pick -x; alias from contrib/gcc-git-customization.sh
```

If conflicts occur:
- Resolve manually.
- Document each conflict resolution in `TASK.md`.
- The resolution must be functionally equivalent to the trunk fix.

## Step 5: Test the backport

Host Gate (`AGENTS.md`): a host of the target only, after the user approves.

```sh
cd <build>          # the release branch's build tree (AGENTS.md "Source and Build Trees")
# Build
make -j$(nproc)

# Run relevant tests
make check-gcc RUNTESTFLAGS="<exp>=<affected-test>.c"

# Run the target's whole suite (rs6000: powerpc.exp)
make check-gcc RUNTESTFLAGS="<exp>"
```

Compare results against the release branch baseline (before the backport).
No new failures should be introduced.

## Step 6: Bootstrap (if required) — after Step 7 and the notes

Release branch patches that touch core files should be bootstrapped. Do it last, once, on
the final backport: after the commit message (Step 7) and the patch notes
(`patch-notes`, `.ai/work/<task-name>/notes/`), before Step 8. Follow the `bootstrap`
workflow.

## Step 7: Write the commit message

Keep the original commit message unchanged, including its ChangeLog block.
`git gcc-backport` appends `(cherry picked from commit <hash>)`; keep that line.
If conflicts were resolved by hand, adjust the ChangeLog entries to match the branch.
Check with `git gcc-verify`.

## Step 8: Submit for approval

Ask for approval on `gcc-patches@gcc.gnu.org`; name the target branch in the mail (`patch-submission` skill).
CC the Release Manager and the maintainers of the areas changed (`MAINTAINERS`).
Include the test results summary.
Record the mailing list URL in `TASK.md`.
