---
name: review
description: Review the changes since a fixed point with three fresh-context reviewers (standards, tests, blast radius) and report their findings side by side. Findings only, no fixes.
disable-model-invocation: true
---

# Review

Review the branch's changes before the PR. Three reviewers each start in a **fresh subagent** so one doesn't color another, and their reports are shown separately. Review **reports findings; it changes no code**. Whether the code matches the spec is `/verify`'s job, so there is no spec reviewer here.

## 1. Pin the change

- **Fixed point:** what the user gave (a branch, commit or tag). Default: the merge-base with the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, else `main`, else `master`; if none exists, ask).
- **Diff:** `git diff --merge-base <fixed-point>` plus untracked files (`git ls-files --others --exclude-standard`). **Commits:** `git log <fixed-point>..HEAD --oneline`.
- Check that `git rev-parse <fixed-point>` resolves and the diff isn't empty, and note `git status --short`. Uncommitted edits aren't part of the change; say so if there are any.
- **Context:** the spec, `design.md` and `tasks.md` under `.gstack/` for this change, if they exist. If `/verify` hasn't reported **Converged**, say so at the top of the report.

## 2. Size check

Before spawning reviewers, measure the change:

Count changed code and test lines only, not `.gstack/` documents.

- ~100 changed lines is good, ~300 is acceptable for one logical change, ~1000 is too big. Also flag any file the change pushes past ~1000 total lines.
- A change that mixes refactoring with new behavior is two changes. Exceptions: an extraction inside a task that `design.md` asks for (for example, moving a rule to its one owner), and refactoring the code the task itself wrote (`tdd`'s refactor-on-green), are part of that task.

If the change is too big or mixed, report it first, with a split from this table, and ask whether to review it as is:

| Strategy | How | When |
|---|---|---|
| Stack | Land a small change, build the next on top of it | Sequential dependencies |
| By file group | Separate changes for areas needing different reviewers | Cross-cutting concerns |
| Horizontal | Shared code and stubs first, then the consumers | Layered architecture |
| Vertical | Smaller end-to-end slices of the feature | Feature work |

## 3. Spawn three reviewers in parallel

Start all three together. Each gets the diff commands, the commit list, the context paths, and its brief. Each subagent reads the skill files named in its brief itself.

**Standards reviewer**
> Review the diff on five axes: correctness (edge cases, error paths, off-by-one, state), readability (names, control flow, could it be shorter, do abstractions earn their place), architecture (fits existing patterns, module boundaries, dependency direction, feature logic leaking into shared code), security (input validation, secrets, authn/authz, injection, untrusted external data), performance (N+1, unbounded work, hot-path allocation). Then run the `ai-guardrails` checklist, the Python section and the `python` skill if the code is Python, and every rule in `.gstack/CODING_STANDARDS.md` and the ADRs in `.gstack/adr/` (say which of these don't exist). A documented project standard, a deviation recorded in `design.md`'s Guardrail pass, or a pattern the project already uses consistently overrides the checklist and the `python` skill; name which one when you suppress a finding. Skip anything a linter already enforces. If the diff touches authentication, authorization, user input handling or secrets, also apply `security-and-hardening` and say you did.
>
> For each finding give the `file:line`, the rule or axis, and a concrete fix: name the restructuring (replace the conditional chain with a typed model, move the logic to the owning module, delete the pass-through, and so on). Before reporting, check the callers, guards and tests that reach the code, and drop findings they rule out. Separate defects that already exist in the base from ones this change introduces. Zero findings is a valid answer.

**Tests reviewer**
> Review the tests in the diff. Read the anti-patterns in the `tdd` skill and flag any you find: implementation-coupled, tautological, horizontal slicing. Check that tests go through the agreed seams, name the behavior, and take their expected values from the spec. Then prove the tests by experiment: for each important condition the change adds, copy the file to a temp folder outside the repo, mutate it (drop a negation, swap `and` for `or`, change a boundary, delete one operand or guard, reorder two statements), run the suite, and restore the file from the copy. For Python, run every suite with `PYTHONPYCACHEPREFIX` set to a temp folder so stale bytecode can't make a correct file fail or a mutant pass. A mutation that stays green is a finding: name the missing test case. Restore every file and confirm `git status` matches how you found it. Report each mutation as `file:line → what you changed → caught / survived`.

**Blast-radius reviewer**
> Find what this change could break outside the diff. Listing callers is not the job; find the breakage grep won't show: serialized formats, DB columns, config and feature flags, library behavior at the pinned version, ordering and teardown, other languages reading the same data, code several hops away. Find the one fact the change is safe because of, with any conditions it needs ("safe if callers pass an `Account`"), and prove it as far down this ladder as is cheap, saying where you stopped: (1) asserted, (2) pointed at a real `file:line` or library source, (3) walked the failure step by step and showed it can't be reached, (4) ran a script or test against the real code that fails loudly if you're wrong, (5) reproduced it in the running app (not applicable to libraries). Write any script outside the repo, or delete it afterwards. Report: what the change does (including the part that isn't obvious), the safety fact and its rung (or "unproven"), each risk with `file:line`, likelihood, cost and how to check it, what you checked and cleared, and the cheapest test that would catch the real bug.

## 4. Report

Show the three reports under `## Standards`, `## Tests` and `## Blast radius`, lightly cleaned. **Do not merge or re-rank across reviewers**; one axis can pass while another fails.

Label every finding:

| Label | Meaning | Author action |
|---|---|---|
| **Critical:** | Blocks merge: security hole, data loss, broken behavior | Must fix |
| **Required:** | Must change | Fix before merge |
| **Optional:** | Worth considering | Author decides |
| **Nit:** | Minor, style | May ignore |
| **FYI** | Context only | None |

Within each section, lead with what matters: correctness and security, then structure, then the rest. One structural problem outweighs ten nits.

End with one line per reviewer: its number of findings and its worst one. Then point the user to `/implement` for required fixes (as new tasks), or to `/pr-walkthrough` and `/pr` when nothing blocks.

## Common excuses

| Excuse | Reality |
|---|---|
| "I'll just fix it while I'm here." | Review reports. Fixes go through tasks so they're tested and committed on their own. |
| "One reviewer can do all three passes." | A reviewer that has seen the standards pass reads the tests through it. Fresh contexts stay independent. |
| "The tests look thorough." | Looking isn't proof. Mutate a condition and see. |
| "Nothing calls this except X." | Grep finds callers, not wire formats, flags or library behavior. Prove the safety fact. |
