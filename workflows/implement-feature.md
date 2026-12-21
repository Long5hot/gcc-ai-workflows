# Workflow: Implement Feature

Use this workflow when implementing a new rs6000 backend feature.
Load the `implement-feature` skill before starting.

---

## Step 1: Read the specification

- Identify the ISA spec section or user request.
- Note the instruction mnemonic(s), operand types, and conditions.
- Record in the task workspace.

## Step 2: Search for existing similar implementation

```sh
# Example: find similar instruction patterns
grep -r "define_insn.*xvbf16" gcc/config/rs6000/
# Example: find similar builtin definitions
grep -n -A12 '^\[power10\]' gcc/config/rs6000/rs6000-builtins.def
```

- Read the similar implementation completely.
- Note which files it touches — your implementation will touch the same files.

## Step 3: Identify the minimal change set

Using the similar implementation as a guide, list every file to be changed.
Record this list in `TASK.md` under "Affected Files".

## Step 4: Implement in order

Load `sashiko-review` first and read the Sashiko notes `.ai/reference/sashiko-gcc/INDEX.md` maps the files to change to. Add the siblings to the list in `TASK.md` (every mode, BE and LE, `-m32` and `-m64`,
every overload variant), and write each file to its "While writing" rules.
Follow this order to avoid forward references:

1. `rs6000.opt` — option with `Mask(X) Var(rs6000_isa_flags)`; this generates `OPTION_MASK_X` and `TARGET_X` (if new ISA feature or option)
2. `rs6000-cpus.def` — add the new mask to the CPU mask sets (`ISA_*_MASKS*`, `POWERPC_MASKS`)
3. `rs6000.h` — only if a derived `TARGET_*` macro is needed
4. Feature `.md` file — instruction pattern
5. `predicates.md` — new predicate (if needed)
6. `rs6000-builtins.def` — builtin entry
7. `rs6000-overload.def` — overload entry (if overloaded)
8. `rs6000-builtin.cc` — only if the builtin needs special expansion or folding
9. `rs6000.cc` — initialization or hook update (if needed)
10. Documentation
11. Test

## Step 5: Incremental build check

Host Gate (`AGENTS.md`) applies to Steps 5, 6 and 8: without a Power host, skip the
commands and list them for the user.

After each major change:
```sh
make -C <build>/gcc -j$(nproc) 2>&1 | head -50
```

Catch errors early; do not accumulate build errors.

## Step 6: Write the test

Follow the `dejagnu` skill.
Verify the test actually triggers the new code path by examining the assembly.

```sh
gcc -O2 -mcpu=powerXX <flags> test.c -S -o /tmp/test.s
grep "<expected-instruction>" /tmp/test.s
```

## Step 7: Write documentation

Follow the `documentation` skill.
Update `extend.texi` and/or `invoke.texi` as needed.

## Step 8: Final validation

```sh
cd <build>          # AGENTS.md "Source and Build Trees"
# Run the new test
make check-gcc RUNTESTFLAGS="powerpc.exp=<test>.c"

# Run the full PowerPC suite
make check-gcc RUNTESTFLAGS="powerpc.exp"

# Full bootstrap (required before submission)
make bootstrap -j$(nproc)
```

## Step 8b: Final check

Run the `sashiko-review` "Final check" on the full diff. Fix every Critical, High and
Medium issue before Step 9.

## Step 9: Write the commit message

Follow the `commit-message` skill.
Record the final commit message in `TASK.md`.

## Step 10: Submit

Post to `gcc-patches@gcc.gnu.org`.
CC the rs6000 maintainers (`grep -n 'rs6000/powerpc port' MAINTAINERS`). Follow the `patch-submission` skill.
Record the mailing list URL in `TASK.md`.
