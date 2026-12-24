---
name: plan
description: Break an approved spec (plus design, if any) into a tasks.md of tracer-bullet tasks traced to FR IDs, with a coverage check.
disable-model-invocation: true
---

# Plan

Turn an approved spec into `.gstack/changes/<name>/tasks.md`: ordered **tracer-bullet** tasks, each traced to the requirements it proves. `<name>` is the kebab-case change name; derive it from the branch or ask.

This is planning only. Read code to place tasks; write nothing but `tasks.md`.

## 1. Load

- Read `.gstack/specs/<capability>/spec.md`. If its status isn't `approved`, stop and point the user to `/spec`.
- Read `.gstack/changes/<name>/design.md` if it exists, `.gstack/CONSTRAINTS.md` if it exists, and `.gstack/architecture/architecture.md` if it exists.
- Take each task's files from `design.md`'s Files tree. A task that needs a file the tree doesn't list is a design gap: stop and say so. With no `design.md`, place new files in the codebase map's source tree in `architecture.md`. Read enough code to name the files each task touches and the commands that verify them.
- If `tasks.md` already exists with unchecked tasks, update it in place and confirm the changes with the user. Never replace it.

## 2. Slice

- **Tracer bullets:** each task is a thin vertical slice through every layer it needs. It leaves the system working and makes at least one FR scenario pass end to end at its agreed seam. Size each task to fit one context window.
- **Prefactor first:** behavior-neutral refactors that make the change easy go before the tasks that need them, tagged `[prefactor]`.
- **Expand–contract** for wide refactors: add the new path, migrate callers, then remove the old path, each as its own task.
- **Setup first:** if the project can't yet run every check `/verify` runs (for Python: pytest, `ruff check`, `ruff format --check`, `pyright`, configured in `pyproject.toml` as the `python` skill shows), the first task is `T000 [setup]`. Its Acceptance lists each tool, and its Verify runs each one. If a tool can't be installed (no network), say so at the approval gate and offer a waiver, recorded under `## Waivers` as `/verify` expects.
- **Order:** the first slice is a walking skeleton of the P1 story. After that, follow story priority and blocking edges.
- **Cross-FR scenarios:** when a scenario's GIVEN or THEN relies on another FR's behavior (e.g. "its statement is empty"), put both FRs in the same task, or mark the scenario `(green-early)` in its Acceptance line so `/implement` expects it to pass at once.

## 3. Write

```markdown
# Tasks: <name>
Spec: .gstack/specs/<capability>/spec.md (v<N>)   Design: .gstack/changes/<name>/design.md

## Phase 1: <walking skeleton for US1>
- [ ] T001 [FR-001] <imperative title>
  - Acceptance: FR-001 "<scenario name>" passes at <seam>
  - Verify: `<runnable command>`
  - Files: <paths>
  - Size: S
  - Blocked by: none
- [ ] T002 [P] [FR-002] …

### Checkpoint: after T003, stop for `/verify` and a user review

## Phase 2: …

## Assumptions
<!-- /implement appends: T00x: <what was added that the spec didn't ask for> (reason) -->
```

Rules:
- Every task has a runnable `Verify` command. Any tool a task promises to set up gets its own Acceptance and Verify line.
- `[P]` only when the task touches no file that another open task touches and has no unmet blocker.
- Sizes by expected diff: XS ≤ 20 lines, S ≤ 100, M ≤ 300, L ≤ 600. Split anything bigger.
- Add a checkpoint every 2–3 tasks.

## 4. Coverage analysis

Before presenting, check `tasks.md` against the spec and design (read-only) and append the result:

```markdown
## Coverage
| FR | Tasks | Scenarios with an acceptance line |
|---|---|---|
| FR-001 | T001, T004 | 2/2 |
Coverage: <FRs with tasks>/<total FRs>
```

| Finding | Severity |
|---|---|
| FR with no task | CRITICAL |
| Task with no FR that isn't `[prefactor]` or `[setup]` (orphan) | CRITICAL |
| Scenario with no acceptance line | WARNING |
| SC-### with no task that measures it | WARNING |
| NFR-### the change affects with no task and no existing **Checked by** | WARNING |
| Spec, design and tasks contradict each other, or terms drift from `GLOSSARY.md` | WARNING |

Fix every CRITICAL before you finish.

**Done when:** every FR maps to at least one task, every task maps to an FR or is `[prefactor]`/`[setup]`, and every task has a `Verify` command.

## 5. Present

Show the phases, coverage, open risks and any WARNINGs you left. End your turn and wait for approval. Next step: `/implement`.
