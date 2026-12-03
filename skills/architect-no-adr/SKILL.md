---
name: architect-no-adr
description: Use for /architect-no-adr after a spec with a chosen approach is approved. Turns it into a structure, a walking skeleton in the repo and its contract tests. No ADR, no implementation.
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
5. Write a walking skeleton of the change in the repo, in the project's language and conventions:
   - every new file and folder the structure needs, in its final place
   - the interfaces: data types, function and method signatures, endpoints and agent tools, error types, analytics events
   - real calls through every layer: the UI calls the real endpoint, the endpoint calls the real service, the agent calls the real tool
   - only the deepest layer is a stub: it returns fixed sample data of the right shape, and one example of each error from the spec
   It must compile and run: I can open the page or call the endpoint and see the sample data.
6. In the vas:qa-writer subagent, write the contract tests from the spec and the skeleton only:
   - one or more per spec rule ID, named with the ID
   - an input, then the output or the error; never how the code works inside
   - backend interfaces, agent tools and UI pages (given this response, the page shows this)
   Run them and report which fail against the stubs.
   Stop and wait for my "ok". Do not implement the logic. The next step is /qa.
