---
name: audit
description: Audit an existing codebase and report ranked, numbered improvement opportunities (bugs, risks, scale, tests, speed, design, lean). Findings only; the ones you pick become tasks.
disable-model-invocation: true
---

# Audit

Audit the repo as it stands, not a diff (`review` covers diffs). The audit **reports findings and changes no code**. The **Maintainer** picks findings by number; those become tasks through `/plan`.

## 1. Map before judging

Read, in this order:
1. the README, `AGENTS.md`/`CLAUDE.md` and `.gstack/` (glossary, ADRs, specs, `CONSTRAINTS.md`)
2. the build, deploy and dependency files
3. the entry points
4. the tests and how they run

Then state, in one line each:
- **What this repo does.**
- **The load you assumed**, e.g. "one user, local CLI" or "100 parallel workers". Take it from docs or config if they state it, otherwise say it's your assumption. Judge scale against this load only.
- **Where you went deep:** the parts where a mistake costs most (money, data, security, the core loop).
- **What you did not read.**

For a repo over ~20,000 lines, split it by area. Audit each area in a fresh subagent with this skill's steps 2–3, then merge in step 4.

**Done when** the four lines are written and every top-level directory is either read or listed as not read.

## 2. Check, in priority order

Work through the axes in this order. Earlier axes outrank later ones when findings compete for the cap.

1. **Bug:** wrong behavior on a reachable input or state.
2. **Risk:** security, secrets, data loss, destructive actions without a guard. Apply `security-and-hardening`.
3. **Scale:** breaks or gets slow at the assumed load (unbounded work, N+1 queries, missing timeouts, retries or backpressure).
4. **Missing test:** an important behavior or error path with no test at a seam, or tests showing the `tdd` anti-patterns.
5. **Design:**
   - `codebase-design`'s symptoms of complexity, shallow modules (the deletion test) and misplaced seams. For deepening candidates, see `DEEPENING.md`.
   - The Design and Code sections of `ai-guardrails`, and the `python` section when the code is Python.
   - Every rule in `.gstack/CODING_STANDARDS.md` and the ADRs.
6. **Speed:** measurable waste on a hot path.
7. **Lean:** code to **delete**, logic to **reuse** (an existing helper, the standard library, an installed dependency), **yagni** (built for a need nobody has), and modules to **merge** or **split**. Split by job, never by line count.

Run the project's own checks too (tests, type checker, linter with the `python` complexity limits, dependency audit). Report what they say, but don't repeat each lint error as its own finding.

**Done when** every axis has been applied to every part you went deep on, and each axis has findings or a "nothing found" line.

## 3. Filter: no concrete case, no finding

Keep a finding only if you can show it:
- **A concrete case:** the input, state or change that goes wrong, with `file:line`.
- **Proof for "unused" or "dead":** search the whole tree first, including config, templates, dynamic imports, entry points and reflection.
- **A real cost:** a matter of taste, a "consider…" or a vague worry is not a finding.

Code marked `shortcut: <limit>, <when to revisit>` is a recorded decision, not a finding. It becomes a finding only if the assumed load already passes its limit. A shortcut with no "when to revisit" is itself a Lean finding.

Before reporting, check the callers, guards and tests that reach the code, and drop findings they rule out.

## 4. Report

```markdown
What this repo does: <one line>
Assumed load: <one line, and where it came from>
Went deep on: <areas>   Not read: <areas>

## Must
1. **<title>** (<axis>) `file:line`
   - What this is: <the code, in one line>
   - Problem: <the concrete case>
   - Fix: <the restructuring, named: move the rule to its owner, delete the pass-through, add a timeout, …>
   - If we skip it: <the cost, and when it bites>

## Should
2. …

## Nice to have
3. …

Verdict: <one or two sentences on the overall state, and the first thing to do>
Not checked: <axes or areas skipped, and why>
```

- **Must:** bugs, risks and scale problems that already bite at the assumed load. **Should:** problems that will bite soon, or make every change costlier. **Nice to have:** the rest.
- Number findings across all three groups, so "fix 2 and 5" is unambiguous.
- Report at most 20 findings, chosen by group, then axis order. Say how many more you held back.

End your turn. The **Maintainer** picks numbers. For each one picked, propose a task in `tasks.md` form (behavior-neutral fixes as `[prefactor]`) for `/plan` to place. Nothing is fixed during the audit.

## Common excuses

| Excuse | Reality |
|---|---|
| "I'll fix the obvious ones while I'm here." | The audit reports. Fixing is a task the Maintainer chose. |
| "It looks unused." | Search the whole tree, config included, or it isn't a finding. |
| "This could be cleaner." | Name the concrete case and its cost, or drop it. |
| "Twenty findings isn't enough for this repo." | Rank harder. Say how many you held back. |
