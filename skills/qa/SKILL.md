---
name: qa
description: Use for /qa after the ADR is approved. Writes the QA document (verification, tests, QA environments) from the spec, the ADR and the repo. Never writes code or tests.
---

Run this in the vas:qa-writer subagent. Pass it the spec path and the
steps below, then show its result unchanged. If subagents are not
available, follow the steps yourself.

1. Read docs/specs/<task-name>.<size>.md, the ADR, the project's
   instructions (CLAUDE.md, AGENTS.md and the documents they point to),
   and the repo's existing test and run setup. Read nothing from the
   conversation.
2. Write docs/specs/<task-name>.<size>.QA.md with three sections:

   Verification: one line per spec rule ID, per analytics event from the
   spec, and per continuity decision from the ADR.
   - Choose how to prove it in the running app: for example a call to
     the endpoint, a call to the agent tool, a scripted browser check,
     a screenshot, or a named test.
   - Base the choice on the project's instructions and on what the repo
     already has. Say in one line why you chose it.
   - Write exactly what must be seen for a pass.

   Tests: one line per automated test, each with its spec rule ID.
   - Test only through the interfaces in the ADR: an input, then the
     output or the error.
   - Do not test how the code runs inside: no internal calls, private
     functions, call order or mocks of our own code.
   - A test must still pass after any refactor that keeps the
     interfaces. If it would not, rewrite it or drop it.

   QA environments: the places the checks run. There can be several.
   For each one:
   - which verification lines and tests need it
   - what it needs, for example a running app, known data, a signed-in
     user, a token, or analytics capture
   - status: ready / reuse with changes / must be built
   - what is reused, and what must be built with its size
   Also check whether the project captures analytics automatically
   (page views, clicks, API and agent calls). If not, say so here.
3. List any spec rule the ADR does not let you verify or test.

Return the file path, that list, and what must be built.
Then stop and wait for my "ok". What must be built for the environments
is done before implementation. Do not implement.
