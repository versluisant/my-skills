---
name: skeleton
description: Use for /skeleton on a Linear issue after /architect. Writes a walking skeleton in the repo (real calls, stubs at the deepest layer) and its contract tests. No implementation.
---

1. Read the Linear issue, switch to its branch and update it from main.
   Read the spec linked in the issue and the architecture page it links to.
   If the issue came from a split, its spec is docs/specs/<name>.<issue-id>.md: build only its rules and its modules.
   Do not change the modules its spec gives to other issues.
   Say in a few lines what this issue adds. Stop and wait for my "ok".
2. Write a walking skeleton of the change in the repo, in the project's language and conventions:
   - every new file and folder the structure needs, in its final place
   - the interfaces: data types, function and method signatures, endpoints and agent tools, error types, analytics events
   - real calls through every layer: the UI calls the real endpoint, the endpoint calls the real service, the agent calls the real tool
   - only the deepest layer is a stub: it returns fixed sample data of the right shape, and one example of each error from the spec
   It must compile and run: I can open the page or call the endpoint and see the sample data.
3. In the vas:qa-writer subagent, write the contract tests from the spec and the skeleton only:
   - one or more per rule ID of this issue, named with the ID
   - an input, then the output or the error; never how the code works inside
   - backend interfaces, agent tools and UI pages (given this response, the page shows this)
   Run them and report which fail against the stubs.
4. Run /align. Apply the "fix" gaps it reports. Show me the "decide" gaps.
   Stop and wait for my "ok". Commit the skeleton and the tests. Do not implement the logic.
