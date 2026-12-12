---
name: architect
description: Use for /architect on a Linear issue whose spec is approved. Gives the overall architecture. If the work is several features, splits it into one Linear issue per feature. No code.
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

2. After my "ok":
   - One feature: save the page as docs/specs/<name>.architecture.html and commit. The next step is /skeleton.
   - Several features: split the work into one Linear issue per feature, under the original issue. Each issue:
     - leaves the product working when it is released
     - changes no code that another issue changes
     - names its rule IDs; every rule ID is in exactly one issue
     - is marked "needs nothing" or "needs <issue>". Its skeleton starts only after the issues it needs are merged to main.
     Write one spec per issue, docs/specs/<name>.<issue-id>.md, with the goal in 2-3 lines and links to the parent spec and the page,
     its rules with IDs, edge cases, errors and definition of done (moved from the parent spec, not copied),
     the modules it changes, and one line about each other issue with the modules it changes.
     The parent spec docs/specs/<name>.md keeps the goal, the chosen approach, the business criteria and the list of issues with links.
     Link each issue spec in its Linear issue. Save the page as docs/specs/<name>.architecture.html. Commit.
