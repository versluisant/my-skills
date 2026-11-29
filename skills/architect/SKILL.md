---
name: architect
description: Use for /architect after a spec with a chosen approach is approved. Turns it into a structure, an ADR and an implementation document (interfaces, then tests). No implementation.
---

How to write: plain words, short sentences. Draw the structure and the main flow as diagrams in an HTML page, saved next to the spec as docs/specs/<task-name>.<size>.architecture.html. Never draw diagrams in the console.

1. Read the spec and its chosen approach. If the spec has no chosen approach, stop and tell me to run /spec-first.
2. List the non-functional points (scale, latency, cost, security) in 2-3 lines. Ask only about the ones that change the structure.
3. Propose the structure for the chosen approach:
   - parts and what each is responsible for
   - boundaries: what each part owns and must not know
   - data: where it lives, who writes it, who reads it
   - main flow, step by step
   - failures: a part is down, slow, or gets the same input twice
   - guards: how we see in production that it is broken (errors, alerts, health check)
   - how the non-functional points from step 2 are met
   Discuss it with me and stop and wait for my "ok".
4. Write an ADR: context, the chosen approach, the structure decisions, consequences. Mark the decisions that are hard to change later.
5. Start docs/specs/<task-name>.<size>.implementation.md with the Interfaces section: models, request and response DTOs, function signatures, error codes, and the exact analytics event names and properties from the spec's business criteria. Every error and edge case from the spec must be visible in it.
   Stop and wait for my "ok" on the interfaces.
6. Add the Tests section to the same document, written against the approved interfaces: one line per test, grouped by test file, named as the rule it checks. Do not write test files.
   Stop and wait for my "ok" on the tests. Do not implement.
