---
name: implement
description: Work through .gstack/changes/<name>/tasks.md one task at a time, test-first at the agreed seams, with one commit per task.
disable-model-invocation: true
---

# Implement

Build the plan in `.gstack/changes/<name>/tasks.md` one task at a time, in order. Respect `Blocked by`. Tasks marked `[P]` still run one after another in this version.

Specified behavior is the contract. Build all of it, exactly as written. When you can't, stop and say so; never narrow it, defer it or simplify it quietly.

## Before the first task, and on resume

- Run `git status`. If there are uncommitted changes, diff them against `HEAD` and check them against the current task. Keep, finish or discard them, and say which and why.
- Commit any `tasks.md` or spec changes left uncommitted by `/plan` or `/verify` as `chore: update gstack plan` before starting a task.

## The loop, for each task

1. **Read** the task, its FR and scenarios in the spec, and the relevant parts of `design.md`. State the task's scope in one line: what it changes and what it leaves alone.
2. **Red:** use the `tdd` skill at the task's seam. Each scenario's GIVEN/WHEN/THEN becomes a test named after it (e.g. `test_fr001_rejects_expired_token`). Run it. It must fail, and for the reason the scenario predicts. If it passes at once because earlier work already covers it (expected when the Acceptance line says `(green-early)`), prove it can fail: break the code on purpose, watch the test go red, restore the code. Keep the backup outside the repo, and for Python run with `PYTHONPYCACHEPREFIX` set to a temp folder so stale bytecode can't fool you. Log `T00x: <test> green on arrival, proven by mutation (<what you broke>)` under Assumptions and carry on.
3. **Green:** climb the **reuse ladder** before writing anything: does it need to exist at all, then an existing helper, then the standard library, then a dependency already installed, and only then new code. When the task fixes a bug, find every caller of the code you touch and fix the cause once, in the shared code. Then write the minimum code that passes. When the code touches a framework or SDK, use `source-driven-development`. Run the task's `Verify` command plus the project's type checker and linter. If either isn't configured, log it under Assumptions and say so in your report; `/verify` will flag it.
4. **Refactor:** apply `tdd`'s refactor-on-green rule to the code this task wrote or touched, then re-run `Verify`, the type checker and the linter. Done when every function you wrote or changed has one job, its name states that job so a reader needs no look inside, and every check is green.
5. **Assumptions:** anything you add that the spec didn't ask for (a field, a default, a retry, a dependency) goes under `## Assumptions` in `tasks.md` as `T00x: <what> (<why>)`, so the user can veto it. A deliberate shortcut in the code also gets a `shortcut: <its limit>, <when to revisit>` comment where it lives.
6. **Tick and commit:** mark `[x]` only when the scenario tests pass and `Verify` is green. Commit once per task as `T00x [FR-###] <type>: <title>`, where `<type>` comes from `git-workflow-and-versioning` (e.g. `T004 [FR-006] feat: produce a statement`). List several FRs as `[FR-004, FR-005]`; tasks with no FR use their tag (`T000 [setup] chore: …`, `T005 [prefactor] refactor: …`). Pushing is the user's job; the git guardrail hook, if installed, blocks it.

## Stop and ask when

- the spec is ambiguous, or the task needs behavior or files outside its stated scope;
- a test owned by another task breaks;
- the test fails, but not for the reason the scenario predicts;
- a tool, dependency or service the task needs is unavailable (no network, not installed, no credentials);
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
| "It's green, so the function is fine." | Green proves behavior, not shape. Refactor before you tick. |
