---
name: design
description: Decide how an approved spec will be built (domain model, modules and seams, contracts, alternatives) in .gstack/changes/<name>/design.md, before /plan.
disable-model-invocation: true
---

# Design

Turn an approved spec into `.gstack/changes/<name>/design.md`. The design gives the **how**: the domain model, where the modules and seams go, the contracts at those seams, and the choices you rejected. `<name>` is the kebab-case change name; derive it from the branch or ask. `/plan` reads this file next.

Skip `/design` when the change fits inside existing modules and adds no new contract, entity or state. Say so and point the user straight to `/plan`.

## 1. Load

- Read `.gstack/specs/<capability>/spec.md`. If its status isn't `approved`, stop and point the user to `/spec`.
- Read `.gstack/GLOSSARY.md`, the ADRs in `.gstack/adr/` for this area, `.gstack/CONSTRAINTS.md` if it exists, and `.gstack/architecture/architecture.md` if it exists, including its codebase map. Modules live inside one container from its container diagram; contracts between containers follow that diagram, and the NFRs set limits the design must meet. If the change needs a new container or breaks an NFR, stop and point the user to `/architecture`.
- Read enough code to name the modules this change touches and the patterns they already follow. Follow existing patterns unless the design says why not.
- If a term you need isn't in the glossary, or is ambiguous, stop and resolve it with `domain-modeling`. Strategic design (language and bounded contexts) belongs there; this skill only uses it.

**Done when:** every noun you plan to use is a glossary term.

## 2. Entities and domain model

**Entities touched**, always: each entity this change adds or changes, in glossary terms, with its owning module and source of truth. Even a one-entity change lists it.

Write the rest of this section only when the spec has a rule that spans several entities, or a lifecycle with transitions. Otherwise delete it.

- **Sort the nouns** from the spec's scenarios (and the interview's playback) first:

  | Kind | Test | Becomes |
  |---|---|---|
  | Actor or external | Outside the system; we don't own its state | a caller, or an adapter behind a seam |
  | Entity | We store, track or manage its state | an entity or aggregate below |
  | Config entity | A static definition loaded at start | a value object or config model |
  | Attribute | A field on an entity | a field |
  | Derived view | Computed from stored data | a function or query, never stored |

  Split a **definition** from its **invocation** (Tool vs ToolCall, Rule vs Evaluation).
- **Source of truth:** name the one place each fact is stored; everything else is a view of it. Consider an **append-only log** of events as the source of truth when it would deliver several NFRs at once (durability, audit, resume, replay).
- **Value objects:** immutable, compared by value, valid on construction (e.g. `Money`).
- **Entities:** identity plus a lifecycle. State changes only through named methods that guard the transition.
- **Aggregates:** the cluster that must stay consistent together. List each **invariant** with the FR it comes from (`INV-1 balance never below zero (FR-004)`). Every invariant has exactly one owner; no second module re-checks it.
- **States:** a table of `from | event | to | guard`. Make invalid states unrepresentable: when states carry different data, give each state its own type instead of optional fields and flags.
- **Hard rules vs policies:** invariants live in the model. Business policy that may change (pricing, limits, schedules) sits outside it, behind a seam.
- **Domain events:** only when something actually reacts to them. Name them in the past tense with no transport in the name. Prefer an orchestrating function when order matters or a failure must stop the flow.
- **Invalid data is rejected, never quietly corrected.**

## 3. Modules and seams

Use the vocabulary in `codebase-design` exactly: module, interface, depth, seam, adapter. For each new or changed module, give its interface in a few lines and what it hides. Prefer deep modules (small interface, a lot behind it).

**Files**, always: every file this change creates or changes, as a diff-style tree against the codebase map's source tree, each with a one-line responsibility (`+` new, unmarked context, `~` changed). `/plan` takes each task's files from this tree.

**Codebase map changes:** when the change adds, splits, moves or removes a top-level module, a core entity or a dependency rule, write that change into `architecture.md`'s codebase map as part of this design, so the map outlives `design.md`. On a project with no `architecture.md` yet, stop and point the user to `/architecture` first.

The test seams were agreed in the spec. Place each one here as a concrete interface. Name the adapters each seam needs: the real one, and the fake the tests use (or "none" when nothing behind the seam involves time, I/O or randomness). Time, randomness, the network, storage and logging are always behind a seam.

## 4. Interfaces and contracts

For each interface a caller outside the module uses:

- **Contract first:** inputs, outputs and error modes, written before any code.
- **One error shape** across the module. Say which failures are domain errors, which are input errors, and how adapters translate infrastructure failures.
- **Validate at the boundary** where outside data enters. Inside, trust the types.
- **Idempotency** for any operation a caller may retry: what makes two calls the same intent.
- **Evolve by addition:** new optional fields and new operations; never change or remove what callers already depend on. Any observable behavior will be depended on.

## 5. Alternatives and complexity

- **Alternatives considered:** at least 2 real options for the riskiest decision, each with its trade-off and why it lost. Use `codebase-design`'s DESIGN-IT-TWICE.md with parallel subagents only when the user asks for it.
- **Complexity tracking:** every abstraction, layer, dependency or pattern you add that the spec doesn't force goes in the table, with the simpler option you rejected and why.
- **Patterns:** for each module or seam that uses a named pattern (GoF or otherwise), record the pattern, where it lives, the forces that justify it, and the simpler option rejected. List only patterns the design actually uses. Under **Avoided**, name the patterns a reader would expect here and why you left them out. A pattern earns its place like any complexity row: when it also appears in the complexity table, point to that row instead of repeating it.

## 6. Guardrail pass

Check the draft against the design section of the `ai-guardrails` skill, and against the `python` skill when the project is Python. Fix every failure, or record a deliberate deviation in the `## Guardrail pass` section with why. An existing project pattern (step 1) beats the `python` skill's defaults; record it there as a deviation. When two checks pull against each other, pick one and say why.

## 7. Decisions worth keeping

List each decision that is hard to reverse, surprising without context, and the result of a real trade-off. Offer each one as an ADR at the approval gate (step 8), written with `domain-modeling` and committed with the design. Decisions that fail any of the three tests stay in `design.md`, which is deleted after merge.

## 8. Approval gate

Follow [TEMPLATE.md](TEMPLATE.md) and delete sections that don't apply. Set `Status: draft`. Show the user, first, the files tree and the entities touched, then any codebase map changes, the module and seam list, the invariants, the winning alternative, the complexity table, the patterns, any guardrail deviations, and the ADR offers. End your turn.

Approval is an explicit "approved" or "yes" to this design. Then set `Status: approved`, commit the design and any accepted ADRs as `docs: design <name>`, and point the user to `/plan`.

If designing shows the spec is wrong or incomplete, stop and say which FR. Fix it with `/spec` first. Never quietly design around it.

## Common excuses

| Excuse | Reality |
|---|---|
| "I'll add an interface in case we need a second implementation." | A seam with one adapter and no test fake is indirection. Add it when a test or the spec needs it. |
| "Bounds checks in the use case and the entity, to be safe." | Two owners for one rule drift apart. One owner per invariant. |
| "I'll clamp the bad value to something sensible." | Correcting invalid data hides a bug in the caller. Reject it. |
| "Events keep it decoupled." | Events nobody reacts to are a hidden workflow. Call the function. |
| "I'll add a Strategy (or Factory, or Observer) to keep it flexible." | A pattern without a force behind it is decoration. Name the variation or the test that needs it, or use the plain function. |
| "The design is obvious, no alternatives needed." | If there's no second option, you haven't found the trade-off yet. |
