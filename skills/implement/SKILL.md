---
name: implement
description: Work through .gstack/changes/<name>/tasks.md one task at a time, test-first at the agreed seams, with one commit per task.
disable-model-invocation: true
---

# Implement

Build the plan in `.gstack/changes/<name>/tasks.md` one task at a time, in order. Respect `Blocked by`. Tasks marked `[P]` still run one after another in this version.

Specified behavior is the contract. Build all of it, exactly as written. When you can't, stop and say so; never narrow it, defer it or simplify it quietly.

## The loop, for each task

1. **Read** the task, its FR and scenarios in the spec, and the relevant parts of `design.md`. State the task's scope in one line: what it changes and what it leaves alone.
2. **Red:** use the `tdd` skill at the task's seam. Each scenario's GIVEN/WHEN/THEN becomes a test named after it (e.g. `test_fr001_rejects_expired_token`). Run it. It must fail, and for the reason the scenario predicts.
3. **Green:** write the minimum code that passes. When the code touches a framework or SDK, use `source-driven-development`. Run the task's `Verify` command plus the project's type checker and linter.
4. **Assumptions:** anything you add that the spec didn't ask for (a field, a default, a retry, a dependency) goes under `## Assumptions` in `tasks.md` as `T00x: <what> (<why>)`, so the user can veto it.
5. **Tick and commit:** mark `[x]` only when the scenario tests pass and `Verify` is green. Commit once per task with the message `T00x [FR-###] <title>`, following `git-workflow-and-versioning`. Pushing is the user's job; the git guardrail hook blocks it.

## Stop and ask when

- the spec is ambiguous, or the task needs behavior or files outside its stated scope;
- a test owned by another task breaks;
- you can't get the test red for the predicted reason;
- two attempts at green have failed. Before a third, **attack the premise**: write down the one sentence both attempts assumed, then make an observation that would come out differently if that sentence were false.

Work you notice but that isn't in the task (scope creep) becomes a proposed new task in your report, never part of the current commit.

## Checkpoints and the end

At a `Checkpoint` line, stop: summarize the tasks done and the assumptions logged, and ask the user to run `/verify`. When every task is ticked, do the same.

## Common excuses

| Excuse | Reality |
|---|---|
| "The test is trivial, I'll write it after." | Red first proves the test can fail. A test that has never been red proves nothing. |
| "I'll handle the error path in a later task." | If the scenario is in this task, so is the error path. |
| "It's close enough to the spec." | Close enough is a quiet narrowing. Build it exactly or stop. |
| "I fixed something nearby while I was here." | Propose it as a new task. One task, one commit. |
