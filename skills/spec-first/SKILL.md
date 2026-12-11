---
name: spec-first
description: Use for /spec-first on an accepted Linear issue. Confirms the understanding, checks it against what is already built, chooses the approach and writes a spec with rule IDs, business criteria and a definition of done. No size, no architecture, no code.
---

The goal is to ship as fast as possible. Prefer the smallest version that is still useful.

How to write: so I can hold the feature in my head and picture it.

- Plain words, short sentences, no jargon I did not use.
- Show one concrete example: who does what, step by step, and what they see.
- Do not draw diagrams in the console. If a picture would really help, offer an HTML page.
- Tables to compare. Lists for steps. No long paragraphs.

Start from the Linear issue I name. It is accepted, but it may not be fully shaped: steps 1-4 find and fill what is missing.
Work on the issue's git branch (Linear gives its name). The spec is written to git. Shaping stays in the issue.

1. Read the issue, then the code related to it. Do not report the code. Use it in steps 2 and 3.
   If there is no related code, say so in one line.
2. Say how you understand the request:
   - goal: one sentence
   - who it is for, what problem it solves for them, what changes for them after it ships
   - what is in scope and what is out of scope, in 2-3 sentences
3. Check it against what is already built: list what the request contradicts, duplicates, or could break.
   Mark what the issue does not answer: what goes wrong today without it, who exactly, what is out of scope.
4. Ask at most 5 questions: only those where a different answer changes the understanding most. Everything else is your [default].
   Stop and wait for my answers and "ok".
   If my answers change the problem, the scope or a decision, update the issue description in Linear.
5. Approaches: show the real ones in one table: how each works for the user in 1-2 lines, and what I gain and lose. No technical design: that belongs to /architect.
   Check facts you are not sure of first. Discuss them with me one question at a time until one is left.
6. Write the spec: operations in plain words, with rules, edge cases and errors for each.
   Behavior only. Where my description is silent, pick the simplest common default and mark it [default].
   Give each rule a short ID (e.g. HV-01).
   YAGNI: cut every rule, field, option or control that nothing uses in this release, even a disabled one.
   The spec does not mention later work. Later work is its own Linear issue in Triage.
7. Business criteria: how we know it did what the business wanted, in numbers or observable facts, and the events that prove it, in words.
8. Definition of done: one line per rule ID.
9. Stop and wait for my "ok". Then save it as docs/specs/<name>.md, with no size in the name: /architect adds the size.
   It holds the issue link, the chosen approach, what was cut, the spec, the business criteria and the definition of done.
   Commit it on the issue's branch. Link the file in the issue.

No size, no parts of the system, no data flows, no types, no tests, no environments. Those belong to /architect.
