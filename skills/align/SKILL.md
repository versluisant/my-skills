---
name: align
description: Use for /align after /verify passes. Checks that the task's spec, ADR or walking skeleton, contract tests, QA document and code agree. Reports gaps, never edits.
---

Run this in the vas:align-checker subagent. Pass it the spec path and
the steps below, then show its report unchanged. If subagents are not
available, follow the steps yourself.

1. Every spec rule ID has a line in the Verification section and at
   least one contract test named with the ID.
2. Every analytics event in the spec and every continuity decision has
   a line in the Verification section.
3. If there is an ADR: every decision has a "Proved by:" line that names
   a real interface, and each interface in the ADR exists in the code
   with the same names, fields and types.
4. If there is both an ADR and a walking skeleton: they agree.
5. Contract tests test only through the interfaces, never how the code
   works inside.
6. Names and numbers agree everywhere: counts, keys, routes, tools.

Report: one line per gap, with the file and the line to fix.
No gaps: say "Aligned" and that the work is ready for a PR.
