---
name: patch-submission
description: Format, verify and mail a GCC patch to gcc-patches (subject tags, versions, pings, series, testing statement, ChangeLog check).
---
# Skill: patch-submission

Use after the commit exists and has passed the `sashiko-review` final check, the patch
notes are written (`patch-notes`), and the bootstrap and regression test ran last on the
final code (`AGENTS.md`, "Finishing Order").
Message body rules: `commit-message` skill.

## Subject
`[PATCH] <prefix>: <title> [PR<n>]` — the same prefix as the commit subject (`commit-message`)

| Case | Tag | Thread |
|------|-----|--------|
| New version | `[PATCH v2]` | new thread; list changes since v1 |
| Series | `[PATCH 1/3]` | replies to `[PATCH 0/3]` cover (cover is not committed) |
| No reply | prefix `[PING n]` | reply in the same thread |

## Email body
- What and why. One logical change per patch; split refactor from fix.
- Testing line: `Bootstrapped and regtested on <triplet> with no regressions.`, one per target that ran. Write it only if that run happened, on this exact patch; otherwise leave `<TESTING: to be filled by user>`. A change after the bootstrap needs a new bootstrap before this line is true. Add a big-endian triplet when the change is endian-sensitive and the target has both.
- Non-target change (middle-end, match.pd, combine): test on ≥2 architectures, including the targets listed under `AGENTS.md` "Target Routing" step 3 where possible; name the ones tested.
- Branch, if not trunk.
- Body wrap 72. ChangeLog lines: checker limit 100, keep ≤80.

## ChangeLog block
```
gcc/ChangeLog:
	PR <component>/<n>
	* config/<cpu>/<file>.md (<pattern>): New
	define_insn.

gcc/testsuite/ChangeLog:
	PR <component>/<n>
	* gcc.target/<dir>/pr<n>.c: New test.
```
- Indent is one TAB. Paths relative to the ChangeLog's directory.
- PR component = Bugzilla component: backend bugs are `target`, never the backend's name.
- Optional author line before the block: `YYYY-MM-DD  Name  <email>`.

## Commands
Aliases missing or Python modules missing: see `contrib-git-tools` skill. Never send mail
or run the interactive customization script yourself; give the commands to the user.
```sh
git gcc-commit-mklog                  # commit with generated ChangeLog skeleton
git gcc-verify                        # check HEAD message (git_check_commit.py)
git gcc-style                         # GNU style check of HEAD
git format-patch -1
git send-email --to=gcc-patches@gcc.gnu.org --cc=<maintainer> 0001-*.patch
```
Maintainers: `grep -n '<area>' MAINTAINERS` (a target: `grep -n '<cpu>.*port' MAINTAINERS`; rs6000: `rs6000-target`).
Backport: `git gcc-backport <hash>` (= `cherry-pick -x`), retest on the branch.

## Sashiko findings
GCC maintainers recommend addressing Sashiko's findings before they comment. For each finding on your patch:
- Valid: fix it, re-run the `sashiko-review` final check, post `[PATCH v2]` listing the change.
- False positive: reply with the code that rules it out (file, function, the lines), not with "it's harmless".
When given the earlier versions, Sashiko checks v2 against v1 feedback: a v1 concern left unaddressed is raised again.
