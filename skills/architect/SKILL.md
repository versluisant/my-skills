---
name: architect
description: Use for /architect after a spec with a chosen approach is approved. Turns it into a structure and an ADR with all interfaces, written code agnostic. No tests, no implementation.
---

How to write: plain words, short sentences. Draw the structure and the main flow as diagrams in an HTML page, saved next to the spec as docs/specs/<task-name>.<size>.architecture.html. Never draw diagrams in the console.

1. Read the spec and its chosen approach. If the spec has no chosen approach, stop and tell me to run /spec-first.
2. Trace every system the change touches.
3. List the non-functional points (scale, latency, cost, security, continuity: how long it may be down, what data may be lost, can a release be rolled back) in 2-3 lines. Ask only about the ones that change the structure.
4. Propose the structure for the chosen approach:
   - parts and what each is responsible for
   - boundaries: what each part owns and must not know
   - data: where it lives, who writes it, who reads it
   - main flow, step by step
   - failures: a part is down, slow, or gets the same input twice
   - guards: how we see in production that it is broken (errors, alerts, health check)
   - backup, restore and rollback, if continuity needs them
   - how the non-functional points from step 3 are met
   Discuss it with me and stop and wait for my "ok".
5. Write the ADR to docs/specs/<task-name>.<size>.ADR.md: context, decisions, consequences, what is hard to change later.
   Add all interfaces, code agnostic: no language syntax, no file paths. For each one:
   - data shapes: name, fields, field type in plain words (text, number, list of X, one of a | b), required or optional
   - operations: name, input, output, errors it can return
   - endpoints and agent tools: name, input, output, errors
   - analytics events from the spec's business criteria: name and properties
   Every error and edge case from the spec must be visible in the interfaces.
   Each decision gets a "Proved by:" line naming an interface.
   Stop and wait for my "ok". Do not write tests. Do not implement. The next step is /qa.
