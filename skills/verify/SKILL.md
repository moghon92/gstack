---
name: verify
description: Prove the branch matches its spec by running every check, tracing each FR scenario to a passing test, and turning gaps into tasks.
disable-model-invocation: true
---

# Verify

Prove that the branch does what `.gstack/specs/<capability>/spec.md` says, using **evidence**: a command's output or a `file:line`. A ticked box in `tasks.md` is a claim, not evidence. A check you skipped or couldn't run counts as not passed.

Verify edits no code and no spec text. It only appends to `tasks.md`, sets the spec's `Status:` line, and commits those two edits.

## 1. Run every check

Find the commands in `pyproject.toml`, the Makefile and the CI config, then run all of them. For Python: the test suite, `ruff check`, `ruff format --check` and `pyright`. For other stacks, run their equivalents. Also run every `Checked by` command in `.gstack/CONSTRAINTS.md`.

Record each one as `command → exit code → one-line result`. A failure is CRITICAL. A check that couldn't run is NOT VERIFIED, with the reason. NOT VERIFIED blocks **Converged** unless the user waives it; record a waiver under `## Waivers` in `tasks.md` as `<check>: <reason> (waived by user, <date>)`. A waived check is reported but no longer blocks.

## 2. Trace requirements

For every FR and every one of its scenarios, find the test that exercises it at the agreed seam. Tests from `/implement` are named after the FR, e.g. `test_fr001_…`. Cite the test's `file:line` and confirm it ran and passed in step 1. Give each scenario one status:

- **covered:** a passing test exercises exactly this scenario.
- **partial:** a test exists but misses part of the scenario (a THEN clause, the error path, a value).
- **missing:** no test.
- **contradicts:** the code does something the scenario rules out.

For requirements removed on this branch (compare with `git diff <base> -- <spec path>`, where `<base>` is the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, else `main`, else `master`; if none exists, the root commit)), check that the behavior is actually gone.

Also trace each `SC-###` to the test, command or observation that measures it; one with nothing is WARNING. For each NFR in `.gstack/architecture/architecture.md` that this change affects, run its **Checked by** command if it can run locally; record the rest (alarms, load tests against deployed stacks) as NOT VERIFIED with why. Turn each Edge Case listed in the spec into a check the same way.

**At a checkpoint** (tasks remain unticked), trace only the FRs of ticked tasks. FRs whose tasks are still open are reported as `not built yet`, not as gaps.

## 3. Check coherence

- The code follows `design.md`: modules, seams, contracts and error shapes.
- Names in code use the terms in `.gstack/GLOSSARY.md`.
- **unrequested:** behavior in the diff that traces to no FR and no logged assumption.

## 4. Live evidence (when available)

If the project has a `.claude/skills/verify-<app>/` skill, use it for each feature this branch touches: launch, doctor, drive, collect evidence. Record where the evidence was saved.

## 5. Report

```markdown
| ID | Check | Status | Evidence | Severity |
|---|---|---|---|---|
| FR-001 / "expired token" | trace | covered | tests/test_auth.py:42 | none |
| FR-002 / "empty cart" | trace | partial | tests/test_cart.py:17 (THEN total=0 not asserted) | WARNING |
| CHK | pyright | failed | `pyright` → 1, 3 errors | CRITICAL |
```

- **CRITICAL:** a failing check, an FR that is missing or contradicts, or a `design.md` invariant whose guard isn't built.
- **WARNING:** partial, unrequested, or drift from the design.
- **SUGGESTION:** anything else worth fixing.

When you're unsure of a finding, give it the lower severity and say why.

## 6. Gaps become tasks

A **gap** is any CRITICAL or WARNING finding, or an unwaived NOT VERIFIED. SUGGESTIONs stay in the report only.

- **If there are gaps:** append each one to `tasks.md` as a task in the plan format, tagged with its status: `(missing)`, `(partial)`, `(contradicts)`, `(unrequested)`, `(drift)` or `(check)`. Failed checks with no FR use `[setup]`, e.g. `T014 [setup] (check) Make ruff format --check pass`. Each run that adds tasks starts a new `## Phase N: Convergence`, N being the next phase number. Skip a gap an open task already covers. In each task's Files, list every file that references the symbols involved, tests included. Only append; never edit existing tasks. Commit the change as `chore: verify adds convergence tasks`, then point the user to `/implement`.
- **If there are none:** leave `tasks.md` byte-for-byte unchanged, report **Converged**, set the spec to `Status: implemented`, commit that as `chore: verify marks <capability> implemented`, and point the user to `/review`.
