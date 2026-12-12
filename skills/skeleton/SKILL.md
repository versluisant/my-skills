---
name: skeleton
description: Use for /skeleton on a Linear issue after /architect. Writes the contracts of one step (data, API or frontend) as interfaces that throw "not implemented", a review page, and tests. No fake data, no logic.
---

How to write: plain words, short sentences.

1. Read the Linear issue, switch to its branch and update it from main.
   Read the spec linked in the issue and the architecture page it links to.
   If the issue came from a split, its spec is docs/specs/<name>.<issue-id>.md: build only its rules and its modules.
   Do not change the modules its spec gives to other issues.
   Say in a few lines what this issue adds and which of the three steps it needs. Stop and wait for my "ok".
2. One step per run, in this order: data, then API, then frontend.
   A step starts only after the step before it is approved.
   Skip a step the issue does not need (for example, no data change: start at API).
3. Frontend only: first draw each screen in the look of the live app, with an action table (You do / It calls / You see),
   using only approved API contracts. No React. Put it on the review page (step 4) and wait for my "ok" before any code.
   Data and API start here: the contracts are the review.
   Write the contracts of the step in the repo, in the project's conventions.
   The layers must follow the project's technical documentation (docs/development/): read it first, use its layers, names and file rules.
   - Data = the database and the repository.
     Tables and migration, entity types, repository function signatures, history event types.
   - API = the service, the controller, the route and the MCP tool. Each layer is built on the layer below it.
     - The service has its model types and function signatures. Each function has a comment: what it calls, in what order,
       and which error it throws for which rule ID. The body throws "not implemented".
     - The controller, route and tool have the input, output, errors and who may call.
   - Frontend = the UI client, the hook and the page. Written only after the screens are approved.
     The client and hook have their types and function signatures, built only on approved API contracts.
   Every function body throws "not implemented". No fake data, no business checks.
   Existing behavior keeps working. If a changed interface breaks old tests, update them.
4. Write one review page next to the spec (for the frontend: before step 3's code), grouped by operation. I review the page, not the code.
   The page is for review only. It is not kept in sync afterwards.
   - Data: each model with the operations that use it; later users get one line each.
     Database changes as HTML tables: the existing table, with the added columns marked.
   - API: one block per operation: input, output, errors, who may call, and one line "service does: calls X, then Y; throws Z (rule)".
   - Frontend: a picture of each screen in the look of the live app, and an action table (You do / It calls / You see).
     No React in the review.
   The page also lists the test cases of the step:
   - Data: repository tests on the real test database. They cover the right rows, isolation between organizations,
     order only if the contract promises it, refusals (unique, in use), history events written, all-or-nothing,
     and concurrent creates. Constraints are tested through behavior. Speed indexes are not tested.
   - API and frontend: one or more per rule ID of this issue, named with the ID.
   Stop and wait for my "ok".
5. After my "ok", in the vas:qa-writer subagent, write the tests from the approved contracts only.
   An input, then the output or the error; never how the code works inside. Data tests go through repository functions.
   Run them and report which fail.
6. Run /align. Apply the "fix" gaps it reports. Show me the "decide" gaps.
   Stop and wait for my "ok". Commit the contracts and the tests. Do not implement the logic.
