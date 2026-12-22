# gstack — Design Decisions (v1)

Settled with the user on 2026-12-20 through a `grilling` session. Q-numbers refer to the original questions. Later decisions override earlier ones; this file shows only the final state.

## Principles

| Topic | Decision | Q |
|---|---|---|
| Name | Keep `gstack` for now. Note that `garrytan/gstack` (~145k★) exists. | Q9 |
| Format | Portable `SKILL.md` (Agent Skills standard), tuned for Claude Code. No adapters for other harnesses. | Q1 |
| Composition | Skills you combine yourself. **No router.** | Q2 |
| Tooling | Markdown first. Bundled helper scripts are allowed. **No external CLI or engine** for the core workflow. A gstack CLI may come later. | Q4, Q18, Q22 |
| Enforcement | Rely on checks that run (hooks, lint, CI gates). Prose checklists only for judgement calls. | Q5 |
| Subagents | For fresh-context review and verification, and for parallel work on independent tasks. Arena, swarm and cross-model review are opt-in (v2). | Q6 |
| Languages | Language-agnostic core. **Python pack first.** Later packs: TypeScript (AWS CDK), React, Terraform. | Q7 |
| Internal tooling | None in the core. Company-specific adapters stay private. | Q8 |
| Reuse policy | Pick existing skills **as-is**. Only path edits are allowed (plus the specific exceptions listed below). | Q13, Q17 |
| Custom skills | gstack writes its own skill only where the as-is options each have gaps the user cares about. | Q30 |
| Dependencies | Picking a skill pulls in every skill it calls. The list is shown before anything is copied. | Q19 |
| Third-party bar | Skills from outside the 6 original source repos need a permissive LICENSE, **≥500★ or the tool's own vendor as publisher**, a push within the last 6 months, and believable star counts. | Q98 |
| Licensing | A single `THIRD_PARTY_LICENSES.md`. No per-skill provenance log. | Q21, Q23 |
| Invocation | Workflow skills: `disable-model-invocation: true` (you invoke them). Discipline skills (tdd, debug, refactor, the Python pack, etc.): the model may invoke them. | Q12 |
| Distribution | `skills/<name>/SKILL.md` plus a Claude Code plugin and marketplace manifest. Installable via the marketplace, `npx skills add`, or by copying. | Q16 |
| Media tools | Not applicable in v1. The only media skill is `pr-walkthrough`, which needs `gh` and a browser. | Q104 (superseded) |

## Project artifact layout (inside each user project)

```
.gstack/
  specs/<capability>/spec.md        # living spec, edited in place (no deltas, no changelog)
  changes/<name>/design.md          # per-change working folder, deleted after merge
  changes/<name>/tasks.md
  CONSTRAINTS.md  GLOSSARY.md  CODING_STANDARDS.md  adr/
  pr-walkthrough/                   # generated PR walkthrough site
.claude/skills/verify-<app>/        # generated per project by create-verification-skill (must be discoverable)
```
- Everything lives under `.gstack/` except the generated `verify-<app>` skill. (Q14, Q17, Q65, Q66)
- Spec history is `git diff` on the feature branch. (Q24, Q34)
- Decisions worth keeping become ADRs before a change folder is deleted. (Q37)
- Tasks are local `tasks.md` only. No issue tracker. (Q40)

## gstack-written skills (10)

`spec`, `plan`, `implement`, `verify`, `architecture`, `design`, `review`, `explain`, plus two model-invocable references: `python` (the Python pack) and `ai-guardrails` (the shared checklist).

### `spec` (Q25–Q36)
Combines ideas from MP, AO, SK and OpenSpec. One spec per **capability**, edited in place on the feature branch. Used for features; bugs skip it.

```
# Spec: <Capability> — v<N>       Status: draft | approved | implemented     (AO version label)
## Problem / ## Solution           user's perspective                         (MP)
## User Stories                    P1/P2/P3 + why + independent test           (SK)
## Requirements
### FR-001: The system SHALL …                                                (OpenSpec one-SHALL, SK IDs)
#### Scenario: … GIVEN … WHEN … THEN …   ≥1 per FR                             (SK/OpenSpec BDD)
## Edge Cases                                                                  (SK)
## Success Criteria                SC-001 measurable, tech-free                (SK)
## Test Seams                      agreed with user, fewest possible            (MP)
## Assumptions                                                                 (SK)
## Out of Scope (Deferred)                                                     (AO)
## Open Questions                  max 3 [NEEDS CLARIFICATION]                 (SK)
```
- Process: build a capability map if the request bundles several capabilities (AO). Write the spec from the grilling conversation without re-interviewing (MP). Run the quality checklist, up to 3 passes (SK). Stop and wait for explicit approval (AO).
- No implementation decisions in the spec; those go in `design`. Test seams are the exception. (Q33)
- Include a glossary-terms check against `GLOSSARY.md` and a short anti-excuse table. Leave out Key Entities. (Q36)

### `architecture` (Q127–Q131)
Living system architecture at `.gstack/architecture/architecture.md`, run after `spec` and before `design` for new systems and cross-container changes:
- C4 levels 1–2 (context, containers) in Mermaid; levels 3–4 only on request.
- `NFR-###` per AWS Well-Architected pillar, each measurable with a **Checked by**; vague targets rejected, contradictions flagged (AIDLC `nfr-requirements` ideas).
- How each NFR is met, mapped to a container or AWS resource (AIDLC `nfr-design`).
- AWS deployment facets, services table, Mermaid deployment diagram, operability (metrics, alarms, SLOs, rollout, rollback) (AIDLC `infrastructure-design`).
- Pillar-by-pillar pass with questions and anti-patterns (AIDLC Well-Architected knowledge, own words).
- Optional companions, called only when installed: `aws-architecture-diagram` (`awslabs/agent-plugins`, deploy-on-aws) and `aws-well-architected-review` (`aws/agent-toolkit-for-aws`, aws-core).
- `design`, `plan` and `verify` read it when it exists.
- Skipped: `drawio-skill`, the `wshobson/agents` C4 plugin (Q130); `wa-guardrails` to v2 (Q131).

### `design` (Q41–Q44, Q91)
Writes `.gstack/changes/<name>/design.md`:
- Domain Model: tactical DDD (entities, value objects, aggregates with their invariants citing FR-###), state machines, invalid states made unrepresentable (PS model-the-domain), and domain events only when something reacts to them.
- Modules & Seams: points to MP `codebase-design` for the vocabulary instead of copying it.
- Alternatives Considered: ≥2, written inline. 3+ parallel subagents only on request.
- Interfaces & Contracts: error shape, idempotency, additive evolution, validate at boundaries (AO api-and-interface-design).
- Complexity Tracking: `| Choice | Why needed | Simpler alternative rejected because |` (SK).
- Decisions → ADR? Uses MP's test: hard to reverse + surprising + a real trade-off.
- Strategic DDD (language, bounded contexts) belongs to `domain-modeling`. `design` reads the glossary and stops if a term isn't defined. Tactical DDD is used only when the spec has invariants spanning several entities or lifecycle transitions.

### `plan` (Q39)
Writes `.gstack/changes/<name>/tasks.md`:
- AO task template: acceptance criteria, verification, files, size (XS–L by expected diff; anything bigger is split), a checkpoint every 2–3 tasks.
- SK IDs: `T001 [P] [FR-001] …`.
- MP tracer-bullet vertical slices, blocking edges, refactor first, expand–contract for wide refactors.
- SK `analyze` built in: every FR is covered by at least one task, and no task is orphaned.

### `implement` (Q46, Q50)
Works through `tasks.md` in order. For each task: call `tdd` at the agreed seams (MP), commit (AO), tick the box only when the behavior is fully done, never quietly narrow scope (OpenSpec), list anything not requested under "Assumptions" (AIDLC idea), and pause on ambiguity. Sequential in v1; `[P]` markers stay for v2.

### `verify` (Q51, Q64)
- Runs the tests plus `ruff`, `pyright` and every command in `CONSTRAINTS.md`. Fails if any of them fail.
- Maps each FR scenario to a passing test with `file:line`.
- Checks completeness, correctness and coherence. Severities CRITICAL/WARNING/SUGGESTION; a skipped check counts as not passed (OpenSpec).
- Adds gaps (missing / partial / contradicts / unrequested) to `tasks.md` (SK converge). Loop `implement` ↔ `verify` until there are no gaps.
- Runs `verify-<app>` when it exists and attaches its evidence.

### `review` (Q67–Q70)
Uses MP's structure: fresh subagents, separate reports, findings only (no fixes). Three reviewers:
1. **Standards**: AO's five aspects (correctness, readability, architecture, security, performance), the shared AI-guardrail checklist, and the repo's `CODING_STANDARDS.md`, with AO severity labels (Critical/Nit/Optional/FYI).
2. **Tests**: AO mutation check plus MP `tdd` anti-patterns.
3. **Blast radius**: PS evidence ladder.

No Spec reviewer; `verify` covers that.

### `explain` (Q86)
`/explain <target> [how|why]`, default both, run as 2 parallel read-only subagents:
- **How it works**: pstack `how` (senior-engineer brief, mental model, placement/ownership/layering).
- **Why it's this way**: pstack `why` (from commits, PRs, ADRs; cites authors; marks inferences).
- **Not in the record**: what history doesn't answer.

Uses glossary terms. Keeps `why`'s hedges as written.

## Python pack (Q15, Q45, Q54–Q63)
- Tooling: **uv + ruff (lint and format) + pyright `strict` set in `pyproject.toml`** (not editor settings) **+ pytest**. `hypothesis` is optional. Python **3.12+**.
- Domain models: **Pydantic** with `ConfigDict(strict=True)` (no coercion, so invalid input is never silently fixed). Value objects use `frozen=True`; entities use `validate_assignment=True`. Invariants go in `@model_validator(mode="after")`. State goes in a `PrivateAttr`, changed only through guard methods, with a factory for creation.
- State: `Enum` + `match`/`assert_never` for exhaustive dispatch. When states carry different data, use a **type per state** (Pydantic discriminated union).
- Errors: a custom `DomainError` hierarchy with structured fields, **not** subclassing `ValueError`, so it passes through Pydantic unwrapped. Type and shape errors surface as `ValidationError`. Use `raise … from` in adapters. Exceptions are the default; `Result` is allowed only where validation must collect several errors.
- Seams: caller-side `Protocol`s, including `Clock`. Synchronous core, async only in adapters.
- IDs: `NewType` (or a value object when the ID has rules); no plain `type X = str`.
- Reject invalid data; never normalize it.
- Source of learnings: `docs/research/tropical-dice-learnings.md` (ArjanCodes course repo). Its license is MIT (checked); the pack is written in our own words and credits it in the README. (Q60)
- Shipped as the `python` skill.
- **Shared AI-guardrail checklist**: language-agnostic checks plus a Python section, loaded by `design` and `review`. (Q59) Shipped as the model-invocable `ai-guardrails` skill rather than a file inside one skill, so it still works when skills are installed one at a time.

## As-is skills (26 + 1 hook)

| Phase | Skill | Source | Notes |
|---|---|---|---|
| Clarify | `grilling` | mattpocock/skills | Main interview (`/grilling`). `grill-me` dropped as a redundant wrapper (Q90). |
| Clarify | `grill-with-docs` | mattpocock/skills | grilling + domain-modeling. **Exception to as-is (Q137):** adds `REQUIREMENTS-TREE.md` (the user's own 8-step requirements framework: actors, use cases, extensions → FRs → cut, success metrics, scale, NFRs, entities, playback) and one line to use it for new products, systems and features. Its insights also went into `spec`, `architecture` and `design` (Q133–Q135). |
| Clarify | `domain-modeling` | mattpocock/skills | Strategic DDD, GLOSSARY.md, ADRs |
| Clarify | `idea-refine` | addyosmani/agent-skills | |
| Design | `codebase-design` | mattpocock/skills | Reference; `tdd` depends on it (Q91) |
| Build | `tdd` | mattpocock/skills | Q47 |
| Build | `source-driven-development` | addyosmani/agent-skills | Model-invocable (Q48) |
| Build | `code-simplification` | addyosmani/agent-skills | Q49 |
| Build | `deprecation-and-migration` | addyosmani/agent-skills | Q49 |
| Verify | `create-verification-skill` | cursor/plugins (pstack) | Output goes to `.claude/skills/verify-<app>/` (Q64–Q66) |
| Verify | `maintain-verification-skill` | cursor/plugins (pstack) | |
| Verify | `control-cli` | cursor/plugins (cursor-team-kit) | Drives CLIs/TUIs (Q92) |
| Verify | `control-ui` | cursor/plugins (cursor-team-kit) | Drives web/Electron UIs (Q92) |
| Debug | `diagnosing-bugs` | mattpocock/skills | Q53 |
| Debug | `principle-attack-the-premise` | cursor/plugins (pstack) | Model-invocable |
| Review | `security-and-hardening` | addyosmani/agent-skills | Deep pass on auth, input and secrets changes (Q68) |
| Ship | `git-workflow-and-versioning` | addyosmani/agent-skills | Model-invocable (Q72) |
| Ship | `pr-walkthrough` | warpdotdev/common-skills | Output to `.gstack/pr-walkthrough/`; **skip `brandalf`** and use the fallback tokens (Q99) |
| Ship | `pr` | mattpocock/skills | Q73 |
| Ship | `git-guardrails-claude-code` | mattpocock/skills | Shipped as a **plugin hook, on by default** (Q74) |
| Meta | `constraint-driven-development` | addyosmani/agent-skills | `.gstack/CONSTRAINTS.md`; `verify` runs its commands (Q77) |
| Meta | `retro` | mattpocock/skills | Q78 |
| Meta | `correct` | cursor/plugins (pstack) | Q78 |
| Meta | `handoff` | mattpocock/skills | Q79 |
| Meta | `teach` | mattpocock/skills | Learning detour; run it in a separate folder, e.g. `~/learning/<topic>/` (Q82–Q84) |
| Meta | `writing-for-agents` | mattpocock/skills | `retro` depends on it (Q80) |
| Writing | `unslop` | cursor/plugins (pstack) | |

## Workflows (README; Q85, Q97)
- **feature:** `grill-with-docs` → `spec` → (`architecture`) → `design` → `plan` → `implement` → `verify` → `review` → `pr-walkthrough` → `pr`
- **bug / small fix:** `diagnosing-bugs` → `tdd` → `review` → `pr` (no spec; Q35)
- **learning detour:** `/handoff <purpose>` → new session in a separate folder → `/teach` → return
- PR media: the interactive walkthrough is generated locally and linked from the PR. Real hover and click can't run inside a PR body (Q95). Nothing is uploaded or attached without the user's approval (Q96).

## Excluded
- **AIDLC (all) and OpenSpec (all):** they need their own engine or CLI (Q18).
- **Spec Kit commands:** tied to the Spec Kit chain; their ideas went into `spec`, `plan` and `verify`.
- `interview-me` (overlaps grilling), `setup-matt-pocock-skills` (no picked skill needs it, Q90), pstack `teach` (name clash; merged into `explain`), PS `recall`, `no-prose` and `reflect`, PS `architect` (pulls in arena), `technical-writing` (Q75).
- Media: demo-gif, archify, Google repo-walkthrough, playwright-cli, vhs-demo, pr-lens, pretty-mermaid (the user chose only `pr-walkthrough`).

## v2 backlog
Parallel `implement-spec`; arena, swarm, interrogate and doubt-driven review; prototype; wayfinder; browser, a11y, frontend and perf skills; formal verification; launch, CI/CD and wizard; no-comments; improve-codebase-architecture; a gstack `setup` skill (scaffolding `.gstack/` files and pyright strict); TypeScript/CDK, React and Terraform packs; a gstack CLI; a narrated demo video; `wa-guardrails` (Well-Architected preventive guardrails). Tabled from Q128–Q129: recommending AWS's `aws-core` and `deploy-on-aws` plugins as companions in the README, and a fourth `review` reviewer that runs a Well-Architected check when the diff touches infrastructure code.

## Build order (Q89)
1. Plugin skeleton, `THIRD_PARTY_LICENSES.md`, and the 26 as-is skills plus the hook, with path edits.
2. `spec` → `plan` → `implement` → `verify`.
3. `design`, `review`, `explain`, and the Python pack.
