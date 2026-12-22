# Requirements tree

The design tree to work through when the topic is a new product, system or feature. Each step's questions become rounds once the steps before them are settled. Keep the usual rules: number every question, give a recommended answer, and look up anything the code or docs can answer instead of asking.

Order matters: **actors → use cases → FRs → success → scale → NFRs → entities → playback.** Talking about entities first pulls you into data modeling before you know what the system does.

## 1. Actors and scope

- **Settle the interpretation first** if the request could mean different products ("a coding agent": a CLI? a ticket-to-PR service? autocomplete?). Ask once, with a default and a reason: "If you have no preference, I'll take X because Y."
- **List the actors, typed:**
  - **Actors** have goals and become use cases. Look beyond end users: who **builds, operates or improves** the system (a maintainer who runs evals, an operator who handles incidents, an admin)?
  - **External systems** (an LLM API, a payment provider, the filesystem) have no goals. They become dependencies and constraints, not use cases.
- Name, in one sentence each, the capabilities you'll design *for* but not explore now (for example, headless mode).

## 2. Use cases and the main scenario

A use case is **actor + goal + main scenario + extensions**.

- **Goal test:** a goal is something the actor walks away satisfied with. If it were the only thing they did today, did they get something done? "Get my bug fixed" is a goal; "search the codebase" is a step.
- Usually 1–2 use cases per actor. Mark one **core**; make the others **variants** that reuse it ("UC2 = UC1 with read-only tools"). Design one core, not N systems.
- **The main scenario is the happy path as numbered steps.** If the system has a loop, the loop *is* the main scenario.
- Mark the scenario's **verbs** (they become FRs) and **nouns** (they become entity candidates).
- **Out-of-scope use cases:** list each one with its reason (reuses the core, a different product, generic). Cutting a whole actor or capability removes many features in one sentence.

## 3. Extensions, then FRs, then the cut

1. **Happy-path FRs:** each verb the system performs becomes "Users can…" or "The system can…". Go quickly.
2. **Extensions:** at every step of the main scenario ask *"what can go wrong here, or branch?"* Route each answer:
   - to an **FR** (approval, interrupt, budget, undo);
   - to an **NFR** (retries and timeouts are reliability);
   - to a **deep dive** for later (tricky edge-case handling).

   This is where most of the value is; spend your time here.
3. **Merge and cut:** combine overlapping FRs, apply the cut tests, and state the final list for this release **grouped by actor**. Ask: "Does that match what you want to focus on?" Everything cut goes to Out of Scope (Deferred) with its reason; nothing just disappears.

Every FR traces back to a scenario step or an extension.

**Cut tests:**
- **"Without it, is it still the product?"** Without posting, a timeline and following, it isn't Twitter: core. Without likes, search or DMs, it still is: deferred.
- **"Does it add new architecture?"** "Open a PR" when the agent can already run `git` through its shell adds nothing new.
- **Write path and read path:** every product has at least one of each. If the list has only one, something is missing.

**Tips:**
- **Find the hidden verb.** For "design Dropbox": upload, download, **sync**, share. Sync is the hard part; don't drop it.
- **Pin down ambiguous features in one line** ("reverse-chronological, not ranked"). Each answer removes a subsystem.
- **No NFRs here.** "Fast" and "scalable" are not features.

## 4. Success metrics

Once you know what it does, agree how you'll know it does it well.

- **North star:** one metric for the core use case (for example, task success rate).
- **Supporting:** quality, efficiency and responsiveness metrics.
- **Guardrails:** things that must never get worse (for example, safety violations stay at 0). They stop the north star being gamed.
- **Online, prefer implicit signals:** what users do (keep, undo, correct, retry) beats what they say.
- **For ML or agent systems, add offline vs online measurement:**
  - **Offline, before release:** a dev set to iterate on, plus a held-out set that is only a final gate and never tuned on. Sources: public benchmarks, mined history (issue → merged PR → tests), synthetic cases. Watch for contamination: old public data may be in the model's training set.
  - **Online, in production:** live traffic through traces and logs, implicit user signals, and a sampled LLM-as-judge run asynchronously.
  - **Release flow:** dev set → held-out gate → online A/B on a small slice (with significance, and guardrails holding) → rollout → continuous monitoring.

## 5. Scale

Find the **2–3 numbers that drive the design**, and give each a "so what". A number without an implication doesn't help.

- **Classic systems:** daily users, concurrency, the **read/write ratio** (read-heavy → cache, replicas, precompute; write-heavy → partitioning, queues, append-only), data size and growth, and traffic shape (spikes, hot keys).
  - `requests/s ≈ daily users × actions per day ÷ 86,400`. For example: "about 100K reads/s, so a cache in front of the database".
- **Pick the right unit.** Sometimes per-unit-of-work numbers matter more than fleet traffic. For a coding agent: the repo doesn't fit in context → retrieval; about 1.5M tokens per task → prompt caching; minutes per task → streaming, interrupts and budgets.
- Round hard; the order of magnitude is what matters.

## 6. NFRs

- **Ask as trade-offs, never "should it be scalable?"** (the answer is always yes):

  | Trade-off | Question to ask | What it changes |
  |---|---|---|
  | Consistency vs availability | "Is it OK if a new post takes a few seconds to appear?" | Eventual consistency with async fan-out, or strong consistency |
  | Latency | "Feed in under 200 ms?" | Precompute, or compute on read |
  | Durability | "Can we ever lose a message or payment?" | Replication, write-ahead log, exactly-once handling |
  | Freshness | "How stale can analytics be?" | Batch or streaming |
  | Geography | "Global, or one region?" | Multi-region, CDN, data residency |
  | Autonomy vs control (agents) | "How much should it do without asking?" | Permission tiers, approvals, sandboxing |

- **Use system-specific NFRs**, each with what it means here and its design impact. Keep **durability** (don't lose data) apart from **reliability** (keep working through failures). Scalability may be about parallel runs (100 eval tasks at once), not users.
- **Say which classic NFRs don't apply, and why** ("state is local with a single writer, so consistency isn't a concern"). State what's out of scope (for example, cost).
- Link each NFR back to an FR, an extension routed here in step 3, or a scale number.

## 7. Core entities

Sort the nouns from step 2:

| Kind | Test | Coding-agent examples |
|---|---|---|
| Actor or external | Outside the system; we don't own its state | Developer, LLM, filesystem |
| Entity | We store, track or manage its state | Session, Task, Step, ToolCall, Approval, Checkpoint |
| Config entity | A static definition loaded at start | Tool, PermissionPolicy |
| Attribute | A field on an entity | stop reason, tool result, budget |
| Derived view | Computed from stored entities | context, report, diff, trajectory |

- **Split definition from invocation** (Tool vs ToolCall).
- List the key fields that trace to FRs and NFRs, and the relationships (`Session 1──* Task 1──* Step`).
- **Find the source of truth.** Often it's an **append-only log** and everything else is a view of it. One choice like that can deliver several NFRs at once: durability, observability, resume, evals.
- Record new terms in the glossary as they settle.

## 8. Playback

Before ending, give a summary of about 60 seconds: **what** it is · **actors** · **FRs by actor** · **success** · **scale numbers** · **NFRs** · **core data and source of truth** · **out of scope**. Then ask: "Anything you'd like to change?"

- **It's a contract:** the user confirms or redirects now.
- **It's a checklist:** `/spec`, `/architecture` and `/design` each pick up their part of it, and every item should be visibly handled by the end.
