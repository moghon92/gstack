---
name: architecture
description: Write or update the system architecture in .gstack/architecture/architecture.md: C4 context and container diagrams, the codebase map (modules, source tree, dependency rules, core entities), measurable NFRs per AWS Well-Architected pillar, how each NFR is met, the AWS deployment view, and operability. For new systems and cross-service changes.
disable-model-invocation: true
---

# Architecture

Describe the system above the code: who uses it, which containers it runs as, how each container's code is organized (the **codebase map**), what qualities it must have (NFRs), and how it is deployed on AWS. The result is the **living architecture** at `.gstack/architecture/architecture.md`, edited in place like a spec; `git diff` is the change record. `/design` works inside it, one change at a time.

Run it when starting a new system (including an empty repo, before any code: the codebase map is what you see first), adding or splitting a container (a service, function, queue, database or front end), changing how the system is deployed, or setting NFR targets. Skip it for changes inside one container; say so and point to `/design` or `/plan`.

## 1. Load

- Read the existing `architecture.md` in full, if there is one. You will add, change or remove parts in place. Bump `v<N>` in the title when an existing NFR or container changes.
- Read the specs in `.gstack/specs/` that this touches, `.gstack/GLOSSARY.md`, the ADRs in `.gstack/adr/`, `.gstack/CONSTRAINTS.md` if it exists, and any IaC in the repo (CDK, CloudFormation, Terraform). Existing infrastructure is the starting point; describe what is there before proposing change.
- If a term you need isn't in the glossary, resolve it with `domain-modeling` first. Bounded contexts from there usually map to containers.

## 2. Ask for the numbers

NFRs need targets, and only the user knows most of them. Start from the interview's playback if there is one. Ask once, in one round. Number each question and give a recommended answer, worded so that "yes" accepts it. Ask only where the answer changes the architecture; default the rest and record each default as an assumption.

**Scale first: the 2–3 numbers that drive the design,** each with its "so what". Round hard; the order of magnitude is what matters.
- Load: daily users, peak concurrency, and `requests/s ≈ daily users × actions per day ÷ 86,400` ("about 100K reads/s, so a cache in front of the database").
- The **read/write ratio**: read-heavy points to caches, replicas and precomputing; write-heavy to partitioning, queues and append-only storage.
- Data size and growth, and traffic shape (spikes, hot keys).
- **Pick the right unit.** Sometimes per-unit-of-work numbers matter more than fleet traffic (tokens or minutes per task, file size per upload).

**Then NFRs, asked as trade-offs**, never "should it scale?":

| Trade-off | Question to ask | What it changes |
|---|---|---|
| Consistency vs availability | "Is it OK if a change takes a few seconds to show up?" | Eventual consistency with async fan-out, or strong consistency |
| Latency | "The main action in under 200 ms at p95?" | Precompute, or compute on read |
| Durability | "Can we ever lose a message or payment?" | Replication, a write-ahead log, exactly-once handling |
| Availability | "What does an hour of downtime cost? RPO and RTO?" | Multi-AZ, multi-region, backup and restore |
| Freshness | "How stale can reports be?" | Batch or streaming |
| Geography | "Global, or one region? Must data stay in one?" | Multi-region, CDN, data residency |
| Security | "What data is sensitive (PII, payment, health)? Any compliance regime?" | Encryption, isolation, audit |
| Cost | "Monthly budget, or cost per user or transaction?" | Serverless vs provisioned, caching, retention |
| Autonomy vs control (agents) | "How much should it do without asking?" | Permission tiers, approvals, sandboxing |

Reject vague answers ("fast", "highly available", "secure") and ask again with a concrete option. Keep **durability** (don't lose data) apart from **reliability** (keep working through failures). Point out targets that contradict each other (99.99% availability on a single-AZ budget).

## 3. Write

Follow [TEMPLATE.md](TEMPLATE.md). Delete sections that don't apply instead of writing "N/A".

**C4 diagrams** in Mermaid, so they render on GitHub with no tools:
- **Level 1, context:** the system as one box, the people who use it, and the external systems it talks to.
- **Level 2, containers:** each separately deployable or running thing (web app, API, function, queue, database), its technology, and how it talks to the others. Use the glossary's names.
- Level 4 (classes and functions) stays in the code.

**Codebase map**, for every container that has code. Most projects have one; draw it even then. On an empty repo, derive it from the specs and the interview's playback before any code exists.
- **Modules (C4 level 3):** a component diagram of the container's main modules (its top-level packages), each with its responsibility, and arrows only in the allowed dependency direction.
- **Source tree:** a shallow tree of the top-level packages and folders, each with a one-line responsibility and its interface file (for Python, the package's `__init__.py`).
- **Dependency rules:** which module may depend on which, one line each (`cli → agent`, never `agent → cli`). They become the project's import-boundary contracts (`import-linter` in the `python` skill), so the map is enforced, not just drawn.
- **Core entities:** each entity in glossary terms, sorted with the noun table in `design` step 2: the module that owns it, where it is stored (its source of truth), and how entities relate (`Session 1──* Agent Run 1──1 Checkpoint`).

**NFRs**, one per pillar of the AWS Well-Architected Framework that applies: operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.
- ID `NFR-###`, one SHALL each, with a number: `NFR-003: The system SHALL return the statement in under 300 ms at p95 at 50 requests/s.`
- Each NFR has a **Checked by**: the test, load test, alarm, IaC check or review that shows it holds. An NFR with no check is a wish.
- Each NFR links back to a scale number, an FR, or an extension the spec routed here.
- **Say which classic NFRs don't apply, and why** ("single writer with local state, so consistency isn't a concern"), in a short list under the table.
- IDs are stable, as in `spec`: new ones take the next free number, removed ones are deleted, nothing is renumbered.

**How each NFR is met:** for each NFR, the pattern that meets it and the container or AWS resource that carries it. For example: retries with backoff and jitter, a circuit breaker, multi-AZ, caching, queue-based decoupling, idempotent consumers, encryption at rest with KMS, least-privilege IAM, autoscaling limits, or a lifecycle policy. Every NFR maps to something, or says why it needs nothing.

**Deployment on AWS:**
- a facet table: compute model, networking (VPC, subnets, ingress and egress), storage, environments, IaC approach, and sizing, each with its rationale;
- a services table: each AWS service, its role, its configuration and the NFRs it serves;
- a deployment diagram in Mermaid (a flowchart grouped by account, region, VPC and AZ). If the `aws-architecture-diagram` skill (from AWS's `deploy-on-aws` plugin) is installed, offer it for a draw.io diagram with official AWS icons, saved under `.gstack/architecture/`.

**Operability:** the metrics, alarms and SLOs that prove the NFRs in production, the deployment strategy (canary, blue-green or rolling), and how a bad deploy rolls back.

## 4. Well-Architected pass

Walk each pillar's questions and anti-patterns below against the draft. Record each pillar as **pass**, **risk** (with the NFR or decision it affects and what would fix it) or **not applicable** (with why). Fix what you can in the draft. If the `aws-well-architected-review` skill (from AWS's `aws-core` plugin) is installed and the repo has IaC, offer to run it for a full, best-practice-level review.

| Pillar | Ask | Watch for |
|---|---|---|
| Operational excellence | How do we know it's healthy? How do changes ship and roll back? | Console changes outside IaC; only errors logged; no runbook for the likely failures; no automatic rollback. |
| Security | Who can do what, and how is that granted? How is data protected in transit and at rest? How would we detect misuse? | `*` in IAM actions or resources; long-lived keys; secrets in code or environment variables; public buckets or `0.0.0.0/0` ingress; unencrypted stores or queues; no audit trail. |
| Reliability | What happens when each dependency fails or slows? How do we recover data, and how fast? | Single AZ for stateful parts; retries without backoff or limits; no timeouts; non-idempotent consumers on at-least-once queues; untested backups. |
| Performance efficiency | Where is the latency budget spent? What scales, and what limits it? | Chatty calls across containers; N+1 calls to data stores; no caching where reads dominate; cold starts on the hot path. |
| Cost optimization | What does one transaction or user cost? What runs when idle? | Always-on capacity for spiky load; no budgets or cost alarms; over-provisioned instances; unbounded log or data retention. |
| Sustainability | What runs that doesn't need to? | Idle resources; data kept forever; oversized compute for the work. |

## 5. Decisions worth keeping

For each decision that is hard to reverse, surprising without context, and the result of a real trade-off (choosing serverless over containers, a datastore, single- vs multi-region), offer an ADR through `domain-modeling` at the approval gate. Commit accepted ADRs with the architecture.

## 6. Approval gate

Set `Status: draft`. Show the user the context and container diagrams, the codebase map (module diagram, source tree, dependency rules, core entities), the NFR table, the Well-Architected risks, any contradictions you couldn't resolve, the assumptions you defaulted, and the ADR offers. End your turn.

Approval is an explicit "approved" or "yes" to the whole architecture. Then set `Status: approved`, commit it and any ADRs as `docs: architecture v<N>`, and point the user to `/design` or `/plan`.

## Downstream

- `/design` reads `architecture.md`: modules live inside one container, contracts between containers follow the container diagram, and new files are placed in the codebase map's source tree. A design that adds, splits, moves or removes a top-level module, core entity or dependency rule updates the codebase map itself.
- `/plan` places new files in the source tree when there is no `design.md`.
- `/plan` gives every NFR that the change affects a task, or an existing check.
- `/verify` runs each in-scope NFR's **Checked by** command where it can, and reports the rest as NOT VERIFIED.

## Common excuses

| Excuse | Reality |
|---|---|
| "We'll figure out the NFRs later." | Latency, availability and cost targets decide the containers. Later means a rewrite. |
| "Highly available" | Not a target. Ask for a number and the cost of missing it. |
| "Multi-region, to be safe." | It multiplies cost and complexity. Tie it to an NFR or drop it. |
| "The modules are obvious; we'll see them in the code." | On an empty repo there is no code to see. The map is how you know where the first file goes. |
| "The diagram is self-explanatory." | Every arrow needs a label: what flows, and how (sync, async, protocol). |
| "Security is handled by AWS." | AWS secures the cloud; IAM, data and network choices in it are yours. |
