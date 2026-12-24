# gstack

My open-source AI coding stack: composable skills for disciplined software development, packaged as a Claude Code plugin.

There's no router. You run the slash commands below in order, and the agent uses the supporting skills on its own when they're relevant. Design decisions are in [`docs/decisions.md`](docs/decisions.md).

## Install

```
/plugin install gstack --marketplace moghon92/gstack
```

Or copy individual folders from `skills/` into `.claude/skills/` (or your harness's skills directory).

**Requirements:** `jq` (git guardrail hook), `gh` and Python 3 plus a browser (`pr-walkthrough`).

Installed as a plugin, the commands appear namespaced, e.g. `/gstack:spec`. This README uses the short form.

## How you use it

### Building a feature

| Step | You run | What happens |
|---|---|---|
| 1 | `/grill-with-docs` | The agent interviews you in rounds until the feature is fully understood, and records domain terms and decisions as it goes. |
| 2 | `/spec` | Writes the living spec: requirements (`FR-###`) with GIVEN/WHEN/THEN scenarios. Stops for your approval. |
| 3 | `/architecture` | For a new system or a change across services: C4 context and container diagrams, measurable NFRs per AWS Well-Architected pillar, how each is met, and the AWS deployment view. Skip it for changes inside one service. |
| 4 | `/design` | Domain model, modules, contracts and alternatives. Skip it for changes that don't need new structure. |
| 5 | `/plan` | Breaks the spec into small, ordered tasks, each traced to the requirements it proves. Stops for your approval. |
| 6 | `/implement` | Builds the tasks one at a time, test-first, one commit per task. Pauses at checkpoints. |
| 7 | `/verify` | Runs every check and proves each scenario has a passing test. Gaps become new tasks: repeat 6 ↔ 7 until it reports **Converged**. |
| 8 | `/review` | Three fresh reviewers check standards, tests and blast radius. They report findings and fix nothing. |
| 9 | `/pr-walkthrough` | Builds an interactive local walkthrough of the PR for reviewers. |
| 10 | `/pr` | Writes the PR body: a short visual summary, evidence, and how risky the merge is. You push. |

### Fixing a bug

`/diagnosing-bugs` → (`tdd` runs automatically) → `/review` → `/pr`. No spec needed.

### Learning something mid-task

1. `/handoff learn how <concept> applies to <our thing>`. This writes a handoff doc to `$TMPDIR`.
2. Open a new session in a separate folder (e.g. `~/learning/<topic>/`), point it at the handoff file, and run `/teach`.
3. Close the teaching session and resume the original one. Your main context stays clean.

### Occasionally

| You run | When |
|---|---|
| `/grilling` | To stress-test any plan or decision, without writing docs. |
| `/idea-refine` | Before step 1, when the idea itself is still fuzzy. |
| `/explain <target> [how\|why]` | To understand how some code works and why it's built that way. |
| `/audit` | On an existing codebase, to get ranked, numbered improvement opportunities. The ones you pick become tasks for `/plan`. |
| `/constraint-driven-development` | Once per project, to set the quality bar (`CONSTRAINTS.md`) that `/verify` enforces. |
| `/create-verification-skill` | Once per project, to generate `verify-<app>`, which drives your real app as evidence for `/verify`. |
| `/maintain-verification-skill` | Every so often, to keep `verify-<app>` in step with the app. |
| `/security-and-hardening` | On changes that touch auth, user input or secrets. |
| `/retro` → `/correct` | After a session that went badly: find what went wrong, then make the mistake impossible to repeat. |
| `/unslop` | On any prose (docs, PR text) that reads like AI wrote it. |
| `/principle-attack-the-premise` | When two fixes built on the same assumption have both failed. |

## Skill reference

**gstack-written**
- **`spec`**: the living spec for one capability, at `.gstack/specs/<capability>/spec.md`. Requirements, scenarios, success criteria and test seams. Never implementation.
- **`plan`**: turns an approved spec into `.gstack/changes/<name>/tasks.md`, as tracer-bullet tasks with verify commands, plus a coverage check (no FR without a task, no task without an FR).
- **`implement`**: per task, red → green → refactor → commit. Before green it climbs a reuse ladder (existing helper, stdlib, installed dependency, then new code). The refactor step leaves every touched function with one job and a name that states it. Logs anything not in the spec under Assumptions for you to veto, and never quietly cuts scope.
- **`verify`**: evidence-based check of the branch against its spec. Each scenario gets a status of covered, partial, missing or contradicts, with `file:line`.
- **`architecture`**: the living system architecture at `.gstack/architecture/architecture.md`: C4 levels 1–2 in Mermaid, a codebase map (C4 level 3 modules, source tree with interface files, dependency rules enforced as import contracts, core entities with their owners), `NFR-###` per Well-Architected pillar with how each is checked and met, the AWS deployment view and operability, plus a pillar-by-pillar pass. Uses AWS's `aws-architecture-diagram` and `aws-well-architected-review` skills when you have them installed.
- **`design`**: `.gstack/changes/<name>/design.md`: the files tree it creates or changes and the entities it touches (shown first), updates to the codebase map, domain model (invariants tied to FRs, states, policies), modules and seams, contracts, at least 2 alternatives, and a complexity table. Skip it when nothing new needs structure.
- **`audit`**: a findings-only audit of an existing codebase. It maps the repo and its assumed load first, then checks bug, risk, scale, missing tests, design, speed and lean in that order. It keeps only findings with a concrete case, and reports at most 20 as numbered Must / Should / Nice-to-have. Ideas adapted from ponytail's `ponytail-audit`.
- **`review`**: three fresh subagents (standards, tests with mutation checks, blast radius with a proven safety fact) report side by side. Checks change size first. Findings only.
- **`explain`**: how some code works (mental model, flow, ownership) and why it is that way (from commits, PRs and ADRs, with inferences marked).
- **`ai-guardrails`** (the agent uses it automatically): a checklist of failure modes common in AI-written code, such as silently fixing bad input, one rule with two owners, broad excepts, hidden globals, functions doing several jobs and names that hide the job. Used by `design`, `review`, `audit` and `tdd`'s refactor step.
- **`python`** (the agent uses it automatically): uv, ruff, pyright strict and pytest in `pyproject.toml`; complexity limits in ruff (`C90`, `PLR09`); module interfaces in `__init__.py` with an `__all__` scoped to outside callers; strict Pydantic models; a `DomainError` hierarchy; `Protocol` seams that sit with their caller, with a `Clock`.

**Clarify**
- **`grilling`** *(mattpocock)*: interviews you in rounds of questions, each with a recommended answer, and looks up facts itself.
- **`grill-with-docs`** *(mattpocock, plus a gstack requirements tree)*: grilling plus `domain-modeling`. Keeps `.gstack/GLOSSARY.md` and ADRs up to date as you talk. For a new product or feature it walks actors → use cases → extensions and cuts → success metrics → scale → NFRs → entities, and ends with a playback that `/spec`, `/architecture` and `/design` pick up.
- **`domain-modeling`** *(mattpocock)*: strategic DDD, meaning a shared domain language and bounded contexts. Writes an ADR only when a decision is hard to reverse.
- **`idea-refine`** *(addyosmani)*: diverge then converge on a raw idea, producing a one-pager with a "Not Doing" list in `.gstack/ideas/`.

**Build** (the agent uses these automatically)
- **`tdd`** *(mattpocock, plus a gstack refactor step)*: red → green → refactor at agreed seams, with named anti-patterns (implementation-coupled tests, mock drift, horizontal slicing). Refactor-on-green: one job per function, split by job and never by line count, with names a reader understands without opening the body.
- **`codebase-design`** *(mattpocock, plus gstack additions)*: a vocabulary for deep modules (module, interface, seam, adapter, depth), Ousterhout's symptoms of complexity, and SOLID and Gang of Four patterns mapped onto that vocabulary.
- **`source-driven-development`** *(addyosmani)*: checks framework and SDK usage against the official docs for your exact version, and cites them.
- **`code-simplification`** *(addyosmani)*: makes code clearer without changing behavior. Existing tests must still pass unchanged.
- **`deprecation-and-migration`** *(addyosmani)*: removes old code safely using strangler and expand-contract patterns.
- **`git-workflow-and-versioning`** *(addyosmani)*: atomic commits, trunk-based development, commit messages.

**Verify and debug**
- **`create-verification-skill`** / **`maintain-verification-skill`** *(pstack)*: generate and maintain a per-project `verify-<app>` skill: launch, health check, drive the app, capture evidence, clean up.
- **`control-cli`** / **`control-ui`** *(cursor-team-kit)*: harnesses that drive a CLI (tmux/PTY) or a web UI (Playwright/CDP) one step at a time and capture evidence.
- **`diagnosing-bugs`** *(mattpocock)*: requires a reliable reproduction command before any theory, then ranks testable hypotheses and finishes with a regression test.
- **`principle-attack-the-premise`** *(pstack)*: after repeated failed fixes, write down and test the assumption they all share.

**Review and ship**
- **`security-and-hardening`** *(addyosmani)*: threat model plus OWASP checks, with "always / ask first / never" action tiers.
- **`pr-walkthrough`** *(warp)*: an interactive D3 site with four views (system overview, data flow, dependencies, user actions) and a guided tour.
- **`pr`** *(mattpocock)*: PR body built around the smallest useful visual, the strongest evidence, and how reversible the merge is.

**Meta**
- **`constraint-driven-development`** *(addyosmani)*: `.gstack/CONSTRAINTS.md`, where every rule names the command that checks it and limits only get stricter.
- **`retro`** *(mattpocock)*: turns a session's mistakes into improvements to the agent's environment: checks, standards, docs.
- **`correct`** *(pstack)*: fixes a repeated mistake at the strongest level available: architecture, then types, then a lint rule, then a test, then docs.
- **`handoff`** / **`teach`** *(mattpocock)*: compact a session for a fresh agent; run a multi-session learning workspace.
- **`unslop`** *(pstack)*: removes AI writing tells.
- **`writing-for-agents`** *(mattpocock)*: style guide for writing skills and AGENTS.md (used by `retro`).

**Hook (on by default):** blocks `git push`, `reset --hard`, `clean -f`, `branch -D`, `checkout .` and `restore .`. Run those yourself. (`git-workflow-and-versioning` suggests `git reset --hard HEAD` to roll back a bad increment; with the hook on, you run it.)

## Project layout

gstack skills write to `.gstack/` in your project:

```
.gstack/
  specs/<capability>/spec.md     changes/<name>/{design,tasks}.md     architecture/architecture.md
  CONSTRAINTS.md  GLOSSARY.md  CODING_STANDARDS.md  adr/  ideas/  pr-walkthrough/
.claude/skills/verify-<app>/     # generated by create-verification-skill
```

## Credits

Most skills are copied from mattpocock/skills, addyosmani/agent-skills, cursor/plugins (pstack, cursor-team-kit) and warpdotdev/common-skills, with path edits only. `design`, `review`, `explain` and `ai-guardrails` adapt ideas from the same repos, and the `python` skill and guardrails draw on [ArjanCodes' Software Design Mastery examples](https://gitlab.com/moonlight-echo/tropical-dice) (MIT), `architecture` reuses ideas from AWS's [AI-DLC workflows](https://github.com/awslabs/aidlc-workflows) (MIT-0), and `audit` and `implement`'s reuse ladder adapt ideas from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). Licenses are in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).
