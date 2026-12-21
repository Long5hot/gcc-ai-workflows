# AGENTS.md — GCC Development (target-routed skills)

Standing instructions for every task. Do not modify for task-specific work.

---

## Directory Name

`.ai/` in every file of this framework is a placeholder for this framework's own
directory. Its real name is `.` + the assistant in use: `.claude`, `.bob`, `.copilot`, ...
(or `gcc-ai-workflows` when cloned under its repository name).
Resolve it as the directory that contains this file; `bin/env-check.sh` prints it as
`framework=`. Substitute that path wherever a file says `.ai/`.

---

## Repository

GCC trunk (version 17.0.0). C/C++ source. GNU Autotools build system.
The framework covers the middle-end and every target. Target-specific skills exist for
**rs6000 (PowerPC/POWER)**; other targets use the target-independent skills plus their
Sashiko notes ("Target Routing" below).

Out of scope: Ada, COBOL, D, Go, Fortran, JIT frontend, libstdc++, libgomp,
libquadmath, libsanitizer, libffi, libobjc, zlib.
Any path, in or out of scope, follows the Sashiko notes `.ai/reference/sashiko-gcc/INDEX.md`
maps it to.

---

## Primary Directories

| Path | Purpose |
|------|---------|
| `gcc/` | Compiler middle-end (GIMPLE passes, `match.pd`, optabs, expand, recog, combine, simplify-rtx, IRA/LRA) |
| `gcc/config/<cpu>/`, `gcc/common/config/<cpu>/` | One backend per directory (`<cpu>` = `cpu_type` in `gcc/config.gcc`) |
| `gcc/testsuite/gcc.target/<dir>/` | Target tests (`<dir>` is not always `<cpu>`: rs6000 → `powerpc`) |
| `gcc/testsuite/gcc.dg/`, `g++.dg/`, `c-c++-common/` | Target-independent tests |
| `gcc/doc/` | GCC documentation (Texinfo) |

---

## Target Routing (which skills to load)

Skill names say what they cover:
- **No prefix** (`rtl-patterns`, `dejagnu`, `match-pd`, ...): target-independent GCC. No
  target's rules.
- **`<cpu>-` prefix** (`rs6000-target`, `rs6000-rtl-patterns`, ...): only that target.
  `<cpu>-target` is the entry point and lists the others.
- Never apply one target's skill to another target's code.

Targets with skills: **rs6000** (`gcc/config/rs6000/`, `gcc/common/config/rs6000/`,
`libgcc/config/rs6000/`, tests `gcc.target/powerpc/` and `g++.target/powerpc/`, triplets
`powerpc*-*-*` and `rs6000-*-*`). Every other target: no skills here yet. Use the
target-independent skills, that target's Sashiko code note (`config-<cpu>` in `INDEX.md`,
when built), its own nearby code, and `gcc/doc/md.texi`, and tell the user that no
target skills exist for it.

**1. Find what the task touches.** From the files to change; for a bug, from where the root
cause is, not from where it shows. The Bugzilla `target` field and component are hints:
an ICE on powerpc can be a middle-end bug.

**2. Change only inside one target** (`gcc/config/<cpu>/`, its tests): load the task's
target-independent skills and that target's `<cpu>-target` skill, then its topic skills.

**3. Change in target-independent code** (`gcc/*.cc`, `match.pd`, `tree-*`, `gimple-*`,
optabs, expand, RTL passes, `gcc/config/*.h` shared by several targets):
1. First the middle-end itself: the target-independent skills and the Sashiko notes for
   those files. Get the change right on its own terms before looking at any backend.
2. Then list in `TASK.md` the targets the change can reach, and why: an optab or internal
   function whose expanders differ (`match-pd`, "every target"), a canonical RTL form the
   patterns depend on (`rtl-canonical-forms`), a target hook it calls (`target-hooks`), a
   cost decision (`TARGET_RTX_COSTS`/`TARGET_INSN_COST`), or shared `gcc/config/` headers
   (`tm_file` in `gcc/config.gcc`).
3. For each listed target: with skills, load its `<cpu>-target` skill and check its
   patterns and hooks with them; without skills, read its code and Sashiko code note
   directly. Always include rs6000 when it is on the list; never only rs6000.

**4. Tests follow the code:** a target-independent change gets a `gcc.dg/` (or
`g++.dg/`, `c-c++-common/`) test guarded by effective targets; a target's code generation
gets a `gcc.target/<dir>/` test.

---

## Host Gate (run first, every session)

```sh
sh .ai/bin/env-check.sh     # read-only
```
Obey the `policy=` line it prints. Every `configure`, `make`, test or compiler
command in any skill, workflow or template is conditional on it.

The policies, as `env-check.sh` decides them for rs6000 (Power hosts):

| Policy | Meaning | Allowed | Forbidden |
|--------|---------|---------|-----------|
| `NO_BUILD` | not a Power host, no PowerPC compiler | read, grep, edit, git, `bin/bz.py`, host-independent `contrib/` scripts | configure, make, bootstrap, `make check`, building a cross compiler, compiling tests |
| `COMPILE_ONLY` | not a Power host, PowerPC compiler already exists | the above, plus that compiler with `-S` on single files | configure, make, bootstrap, `make check`, running test binaries |
| `ASK_FIRST` | Power host | everything, after the user approves that specific action | starting any build or test run unasked |

- The host's own `gcc`/`cc` targets the host only. Never use it to check another target's code
  generation (on a non-Power host it cannot check rs6000).
- Never install packages or build a cross compiler unless the user asks.
- Forbidden step: do not attempt it and do not substitute something else. Write the exact commands under "Run on a <target> host:" (e.g. "Run on a Power host:") for the user, and continue with the work that is allowed.
- Never report a build or test as done unless it ran in this session. Record it as `NOT RUN (host)` in `TASK.md`.
- `ASK_FIRST`: ask once per action, naming the command. Approval of an incremental build does not cover a bootstrap or `make check`.
- Script unavailable: run `uname -sm`. Anything other than `ppc64le`, `ppc64` or `AIX` is `NO_BUILD`.
- `env-check.sh` knows Power hosts only. A build or test for any other target needs a host of
  that target or a cross compiler the user names: treat it as `NO_BUILD` until the user says
  otherwise, and hand over the commands. Never use a compiler for one target to check another.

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

Bug number from the working directory: when the prompt gives no number ("fix this bug",
"check bugzilla", "regression analysis"), take the nearest component of the current
working directory that is only digits, or `PR`/`pr` followed only by digits, as the GCC
Bugzilla number: `/home/kishan/fsf-work/125389` → 125389,
`/Users/kishan/IBM-Work/BugZilla/124889` → 124889, `.../PR123456` or `.../pr123456` →
123456, and also from a directory inside it (`.../125389/patched-gcc` → 125389). Any
other name with letters in it is not a GCC Bugzilla number. A number in the prompt wins over the
directory.

`IBM-<N>` (a component of the working directory, or in the prompt) is IBM's internal
Bugzilla bug N: https://bugzilla.linux.ibm.com/show_bug.cgi?id=N (e.g. `IBM-220884` →
`show_bug.cgi?id=220884`). It is not a GCC PR: never pass it to `bz.py`, which reads only
gcc.gnu.org. That Bugzilla needs an IBM login, so it cannot be fetched here: ask the user
for what it says (testcase, options, target, GCC PR if it mirrors one). Record the IBM bug
and its link in `TASK.md`. A GCC PR number found as well (in the prompt, the IBM bug, or a
directory such as `.../IBM-220884/125389`) is still fetched with `bz.py`. Record the number and where it came from in `TASK.md`; if the fetched summary
does not match the task, stop and ask.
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
- Fix every sibling: both comparison directions, every mode of the iterator, BE and LE, every word size (`-m32`/`-m64`), sibling patterns and builtins. A missed sibling counts as a bug the patch introduces.
- `.md` patterns: clobber every hard register written (carry, flags, condition registers), earlyclobber `=&` where needed, `can_create_pseudo_p ()` before `gen_reg_rtx` in splits, the ISA guard covers every emitted instruction. Each target's registers: its `<cpu>-` skills.
- "Impossible" means proven by code: a dominating check, or every caller checked with `git grep`. Not "callers never do that".

## Patch Philosophy

- One logical change per patch.
- Preserve backward compatibility unless explicitly breaking it.
- Document non-obvious decisions in comments at the point of use.
- Keep unrelated cleanups in a separate patch.
- Patches must bootstrap and pass regression tests before submission, on a host of the target they change (for a middle-end change, at least one target, and the targets listed under "Target Routing" step 3 where the user can test them). The bootstrap is the final check, done once ("Finishing Order" below). Under `NO_BUILD` that is the user's step: hand over the commands.

## Finishing Order (bootstrap last, notes after the patch)

1. **Develop and verify** with the fast checks only, as often as needed: incremental build
   (`make -C <build>/gcc`), the new test, the affected `.exp`, assembly or dump comparisons.
   No bootstrap at this stage: a bootstrap takes hours and proves nothing while the change
   is still moving.
2. **Confirm the change is correct:** the tests pass, the `sashiko-review` "Final check" is
   done and every Critical/High/Medium finding is fixed.
3. **Create the patch:** commit message (`commit-message`) and the patch itself (a commit,
   or `git diff` saved in the task workspace; commit only when the user asks).
4. **Write the patch notes** in `.ai/work/<task-name>/notes/` (`patch-notes` skill): what
   changed, why each change was needed, tests, what was validated and what was NOT RUN.
5. **Bootstrap and full regression test, last** (`workflows/bootstrap.md`), once, on the
   final code. Then record the result in the notes, `TASK.md` and the commit message's
   testing paragraph.

If the code changes after the bootstrap (a review finding, a v2), repeat from step 1 on the
new code and bootstrap again at the end; never bootstrap an intermediate version. The Host
Gate applies to every build and test step.

---

## Testing Philosophy

- Every functional change requires at least one new DejaGnu testcase.
- Tests live where "Target Routing" step 4 puts them: `gcc.target/<dir>/` for a target, `gcc.dg/` and friends for target-independent code.
- Tests must be self-contained and not depend on external state.
- Use `dg-require-effective-target` to guard ISA-specific tests.
- Use `scan-assembler` to verify code generation; use execution tests for correctness.
- A test that can be compile-only should be compile-only.
- A test added for a fix fails without the fix: its scan cannot match the old output.
- A PR test names the PR before the code: `/* PR <component>/NNNNNN */` (`target` for backend bugs).
- Results that depend on type size or endianness carry a selector (`lp64`, `ilp32`, `le`, `be`).

## Documentation Philosophy

- Every new user-visible builtin requires an entry in `gcc/doc/extend.texi`.
- Every new option requires an entry in `gcc/doc/invoke.texi`.
- Follow existing Texinfo formatting exactly (spacing, node structure, the form of adjacent entries).
- Keep documentation in sync with implementation in the same patch.

---

## Default Development Workflow

0. Run the Host Gate check.
1. Read `repo-map.md` to locate relevant files; route the task ("Target Routing") and load the `<cpu>-target` skill of each target it touches.
2. Search the repository for similar existing implementations before writing new code.
3. Read only the functions needed — not entire files.
4. Load only the skills relevant to the current task, plus `sashiko-review` for any code change; read the Sashiko notes `INDEX.md` maps the files you will change to.
5. Before editing, list in `TASK.md` the siblings the change must cover (modes, directions, BE/LE, word sizes, sibling patterns and builtins) and, for target-independent code, the targets it can reach.
6. Implement the minimal correct change, applying the `sashiko-review` "While writing" rules; record each invariant you rely on with the code that proves it.
7. Write or update the testcase.
8. Update documentation if required.
9. Verify with incremental builds and the affected tests only, as the Host Gate allows (otherwise list the commands for the user); no bootstrap yet.
10. Run the `sashiko-review` "Final check"; fix its findings and re-verify.
11. Create the patch: commit message (`commit-message` skill) and patch.
12. Write the patch notes in `.ai/work/<task-name>/notes/` (`patch-notes` skill).
13. Last: bootstrap and full regression test, once, on the final code (`workflows/bootstrap.md`); record the result in the notes and the commit message. ("Finishing Order")

---

## General Rules

- Search before asking. Inspect the repository before making assumptions.
- Read only what is needed. Prefer `FindSymbol` and `grep` over full file reads.
- Never modify `AGENTS.md`, skills, templates, or workflows for a specific task.
- All task-specific notes go in `.ai/work/<task-name>/`; the after-patch notes go in its `notes/` subdirectory.
- When a result is uncertain, re-inspect the source.
