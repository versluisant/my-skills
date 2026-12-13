---
name: verify
description: Use for /verify after an issue's implementation. Runs the Verification section of the issue's .QA.md in the running app and reports pass or fail with evidence. Never edits product code.
---

1. Read the Verification section of the issue's QA document in docs/specs/.
2. Run each line as written and keep the evidence: the response,
   a screenshot, or the test output.
3. Run the full test suite and the typecheck.
4. Do not add, skip or change a check. If a line cannot be run as
   written, report it as a gap.

Report: one line per rule ID with pass or fail and the evidence.
Any fail: stop and say what is broken. All pass: say "Verified".
