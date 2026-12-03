---
name: align
description: Use for /align after /verify passes. Checks that the task's spec, ADR, QA document and code agree. Reports gaps, never edits.
---

Run this in the vas:align-checker subagent. Pass it the spec path and
the steps below, then show its report unchanged. If subagents are not
available, follow the steps yourself.

1. Every spec rule ID has a line in the Verification section and at
   least one test in the Tests section. Every test names its rule ID.
2. Every analytics event in the spec and every continuity decision in
   the ADR has a line in the Verification section.
3. Every ADR decision has a "Proved by:" line that names a real
   interface.
4. Each interface in the ADR exists in the code with the same names,
   fields and types.
5. Test names in the code match the Tests section.
6. Names and numbers agree everywhere: counts, keys, routes, tools.

Report: one line per gap, with the file and the line to fix.
No gaps: say "Aligned" and that the work is ready for a PR.
