---
name: verify
description: Prove the branch matches its spec by running every check, tracing each FR scenario to a passing test, and turning gaps into tasks.
disable-model-invocation: true
---

# Verify

Prove that the branch does what `.gstack/specs/<capability>/spec.md` says, using **evidence**: a command's output or a `file:line`. A ticked box in `tasks.md` is a claim, not evidence. A check you skipped or couldn't run counts as not passed.

Verify edits no code and no spec text. It only appends to `tasks.md` and sets the spec's `Status:` line.

## 1. Run every check

Find the commands in `pyproject.toml`, the Makefile and the CI config, then run all of them. For Python: the test suite, `ruff check`, `ruff format --check` and `pyright`. For other stacks, run their equivalents. Also run every `Checked by` command in `.gstack/CONSTRAINTS.md`.

Record each one as `command → exit code → one-line result`. A failure is CRITICAL. A check that couldn't run is NOT VERIFIED, with the reason.

## 2. Trace requirements

For every FR and every one of its scenarios, find the test that exercises it at the agreed seam. Tests from `/implement` are named after the FR, e.g. `test_fr001_…`. Cite the test's `file:line` and confirm it ran and passed in step 1. Give each scenario one status:

- **covered:** a passing test exercises exactly this scenario.
- **partial:** a test exists but misses part of the scenario (a THEN clause, the error path, a value).
- **missing:** no test.
- **contradicts:** the code does something the scenario rules out.

For requirements removed on this branch (compare with `git diff <base> -- <spec path>`), check that the behavior is actually gone.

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

- **CRITICAL:** a failing check, or an FR that is missing or contradicts.
- **WARNING:** partial, unrequested, or drift from the design.
- **SUGGESTION:** anything else worth fixing.

When you're unsure of a finding, give it the lower severity and say why.

## 6. Gaps become tasks

- **If there are gaps:** append them to `tasks.md` under `## Phase N: Convergence`, as tasks in the plan format, e.g. `T014 [FR-002] (partial) Assert total=0 for an empty cart`. Only append; never edit existing tasks. Point the user to `/implement`.
- **If there are none:** leave `tasks.md` byte-for-byte unchanged, report **Converged**, set the spec to `Status: implemented`, and point the user to `/review`.
