# reference/

Third-party reference material, read on demand. Never load a whole directory.

## sashiko-gcc/

The GCC review material of Sashiko (https://github.com/sashiko-dev/sashiko), an
open-source LLM patch reviewer: the parts that help write and review GCC code. Copied unmodified from its
`projects/gcc/prompts/` by `bin/sashiko-sync.py`; the source commit and the GCC
revision the code notes describe are recorded in `sashiko-gcc/INDEX.md`.

Copyright The Linux Foundation and its contributors. Licensed under the Apache License,
Version 2.0; see `sashiko-gcc/LICENSE`. The rest of this repository is under the
GNU GPL v3 (`../LICENSE`).

| Path | What it is |
|------|------------|
| `sashiko-gcc/INDEX.md` | GCC source path or symbol → the notes to read |
| `sashiko-gcc/procedure/` | Review procedure: what to hunt, severity, false positives, reply format (`skills/sashiko-review` adapts it) |
| `sashiko-gcc/maintainers/` | Conventions per area: general, RTL/backends, middle-end, testsuite, C/C++ front ends, libstdc++ |
| `sashiko-gcc/notes/` | Code notes for GCC trunk: contracts and known pitfalls per component (middle-end, front ends, libraries, other targets) |

Not copied: the GCC 16 notes set, the agenda files used to generate notes, the notes
profile and manifests, and the benchmarks.

These files outrank the framework's own skills when they disagree ("Order of
authority" in `../AGENTS.md`); only the GCC source tree outranks them.

Rules for using it:
- Code notes describe one GCC revision. The source tree is authoritative: verify a
  note against the code before relying on it, and never use a note to excuse a
  suspected bug.
- There are no code notes for `config-rs6000`; for rs6000 the `skills/` hold the rules.
- To update: `python3 bin/sashiko-sync.py <sashiko-checkout>`, then review the diff and
  carry changes in `procedure/` or `maintainers/` into the skills.
