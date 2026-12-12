---
name: align
description: Use for /align, or when another skill runs it. Checks that a spec, its architecture, its issues, skeleton, tests and code agree. Reports each gap as "fix" or "decide" with a proposed fix. Never edits.
---

Run this in the vas:align-checker subagent. Pass it the spec file, the Linear issue and the steps
below, then show its report unchanged. If subagents are not available,
follow the steps yourself.

Pick the mode from what exists:

Plan mode (a spec and its architecture page, no skeleton yet):
1. Every rule ID in the spec has a place in the architecture.
2. The architecture has nothing the spec does not ask for.
3. The architecture does not contradict the existing code.
4. If the work was split: every rule ID is in exactly one issue spec and not in the
   parent spec, no two issues change the same modules, every issue spec is linked
   from the parent spec and from its Linear issue, and the order agrees with what
   each needs first.

Issue mode, before code (skeleton and tests exist, no implementation):
1. Every rule ID of the issue has a test case on the review page and at
   least one test named with the ID. The Verification section is written
   later by /qa: do not report it missing.
2. Every analytics event and every continuity decision of the issue is in
   the contracts. Check the Verification section only if it exists.
3. The skeleton changes only the modules the issue owns.
4. Contract tests test only through the interfaces, never how the code
   works inside.
5. Names and numbers agree everywhere: counts, keys, routes, tools.

Issue mode, after code (implementation commits exist after the skeleton):
1. All checks of "before code".
2. Compare the code with the skeleton commit named in the .QA.md: the
   interfaces are the same, existing contract tests are unchanged, only
   stub bodies changed.

My edits win. Compare each document with its last commit. If I changed
it, my version is correct: never propose to undo my change; propose
fixes in the other documents instead.

Report one line per gap:
- the file and the line
- "fix" if one side is clearly wrong, "decide" if both are reasonable
- the proposed fix: which document changes, and how
No gaps: say "Aligned".
