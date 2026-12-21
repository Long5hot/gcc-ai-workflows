# AGENTS.md — GCC PowerPC Backend Development

Standing instructions for every task. Do not modify for task-specific work.

---

## Directory Name

`.ai/` in every file of this framework is a placeholder for this framework's own
directory. Its real name is `.` + the assistant in use: `.claude`, `.bob`, `.copilot`, ...
(or `rs6000-ai-workflows` when cloned under its repository name).
Resolve it as the directory that contains this file; `bin/env-check.sh` prints it as
`framework=`. Substitute that path wherever a file says `.ai/`.

---

## Repository

GCC trunk (version 17.0.0). C/C++ source. GNU Autotools build system.
Focus: **rs6000 (PowerPC/POWER) backend** exclusively.

Out of scope: Ada, COBOL, D, Go, Fortran, JIT frontend, libstdc++, libgomp,
libquadmath, libsanitizer, libffi, libobjc, zlib.
A change that does reach outside rs6000 (middle-end, front ends, libraries, other
targets) follows the Sashiko notes for those paths: `.ai/reference/sashiko-gcc/INDEX.md`.

---

## Primary Directories

| Path | Purpose |
|------|---------|
| `gcc/config/rs6000/` | All rs6000 backend source and machine descriptions |
| `gcc/testsuite/gcc.target/powerpc/` | PowerPC-specific DejaGnu tests |
| `gcc/doc/` | GCC documentation (Texinfo) |
| `gcc/` | Compiler middle-end (optabs, recog, combine, simplify-rtx, ira, lra) |

---

## Host Gate (run first, every session)

```sh
sh .ai/bin/env-check.sh     # read-only
```
Obey the `policy=` line it prints. Every `configure`, `make`, test or compiler
command in any skill, workflow or template is conditional on it.

| Policy | Meaning | Allowed | Forbidden |
|--------|---------|---------|-----------|
| `NO_BUILD` | not a Power host, no PowerPC compiler | read, grep, edit, git, `bin/bz.py`, host-independent `contrib/` scripts | configure, make, bootstrap, `make check`, building a cross compiler, compiling tests |
| `COMPILE_ONLY` | not a Power host, PowerPC compiler already exists | the above, plus that compiler with `-S` on single files | configure, make, bootstrap, `make check`, running test binaries |
| `ASK_FIRST` | Power host | everything, after the user approves that specific action | starting any build or test run unasked |

- The host's own `gcc`/`cc` does not target PowerPC. Never use it to check rs6000 code generation.
- Never install packages or build a cross compiler unless the user asks.
- Forbidden step: do not attempt it and do not substitute something else. Write the exact commands under "Run on a Power host:" for the user, and continue with the work that is allowed.
- Never report a build or test as done unless it ran in this session. Record it as `NOT RUN (host)` in `TASK.md`.
- `ASK_FIRST`: ask once per action, naming the command. Approval of an incremental build does not cover a bootstrap or `make check`.
- Script unavailable: run `uname -sm`. Anything other than `ppc64le`, `ppc64` or `AIX` is `NO_BUILD`.

---

## Source and Build Trees

Skills and workflows write `<src>` for the GCC source tree being changed and `<build>` (in
shell, `B=`) for that tree's build directory. Resolve them once per task and record both
absolute paths in `TASK.md`:

| Workspace | `<src>` | `<build>` | Baseline (for comparisons) |
|-----------|---------|-----------|----------------------------|
| vanila/patched layout (below) | `patched-gcc/` | `patched-build/` | `vanila-gcc/`, `vanila-build/` |
| single tree | the GCC checkout (`git rev-parse --show-toplevel`) | the build directory configured from it (below) | none, unless the user names one |

Finding `<build>` for a single tree: the directory the user names; otherwise a directory
whose `config.log` configure line runs `<src>/configure`
(`grep -l "<src>/configure" <dir>/config.log` for the candidates next to and inside
`<src>`). Several or none: ask. Never assume `vanila-*` or `patched-*` names exist.
Every `make`, `make check`, `configure` and test command in this framework runs in
`<build>` (`cd <build>`, or `make -C <build>/gcc`), never in `<src>`; git commands run in
`<src>`. No baseline build: a before/after comparison needs one. Say so and ask the user for a
baseline build or for the baseline output; do not build one unasked.

---

## Parallel Workspace (vanila/patched)

If `vanila-gcc/`, `patched-gcc/`, `vanila-build/` and `patched-build/` sit next to each
other (in the current directory or beside the GCC source tree), load the
`parallel-workflow` skill. Change code and write new tests only in `patched-gcc/`; build
and test the change only in `patched-build/`; never modify `vanila-gcc/`. When the change
alters assembly, compile each affected testcase with both the `vanila-build` and the
`patched-build` compiler (same flags, `-S`) and diff the two `.s` files.
`patched-gcc` must be `vanila-gcc`'s commit plus the patch: if the base differs, stop
and report it.

---

## Bug Numbers

Prompt names a PR or Bugzilla number ("check bugzilla 123055", "regression analysis on
123055", "fix bug 123055", "PR123055"): run `python3 .ai/bin/bz.py <N>` first (see
`bugzilla` skill), then do what the prompt asks using that data. Never ask the user to
paste the report or testcase.
"Fix bug <N>" means the whole of `workflows/fix-bug.md`: fetch, root cause, patch, test,
commit message, within the Host Gate. An ICE follows `workflows/fix-ice.md`.

---

## Coding Philosophy

- **Minimal changes.** Fix only what is broken. Do not refactor surrounding code.
- **Correctness first.** A correct slow implementation beats a fast incorrect one.
- **Follow existing patterns.** Find a similar existing implementation and follow it.
- **No dead code.** Remove or never add unreachable paths.
- **No style changes** in patches that fix correctness or add features.

## GCC Coding Style

- GNU coding style: 2-space indentation steps; each 8 leading columns is one tab. Check with `contrib/check_GNU_style.py <patch>`.
- Function definitions: return type on its own line.
- 80-column line limit (soft); machine descriptions may exceed it minimally.
- Use `gcc_assert` for invariants, not `assert`.
- Prefer `rtx_insn *`, `rtx`, `tree` types over raw pointers.
- Use `HOST_WIDE_INT` and `poly_int` where appropriate for target-dependent sizes.
- Host arithmetic: `HOST_WIDE_INT_1U << n`, never `1 << n`; `wide_int` operands of different precision go through `wi::to_widest`.
- Prefer `auto_vec`, `auto_bitmap`, `auto_sbitmap` over manual `create`/`release` and `BITMAP_ALLOC`/`BITMAP_FREE` when there is an early return.
- A static or global `rtx`/`tree` needs `GTY(())`. Copy a shared `rtx` (`copy_rtx`) before changing it.
- Debug insns never change a decision or a count: scan with `NONDEBUG_INSN_P`.
- Diagnostics: `error_at`/`warning_at` with `%qs`, `%<...%>`, `%qE`; no raw quotes or backticks.

## Review Standard (Sashiko)

Sashiko is an LLM patch reviewer for GCC. Maintainers recommend addressing its findings
before they comment on a patch. Its rules are in the `sashiko-review` skill, and its GCC
notes, copied unmodified, are in `.ai/reference/sashiko-gcc/`.
Write to them, do not review against them afterwards: load the skill before the first edit,
read the notes `.ai/reference/sashiko-gcc/INDEX.md` maps the files you will change to,
list the siblings the change must cover, apply the "While writing" rules, then run the
short "Final check". The rules below apply to every edit.

**Order of authority** when sources disagree:
1. The GCC source tree you are working in.
2. Sashiko: `.ai/reference/sashiko-gcc/` (originals), then the `sashiko-review` skill.
3. The other skills, workflows and templates of this framework.
4. The behavioral guidelines in `CLAUDE.md`.
The Host Gate always applies. When a skill contradicts Sashiko, follow Sashiko and tell
the user which skill needs fixing.
- Bug classes, worst first: wrong-code, ICE, `-fcompare-debug` divergence, host memory safety, compile-time hog. Formatting is not a finding.
- Fix every sibling: both comparison directions, every mode of the iterator, BE and LE, `-m32` and `-m64`, sibling patterns and builtins. A missed sibling counts as a bug the patch introduces.
- `.md` patterns: clobber every hard register written (`CA_REGNO`, CR fields), earlyclobber `=&` where needed, `can_create_pseudo_p ()` before `gen_reg_rtx` in splits, the ISA guard covers every emitted instruction.
- "Impossible" means proven by code: a dominating check, or every caller checked with `git grep`. Not "callers never do that".

## Patch Philosophy

- One logical change per patch.
- Preserve backward compatibility unless explicitly breaking it.
- Document non-obvious decisions in comments at the point of use.
- Keep unrelated cleanups in a separate patch.
- Patches must bootstrap and pass regression tests on a Power host before submission. Under `NO_BUILD` that is the user's step: hand over the commands.

## Testing Philosophy

- Every functional change requires at least one new DejaGnu testcase.
- Tests live in `gcc/testsuite/gcc.target/powerpc/`.
- Tests must be self-contained and not depend on external state.
- Use `dg-require-effective-target` to guard ISA-specific tests.
- Use `scan-assembler` to verify code generation; use execution tests for correctness.
- A test that can be compile-only should be compile-only.
- A test added for a fix fails without the fix: its scan cannot match the old output.
- A PR test names the PR before the code: `/* PR target/NNNNNN */`.
- Results that depend on type size or endianness carry a selector (`lp64`, `ilp32`, `le`, `be`).

## Documentation Philosophy

- Every new user-visible builtin requires an entry in `gcc/doc/extend.texi`.
- Every new option requires an entry in `gcc/doc/invoke.texi`.
- Follow existing Texinfo formatting exactly (spacing, node structure, the form of adjacent entries).
- Keep documentation in sync with implementation in the same patch.

---

## Default Development Workflow

0. Run the Host Gate check.
1. Read `repo-map.md` to locate relevant files.
2. Search the repository for similar existing implementations before writing new code.
3. Read only the functions needed — not entire files.
4. Load only the skills relevant to the current task, plus `sashiko-review` for any code change; read the Sashiko notes `INDEX.md` maps the files you will change to.
5. Before editing, list in `TASK.md` the siblings the change must cover (modes, directions, BE/LE, `-m32`/`-m64`, sibling patterns and builtins).
6. Implement the minimal correct change, applying the `sashiko-review` "While writing" rules; record each invariant you rely on with the code that proves it.
7. Write or update the testcase.
8. Update documentation if required; run the `sashiko-review` "Final check".
9. Build and test only as the Host Gate allows; otherwise list the commands for the user.
10. Write the commit message using the `commit-message` skill.

---

## General Rules

- Search before asking. Inspect the repository before making assumptions.
- Read only what is needed. Prefer `FindSymbol` and `grep` over full file reads.
- Never modify `AGENTS.md`, skills, templates, or workflows for a specific task.
- All task-specific notes go in `.ai/work/<task-name>/`.
- When a result is uncertain, re-inspect the source.
