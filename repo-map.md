# Repository Map — GCC

Quick reference for locating code. All paths relative to repository root.
Use this before searching the repository. Target-specific maps are in each target's
`<cpu>-target` skill (rs6000: `rs6000-target`); see "Target Routing" in `AGENTS.md`.

---

## Backends (`gcc/config/<cpu>/`)

`<cpu>` is the `cpu_type` `gcc/config.gcc` assigns to a triplet (`powerpc*-*-*` → `rs6000`,
`x86_64-*-*` → `i386`). Most backends have the same core files:

| File | Purpose |
|------|---------|
| `<cpu>.cc` | target hooks, costs, RTL helpers |
| `<cpu>.h` | target macros, register classes |
| `<cpu>.md` | top-level machine description (includes the others) |
| `predicates.md`, `constraints.md` | operand predicates and constraint letters |
| `<cpu>.opt` | `-m` options |
| `<cpu>-protos.h` | prototypes exported to the rest of GCC |
| `gcc/common/config/<cpu>/` | option handling shared with the driver |
| `libgcc/config/<cpu>/` | runtime library support |

Files directly in `gcc/config/` (`linux.h`, `elfos.h`, `darwin.cc`, ...) are OS or shared
code used by several targets: `tm_file` in `gcc/config.gcc` says which.

---

## Compiler Middle-End

| File | Purpose |
|------|---------|
| `gcc/optabs.cc` | Optab infrastructure: mapping operations to instruction patterns |
| `gcc/optabs.def` | Optab definitions |
| `gcc/optabs-tree.cc` | Tree-level optab interface |
| `gcc/recog.cc` | Instruction recognition, constraint checking |
| `gcc/ira.cc` | Integrated Register Allocator (top level) |
| `gcc/ira-costs.cc` | IRA cost computation |
| `gcc/ira-build.cc` | IRA allocno/region construction |
| `gcc/ira-conflicts.cc` | IRA conflict graph |
| `gcc/ira-color.cc` | IRA coloring |
| `gcc/combine.cc` | Instruction combiner |
| `gcc/simplify-rtx.cc` | RTL simplification and canonicalization library |
| `gcc/lra.cc` | LRA (Local Register Allocator) top level |
| `gcc/lra-constraints.cc` | LRA constraint satisfaction |
| `gcc/lra-coalesce.cc` | LRA coalescing |
| `gcc/lra-remat.cc` | LRA rematerialization |
| `gcc/expmed.cc` | Expand medium-level operations |
| `gcc/expr.cc` | RTL expression expansion |
| `gcc/emit-rtl.cc` | RTL emission utilities |
| `gcc/rtl.h` | RTL data structure definitions |
| `gcc/rtl.def` | RTL operation definitions |
| `gcc/passes.def` | Pass registration |
| `gcc/target.def` | Target hook definitions |
| `gcc/targhooks.cc` | Default target hook implementations |

---

## Test Suite

| Path | Purpose |
|------|---------|
| `gcc/testsuite/gcc.target/<dir>/`, `g++.target/<dir>/` | Target tests (rs6000: `powerpc`) |
| `gcc/testsuite/lib/target-supports.exp` | `effective-target` keyword definitions |
| `gcc/testsuite/gcc.dg/`, `g++.dg/`, `c-c++-common/` | Target-independent tests |

---

## Documentation

| File | Purpose |
|------|---------|
| `gcc/doc/extend.texi` | Language extensions: builtins, attributes, pragmas |
| `gcc/doc/invoke.texi` | Compiler invocation: all options, one node per target for `-m` options |
| `gcc/doc/md.texi` | Machine description language reference |
| `gcc/doc/tm.texi` | Target macro and hook reference (generated from `target.def` + `tm.texi.in`; never edit) |
| `gcc/doc/rtl.texi` | RTL language reference |
| `gcc/doc/passes.texi` | Compiler pass documentation |
| `gcc/doc/gimple.texi` | GIMPLE IR reference |

---

## Useful Search Anchors

| What to search for | Where to grep |
|--------------------|---------------|
| Optab (e.g. `add_optab`) | `optabs.def`, `optabs.cc` |
| Internal function (e.g. `IFN_SAT_ADD`) | `internal-fn.def`, `internal-fn.cc` |
| Standard pattern name and its contract | `gcc/doc/md.texi`, node "Standard Names" |
| Target hook definition | `target.def` (`DEFHOOK`); a target's implementation: `#undef TARGET_` in `gcc/config/<cpu>/<cpu>.cc` |
| Which backends implement a pattern | `match-pd` skill, "every target" |
| Effective target keyword | `gcc/testsuite/lib/target-supports.exp` |
| Sashiko notes for a path | `.ai/reference/sashiko-gcc/INDEX.md` |
