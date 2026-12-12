---
name: skeleton
description: Use for /skeleton on a Linear issue after /architect. Writes one step (data, API or frontend) as real code: interfaces and models only, bodies throw "not implemented". Opens a PR into the task branch for my approval. No logic.
---

How to write: plain words, short sentences.

1. Read the Linear issue and the spec and architecture page it links to.
   Switch to the task branch (from main; create it if it does not exist) and update it from main.
   If the issue came from a split, its spec is docs/specs/<name>.<issue-id>.md: build only its rules and its modules.
   Check that every issue this one needs is merged to main. If not, name the missing issue and stop.
   Say in a few lines what the next step adds. Stop and wait for my "ok".
2. The work goes in steps, in this order: data, then API, then frontend. Skip a step the issue does not need.
   Each step: skeleton, my approval, implementation. The next step's skeleton starts only after the implementation of the step before it.
   This skill does one skeleton per run.
3. Frontend only: first show each screen in the look of the live app, with an action table (You do / It calls / You see),
   using only approved API contracts. No React. Wait for my "ok" before any code.
4. Write the skeleton as real code, in the project's conventions.
   The layers must follow the project's technical documentation (docs/development/): read it first, use its layers, names and file rules.
   - Data = the database and the repository: table files, entity types, repository function signatures, history event types.
   - API = the service, the controller, the route and the MCP tool, each built on the layer below.
     Each service function has a comment: what it calls, in what order, and which error it throws for which rule ID.
   - Frontend = the UI client, the hook and the page.
   The skeleton has only interfaces and models. Every body throws "not implemented".
   Texts that need real wording (error messages, tool descriptions) are short placeholders.
   Not in the skeleton:
   - logic, fake data, business checks
   - a migration applied to any database. A new column that old code does not fill stays optional until the implementation.
   - changes to old tests. Count the ones the change will break; the implementation fixes them.
   Existing behavior keeps working.
5. Run /align. Apply the "fix" gaps it reports. Keep the "decide" gaps for the PR text.
6. Open a PR from a step branch (<task-branch>/skeleton-<step>) into the task branch. Do not merge it.
   End the chat message with a short reading list grouped by operation: the files to open, in order. It is a list, not a document.
   Write in the PR text: the "decide" gaps, and one line with the number of old test files that will break.
   Stop and wait. I approve and merge the PR.
7. After the merge, in the vas:qa-writer subagent, write the tests from the approved code only:
   one or more per rule ID of this issue, named with the ID; an input, then the output or the error; never how the code works inside.
   - Data: repository tests on the real test database. They cover the right rows, isolation between organizations,
     order only if the contract promises it, refusals (unique, in use), history events written, all-or-nothing,
     and concurrent creates. Constraints are tested through behavior. Speed indexes are not tested.
   Run them and report which fail. Do not implement the logic.
