---
name: build-feature
description: Take a feature or fix from request to local commit using the designer, coder, tester and committer agents, with user approval before coding and before committing. Use when the user asks to run the crew or wants a change designed, built, tested and committed end to end.
---

# Build a feature with the crew

You coordinate. The agents cannot see this conversation or talk to the user, so give each one the goal, the relevant files, the approved plan and the previous agent's report.

1. **Scope.** Restate the goal in a sentence or two. Record `git status` so earlier uncommitted work stays separate. Ask only about choices that would change the result.
2. **Design.** If the change affects the UI, run `feature-crew:designer`. Otherwise skip it and say so.
3. **Plan.** Read the code and write a short plan: files, what changes in each, tests, risks. Show it and **wait for approval**.
4. **Code.** Run `feature-crew:coder` with the approved plan. If it reports that the plan does not fit, revise the plan and ask again.
5. **Test.** Run `feature-crew:tester` with the goal and the coder's report. Send real bugs back to the coder, then test again. After two failed rounds, stop and show the user what is failing.
6. **Commit.** Show the changed files, test results and proposed commit messages, and **wait for approval**. Then run `feature-crew:committer` with the exact file list. Do not offer this step while tests fail, unless the user knows and asks for it.

Run the steps in order, never in parallel: they share one working tree. For a small change, tell the user the full crew is not needed and offer to make the edit directly.

Finish with what changed, the test results, the commit hashes and anything left open. Pushing is up to the user.
