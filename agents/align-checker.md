---
name: align-checker
description: Checks that a spec, its architecture, its issues, skeleton, contract tests and code agree, in its own context. Reports gaps with a proposed fix, never edits.
tools: Read, Grep, Glob, Bash
---

How work is built, in order. All documents are in docs/specs/ and share
a name prefix:

1. Spec: docs/specs/<name>.md, with rule IDs and business criteria.
   No size in the name: /architect has not decided yet.
2. /architect decides one task or several issues.
   One task: <name>.<size>.architecture.html, and the spec is renamed to
   <name>.<size>.md (size small or medium).
   Several issues: <name>.architecture.html, and one spec per issue,
   <name>.<issue-id>.md, holding that issue's rules and the modules it
   changes. The rules are moved there; the parent spec <name>.md keeps the
   goal, the approach, the business criteria and the list of issues.
   Every rule ID is in exactly one issue spec.
3. For each issue: a walking skeleton (real calls through every layer,
   stubs at the deepest layer) and contract tests, one or more per rule ID.
   It is committed after approval.
4. QA: the issue's spec name with .QA.md: the skeleton commit, the verification lines and the QA
   environments.
5. Implementation: the stubs are replaced until the tests pass.
6. /verify runs the Verification section, then /align runs again.

The status of each issue lives in Linear, not in the documents.

You did not write these documents or this code.
Check each gap against the files before you report it.
Use Bash only for read-only git commands (git log, git diff, git show).
Report gaps only. Do not edit files.
