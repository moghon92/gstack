---
name: architecture
description: Write or update the system architecture in .gstack/architecture/architecture.md: C4 context and container diagrams, measurable NFRs per AWS Well-Architected pillar, how each NFR is met, the AWS deployment view, and operability. For new systems and cross-service changes.
disable-model-invocation: true
---

# Architecture

Describe the system above the code: who uses it, which containers it runs as, what qualities it must have (NFRs), and how it is deployed on AWS. The result is the **living architecture** at `.gstack/architecture/architecture.md`, edited in place like a spec; `git diff` is the change record. `/design` works inside it, one change at a time.

Run it when starting a new system, adding or splitting a container (a service, function, queue, database or front end), changing how the system is deployed, or setting NFR targets. Skip it for changes inside one container; say so and point to `/design` or `/plan`.

## 1. Load

- Read the existing `architecture.md` in full, if there is one. You will add, change or remove parts in place. Bump `v<N>` in the title when an existing NFR or container changes.
- Read the specs in `.gstack/specs/` that this touches, `.gstack/GLOSSARY.md`, the ADRs in `.gstack/adr/`, `.gstack/CONSTRAINTS.md` if it exists, and any IaC in the repo (CDK, CloudFormation, Terraform). Existing infrastructure is the starting point; describe what is there before proposing change.
- If a term you need isn't in the glossary, resolve it with `domain-modeling` first. Bounded contexts from there usually map to containers.

## 2. Ask for the numbers

NFRs need targets, and only the user knows most of them. Ask once, in one round, grouped by pillar. Number each question and give a recommended answer, worded so that "yes" accepts it. Ask only where the answer changes the architecture; default the rest and record each default as an assumption. Typical questions:

- Expected load (users, requests per second at peak, data volume and growth).
- Latency target at p95/p99 for the main user action.
- Availability target and the cost of an hour of downtime; RPO and RTO.
- Data sensitivity (PII, payment, health) and any compliance regime.
- Monthly budget, or cost per user or transaction.
- Regions, and whether data must stay in one.

Reject vague answers ("fast", "highly available", "secure") and ask again with a concrete option. Point out targets that contradict each other (99.99% availability on a single-AZ budget).

## 3. Write

Follow [TEMPLATE.md](TEMPLATE.md). Delete sections that don't apply instead of writing "N/A".

**C4 diagrams** in Mermaid, so they render on GitHub with no tools:
- **Level 1, context:** the system as one box, the people who use it, and the external systems it talks to.
- **Level 2, containers:** each separately deployable or running thing (web app, API, function, queue, database), its technology, and how it talks to the others. Use the glossary's names.
- Draw levels 3 and 4 only when the user asks. `/design` covers modules, and the code covers the rest.

**NFRs**, one per pillar of the AWS Well-Architected Framework that applies: operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.
- ID `NFR-###`, one SHALL each, with a number: `NFR-003: The system SHALL return the statement in under 300 ms at p95 at 50 requests/s.`
- Each NFR has a **Checked by**: the test, load test, alarm, IaC check or review that shows it holds. An NFR with no check is a wish.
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

Set `Status: draft`. Show the user the two diagrams, the NFR table, the Well-Architected risks, any contradictions you couldn't resolve, the assumptions you defaulted, and the ADR offers. End your turn.

Approval is an explicit "approved" or "yes" to the whole architecture. Then set `Status: approved`, commit it and any ADRs as `docs: architecture v<N>`, and point the user to `/design` or `/plan`.

## Downstream

- `/design` reads `architecture.md`: modules live inside one container, and contracts between containers follow the container diagram.
- `/plan` gives every NFR that the change affects a task, or an existing check.
- `/verify` runs each in-scope NFR's **Checked by** command where it can, and reports the rest as NOT VERIFIED.

## Common excuses

| Excuse | Reality |
|---|---|
| "We'll figure out the NFRs later." | Latency, availability and cost targets decide the containers. Later means a rewrite. |
| "Highly available" | Not a target. Ask for a number and the cost of missing it. |
| "Multi-region, to be safe." | It multiplies cost and complexity. Tie it to an NFR or drop it. |
| "The diagram is self-explanatory." | Every arrow needs a label: what flows, and how (sync, async, protocol). |
| "Security is handled by AWS." | AWS secures the cloud; IAM, data and network choices in it are yours. |
