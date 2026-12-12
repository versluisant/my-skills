---
name: architect
description: Use for /architect on a Linear issue whose spec is approved. Gives the overall architecture, then splits the work into the smallest Linear issues that can each be released alone. No code.
---

How to write: plain words, short sentences. Diagrams go in an HTML page next to the spec. Never draw diagrams in the console.

1. Overall architecture.
   Read the Linear issue, switch to its branch and update it from main, open the spec linked in the issue.
   If the spec has no chosen approach, stop and tell me to run /spec-first.
   Trace every system the change touches. Then say, in one short page:
   - what is new, and which modules it touches
   - who may do what
   - what it breaks and how it fails
   - how to turn it off if it breaks: a feature flag, or why none is needed (for example, nothing calls it yet).
     Do not plan a revert: by the time something breaks, other commits are on top of it. Turn it off, then fix forward.
   - what verification needs (running app, sign-in, test data); a missing piece is a separate issue, done first
   - the size: one task, or several issues. Split only when each part is a feature a user can use alone, with its own value.
     Never split one feature into technical parts. A big feature stays one task: its work goes in steps (data, API, frontend),
     each with its own skeleton and implementation.
   Check it against these rules, and name any it breaks and why:
   - each piece of state has one owner. For each new thing, say who owns it, the other possible owner, and why not.
     Do not write code for flexibility.
   - each task has one way to do it
   - callers need to know the least
   - DRY: each piece of knowledge (a rule, a check, a format) is written in one place
   - YAGNI: nothing for later; only what the spec uses in this release
   No table columns, indexes, migrations or library names.
   Stop and wait for my "ok".

2. After my "ok", split the work.
   If it is one task, do not split: the original issue is the task. Save the page as docs/specs/<name>.<size>.architecture.html,
   rename the spec to docs/specs/<name>.<size>.md, commit. Say: this is one base issue: I approve its skeleton, then the implementation runs,
   and I switch to another task. Stop here.
   Each issue will get its own /skeleton, in steps (data, API, frontend). I approve each step as a PR, then its implementation runs. The main job of this step is a split where no two issues overlap,
   so their skeletons can be written in parallel and I approve each one without waiting for one design of everything.
   Split the work into the smallest Linear issues that can each be released on its own, under the original issue:
   - each issue leaves the product working when it is released
   - no two issues change the same code; if two need the same code, it is one issue, or a shared issue that comes first
   - each issue names its rule IDs; every rule ID belongs to exactly one issue
   - the order: mark each issue "base" (needs nothing) or "needs <issue>". An issue's skeleton starts only after the issues it needs
     are merged to main. Approved contracts are not enough.
     Base issues need nothing from each other, so I can approve their skeletons one after another while the implementations run.
   - each issue that changes existing behavior ships behind a feature flag when it can, off until the change is complete.
     A data model or contract change cannot: say so, and say how it is fixed forward.
   Write one spec per issue, docs/specs/<name>.<issue-id>.md, so an agent working on one issue does not touch another:
   - the whole: the goal in 2-3 lines, and links to the parent spec and the architecture page
   - this issue: its rules with their IDs, edge cases and errors, and its definition of done, moved from the parent spec
   - the modules it changes
   - the other issues: one line each, with the modules they change; this issue must not change those
   Move the rules, do not copy them: the parent spec docs/specs/<name>.md keeps the goal, the chosen approach,
   the business criteria, the list of issues with links to their specs, and the work order.
   Write the work order in the parent spec and on the page, so I know in advance what happens and when. Each line says:
   the issue, base or needs <issue>, the steps its skeleton needs (data, API, frontend), and what I do.
   Use this pattern: "I approve the skeleton, then the implementation runs, and I switch to the next issue that is ready."
   Show the moments in time. Example: 1. I approve A. A is implemented. 2. I approve B. B is implemented.
   3. A is merged: A1 and A2 start their skeletons, in parallel. 4. B is merged: B1 starts its skeleton.
   Link each issue spec in its Linear issue. Save the page as docs/specs/<name>.architecture.html. Commit.
