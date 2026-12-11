---
name: qa
description: Use for /qa after an issue's walking skeleton and contract tests are approved. Writes the issue's QA document. Never writes product code or tests.
---

Run this in the vas:qa-writer subagent. Pass it the spec file and the steps
below, then show its result unchanged. If subagents are not available,
follow the steps yourself.

1. Read the spec and the documents next to it with the same name prefix, the skeleton and its contract tests
   for a task, the project's instructions (CLAUDE.md, AGENTS.md and the
   documents they point to), and the repo's existing test and run setup.
   Read nothing from the conversation.
2. Write the QA document next to the spec, the same name with .QA.md:
   <name>.<size>.QA.md for one task, <name>.<issue-id>.QA.md for an issue from a split. It starts with a line
   "Skeleton: <commit hash>".

   Verification: one line per rule ID of the issue, per analytics event and per
   continuity decision.
   For each line, choose how to prove it in the running app: a call to
   the endpoint, a call to the agent tool, a scripted browser check, a
   screenshot, or a named contract test. Base the choice on the project's
   instructions and what the repo already has; say why in one line.
   Write exactly what must be seen for a pass.

   QA environments: the places the checks run. There can be several.
   For each one:
   - which verification lines and tests need it
   - what it needs: a running app, known data, a signed-in user, a
     token, analytics capture
   - status: ready / reuse with changes / must be built
   - what is reused, and what must be built with its size
   Only small additions belong here; a bigger gap means /architect missed it.
   Also say whether the project captures analytics automatically (page
   views, clicks, API and agent calls).
3. List any rule or criterion that cannot be verified from what exists.
4. Run /align. Apply the "fix" gaps it reports. Show me the "decide" gaps.

Return the file path, that list, and what must be built.
Then stop and wait for my "ok". I will likely edit the document.
After my edits, run /align again. Implementation starts only when it
passes. Commit. Do not implement.
