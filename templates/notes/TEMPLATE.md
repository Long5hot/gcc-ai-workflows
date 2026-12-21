# Patch Notes: <task-name> (v<N>)

<!-- Written after the patch is created (`patch-notes` skill). Not a task type:
     copy into .ai/work/<task-name>/notes/v<N>.md. Facts only. -->

## Patch

- Subject: <!-- [PATCH] <prefix>: <title> [PR<n>] -->
- Patch / commit: <!-- file name or hash -->
- Base revision: <!-- hash -->
- Changes since previous version: <!-- v2 and later only -->


## Problem

<!-- Bug or feature, PR number. Root cause in one sentence. -->


## Changes and why

<!-- One entry per file and function/pattern/test. -->

- `<file>` (`<function or pattern>`): <!-- what changed --> — why: <!-- what failed or was missing without it -->

Siblings covered: <!-- modes, endianness, word sizes, targets reached; why others need no change -->


## Alternatives rejected

-


## Tests

- `<test>`: <!-- what it checks; fails without the patch: yes/no (how checked) -->


## Validation

<!-- Every command that ran and its result; the rest as NOT RUN (host) with the command. -->

- Incremental build:
- New test(s):
- Affected `.exp`:
- Assembly / dump comparison:
- Bootstrap (last): <!-- result, host, triplet; or NOT RUN (host) -->
- Full regression test vs baseline:


## Open points

-
