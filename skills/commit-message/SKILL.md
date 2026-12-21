---
name: commit-message
description: Write a GCC commit message for any target or the middle-end: subject with [PRn], body, tab-indented ChangeLog with PR <component>/N lines.
---
# Skill: commit-message

Sashiko (wins on conflict, `AGENTS.md`): `.ai/reference/sashiko-gcc/maintainers/general.md`.

## Purpose
Write GCC-quality commit messages that follow established GCC conventions
and are suitable for submission to gcc-patches@gcc.gnu.org.

## When to Use
- Before committing or posting a patch
- When writing the cover letter for a patch series

---

## GCC Commit Message Format

```
<subsystem>: <short summary> [PR<number>]

<body: motivation and overview>

<implementation details>

<testing description>

gcc/ChangeLog:

	PR <component>/<number>
	* <dir>/<file>.cc (<function>): <change description>.
	* config/<cpu>/<file>.md (<pattern>): <change description>.
	* doc/extend.texi (<node>): Document new builtin.

gcc/testsuite/ChangeLog:

	PR <component>/<number>
	* gcc.target/<dir>/<test>.c: New test.
```
Omit the `[PR…]` tag and `PR` lines when there is no Bugzilla PR.

---

## Rules

### Subject line
- Start with the subsystem: the target's prefix (`rs6000:`, `aarch64:`, `i386:`, ...; copy
  recent `git log` subjects for that directory), or `middle-end:`, `tree-optimization:`, `IRA:`, etc.
- Keep it short: under about 75 characters including the PR tag.
- If it fixes a PR, end with `[PR<number>]`.
- Use imperative mood: "Add", "Fix", "Implement", not "Added", "Fixed".
- Do not end with a period.
- Be specific: "<prefix>: Add <builtin>" or "<prefix>: Fix <what> on <condition>", not "<prefix>: Fix bug".

### Body
- First paragraph: state **what** changed and **why** (motivation). Sashiko checks the message against the diff: every claim must hold for the code, including every mode, endianness and word size it says it handles.
- Second paragraph (optional): state **how** it was implemented.
- Third paragraph: state **how** it was tested. Only what actually ran; never invent a bootstrap/regtest result (Host Gate, `AGENTS.md`). The bootstrap runs last, after the message and patch notes are written (`AGENTS.md`, "Finishing Order"): fill this paragraph in when it has run, or leave `<TESTING: to be filled by user>`.
- Separate paragraphs with blank lines.
- Wrap at 72 characters.
- Do not duplicate the ChangeLog entries in the body.

### ChangeLog entries
- One `ChangeLog:` section per directory that has its own `ChangeLog` file (`gcc/`, `gcc/testsuite/`, `libgcc/`, ...).
- Most compiler changes: `gcc/ChangeLog:` and `gcc/testsuite/ChangeLog:`.
- Format: `\t* <file> (<symbol>): <action>.`
- Use a tab (`\t`) for indentation — not spaces. The checker rejects spaces.
- PR line: `\tPR <component>/<number>`, where component is the Bugzilla component (`target` for backend bugs, never the
  backend name such as `rs6000`).
- Verify with `git gcc-verify` (see `patch-submission` skill).
- ChangeLog entries live only in the commit message; never edit the `ChangeLog` files (they are generated from commit messages).
- Use the actual function, pattern, or macro name as the symbol.
- For new files: `* <file>: New file.`
- For new tests: `* gcc.target/<dir>/<test>.c: New test.` (or `gcc.dg/...`).
- For documentation: `* doc/extend.texi (<node name>): Document ...`
- Actions: "New function.", "New pattern.", "Add case for ...", "Fix ...", "Document.", "Removed.", "Update to ...", "Handle ...".

---

## Example (an rs6000 commit, 9b8d4dd3ed3)

```
rs6000: Fix vec_permx wrong-code [PR125138]

The little-endian expansion of vec_permx modified the permute control
vector. When the same control vector was used by multiple vec_permx
calls, later calls used the modified value and produced incorrect
results.

Generate the negated control vector in a new pseudo register instead of
modifying the input operand.

gcc/ChangeLog:

	PR target/125138
	* config/rs6000/vsx.md (xxpermx): Use a temporary register for the
	negated control vector.

gcc/testsuite/ChangeLog:

	PR target/125138
	* gcc.target/powerpc/pr125138.c: New test.
```
(As committed, the headers read `gcc/` and `gcc/testsuite/` — both spellings are accepted — and a `YYYY-MM-DD  Name  <email>` author line precedes them.)

---

## Expected Output
A commit message in the exact format above, ready to paste into `git commit -F`
or the cover letter of a patch series.

---

## Common Pitfalls
- Missing ChangeLog entries (every changed file must be listed).
- Using spaces instead of tabs in ChangeLog entries.
- Exceeding 72 characters in the body without wrapping.
- Vague subject line ("Fix issue" instead of naming what was wrong and where).
- Describing implementation in the subject line (save details for the body).
- Forgetting `gcc/testsuite/ChangeLog:` when tests are added.
- Not mentioning the bootstrap/regression test result in the body.
- A message that claims more than the diff does (e.g. "for all vector modes" when one mode is handled).
- Explaining only what changed, not why it was wrong or needed.
