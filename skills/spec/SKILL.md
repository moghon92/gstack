---
name: spec
description: Write or update the living spec for one capability, as requirements with GIVEN/WHEN/THEN scenarios. For features; bug fixes skip it.
disable-model-invocation: true
---

# Spec

Turn the shared understanding already in the conversation (usually from `/grill-with-docs`) into the **living spec** for a capability at `.gstack/specs/<capability>/spec.md`. The spec says *what* the system does and *how we'll know*. It never says how the system is built; that belongs in `/design`.

The spec always describes the capability as it will be once this branch merges. Edit it in place; `git diff` on the branch is the change record.

Synthesize, don't re-interview. Record each gap as an assumption or an open question (step 4).

## 1. Scope

- List the capabilities the request touches. If it bundles several capabilities that can each be tested on their own, propose a **capability map** (one line each: `id: objective (depends on: …)`), agree it with the user, save it to `.gstack/specs/capability-map.md`, then spec one capability at a time in dependency order.
- Pick up the playback from the interview (`/grill-with-docs` ends with one): actors, the core use case and its variants, FRs by actor, success metrics and what was cut. Scale numbers and NFRs go to `/architecture`; entities go to `/design`.
- If `spec.md` already exists, read all of it. You will add, modify or remove requirements in place. Bump `v<N>` in the title when existing behavior changes.

**Done when:** you know which file you are writing and whether it is new or an update.

## 2. Ground

Read `.gstack/GLOSSARY.md`, the ADRs in `.gstack/adr/` for this area, and enough of the code to state the current behavior. Use glossary terms verbatim. If a term you need is missing or ambiguous, resolve it with `domain-modeling` before writing.

**Done when:** every noun you plan to use is a glossary term or plain language.

## 3. Test seams

Propose the **seams** where the requirements will be proven: existing ones before new ones, the highest one possible, as few as possible (ideally one). Give each a one-line note on what it catches and what it misses. Confirm the seams with the user.

**Done when:** the user has agreed the seams.

## 4. Write

Follow [TEMPLATE.md](TEMPLATE.md). Rules:

- **Actors:** list each with its goal. External systems (APIs, providers) are not actors; name them under Assumptions or as dependencies in the FRs that use them.
- **User stories:** the core use case is the P1 story; variants that reuse it are P2/P3 and say what they reuse.
- **Extension pass:** walk each step of the core story's main scenario and ask "what can go wrong here, or branch?" Each answer becomes an FR, an error-path scenario on an existing FR, an NFR candidate (noted under Assumptions for `/architecture`), or an Edge Case.
- **Requirements:** one SHALL per requirement, with ID `FR-###`. IDs are stable: new requirements take the next free number, removed ones are deleted (git keeps the history), and nothing is renumbered.
- **Scenarios:** at least one `GIVEN / WHEN / THEN` per FR, with concrete values. Cover the error and edge paths, not just the happy path.
- **Success criteria:** `SC-###`, measurable and technology-agnostic, in three kinds: one **north star** for the core story, **supporting** metrics, and **guardrails** that must never get worse. Prefer what users do (keep, undo, retry) over what they say. For ML or agent behavior, say how each is measured offline (a dev set, plus a held-out set used only as a gate) and online.
- **Assumptions:** when information is missing, pick an informed default and record it here.
- **Open questions:** only when the answer would materially change scope, security or UX, add `[NEEDS CLARIFICATION: <question>]`. At most 3 in the file, in priority order: scope > security > UX > technical.
- **Out of Scope (Deferred):** everything discussed and pushed to a later version, each with its reason (reuses the core, a different product, adds no value without X).
- **Implementation:** modules, schemas, APIs and libraries go in `design.md`. Test seams are the one exception.
- Delete template sections that don't apply instead of writing "N/A".

## 5. Quality pass

Check the draft against this list and fix every failure. Repeat up to 3 times, then report anything still failing.

- [ ] Every FR has at least one scenario, and every scenario belongs to an FR.
- [ ] Every FR traces to a step or an extension of a story's main scenario.
- [ ] There is at least one write path and one read path.
- [ ] Cut test: for each P2/P3 story, "without it, is it still the product?" If yes, it could be deferred; say so at the gate.
- [ ] Every FR can be proven at an agreed seam.
- [ ] Every success criterion has a number or a yes/no observable.
- [ ] Only glossary terms and plain language. Search the scenarios for every word in the glossary's _Avoid_ lists; none may appear.
- [ ] No implementation detail.
- [ ] Every scenario uses concrete values, including error paths (e.g. `10.005`, not "an inexact amount").
- [ ] At most 3 `[NEEDS CLARIFICATION]`.
- [ ] Out of Scope lists what was discussed and deferred.
- [ ] Updated requirements read as current behavior, not as a diff.

## 6. Approval gate

Set `Status: draft`. Show the user:

- the FRs added, changed or removed compared with `git show HEAD:<path>` (for a new spec, list every FR as added),
- each open question as options A/B/C with your recommended answer.

End your turn. Approval is an explicit "approved" or "yes" to this spec; agreement with one part is not approval of the whole. Once approved, set `Status: approved`, commit the spec and any glossary changes as `docs: spec <capability>`, and point the user to `/design` (when the change needs modules, contracts or a domain model) or straight to `/plan`.

## Common excuses

| Excuse | Reality |
|---|---|
| "It's obvious, it doesn't need scenarios." | Scenarios are where the tests come from. No scenario, no proof. |
| "I'll note the database choice here." | Implementation goes in `design.md`; the spec outlives it. |
| "I'll ask the user about everything unclear." | Default it and record an assumption. Ask only what changes scope. |
| "The user said it sounds good." | Approval is explicit and covers the whole spec. |
| "I'll renumber the FRs to keep them tidy." | Tasks and tests reference the IDs. IDs are stable. |
