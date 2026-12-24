# Architecture: <System> — v<N>        Status: draft | approved

## Context (C4 level 1)
```mermaid
C4Context
  title <System>: system context
  Person(customer, "Customer", "<what they do>")
  System(sys, "<System>", "<what it does>")
  System_Ext(pay, "<External system>", "<what it provides>")
  Rel(customer, sys, "<uses for>", "HTTPS")
  Rel(sys, pay, "<calls for>", "HTTPS/JSON")
```

## Containers (C4 level 2)
```mermaid
C4Container
  title <System>: containers
  Person(customer, "Customer")
  System_Boundary(b, "<System>") {
    Container(web, "Web app", "React, CloudFront + S3", "<responsibility>")
    Container(api, "API", "Python, Lambda + API Gateway", "<responsibility>")
    ContainerDb(db, "Store", "DynamoDB", "<what it holds>")
    ContainerQueue(q, "Events", "SQS", "<what flows>")
  }
  Rel(customer, web, "Uses", "HTTPS")
  Rel(web, api, "Calls", "HTTPS/JSON")
  Rel(api, db, "Reads/writes", "AWS SDK")
  Rel(api, q, "Publishes", "AWS SDK")
```

| Container | Responsibility | Technology | Owns data | Talks to |
|---|---|---|---|---|
| `api` | <what it does> | <runtime, AWS service> | <tables, buckets> | `db` (sync), `q` (async) |

## Codebase map: `<container>` (C4 level 3)
```mermaid
C4Component
  title <container>: modules
  Container_Boundary(c, "<container>") {
    Component(cli, "cli", "Python package", "<responsibility>")
    Component(core, "<core module>", "Python package", "<responsibility>")
    Component(store, "<storage module>", "Python package", "<responsibility>")
  }
  Rel(cli, core, "calls")
  Rel(core, store, "reads/writes through a Protocol")
```

```text
src/<pkg>/
├── cli/          # <one-line responsibility>          interface: cli/__init__.py
├── <core>/       # <one-line responsibility>          interface: <core>/__init__.py
└── <storage>/    # <one-line responsibility>          interface: <storage>/__init__.py
tests/            # mirrors src/<pkg>/
```

Dependency rules (enforced as import contracts):
- `cli → <core>`; never `<core> → cli`
- `<core>` reaches `<storage>` only through the Protocol it owns

| Entity | Owning module | Source of truth | Relationships |
|---|---|---|---|
| `<Entity>` | `<module>` | <where it is stored> | `<Entity> 1──* <Other>` |

## Scale
| Number | Value (rounded) | So what |
|---|---|---|
| Peak reads/s | ~1K | <design consequence> |

## Non-Functional Requirements
| ID | Pillar | Requirement | Checked by |
|---|---|---|---|
| NFR-001 | Reliability | The system SHALL be available 99.9% of each calendar month. | CloudWatch SLO alarm `<name>` |
| NFR-002 | Performance | The system SHALL <action> in under <n> ms at p95 at <n> requests/s. | `<load test command>` |
| NFR-003 | Security | The system SHALL encrypt all stored customer data at rest with KMS. | `<cfn-guard / CDK assertion test>` |
| NFR-004 | Cost | The system SHALL cost under $<n> per month at the expected load. | AWS Budget alarm `<name>` |

Not applicable: <classic NFR> because <reason>.

## How Each NFR Is Met
| NFR | Pattern | Carried by |
|---|---|---|
| NFR-001 | Multi-AZ managed services; retries with backoff and jitter; idempotent consumers | `api`, `db`, `q` |

## Deployment on AWS
| Facet | Choice | Rationale |
|---|---|---|
| Compute | <Lambda / ECS Fargate / EC2> | <NFR or constraint> |
| Network | <VPC, subnets, ingress, egress> | |
| Storage | <services> | |
| Environments | <dev / staging / prod; accounts> | |
| IaC | <CDK in TypeScript / Terraform> | |
| Sizing | <memory, concurrency, capacity mode> | |

| AWS service | Role | Configuration | NFRs |
|---|---|---|---|
| DynamoDB | store | on-demand, PITR on, KMS key | NFR-001, NFR-003 |

```mermaid
flowchart LR
  subgraph acct["AWS account: prod"]
    subgraph region["<region>"]
      cf[CloudFront] --> apigw[API Gateway] --> fn[Lambda]
      fn --> ddb[(DynamoDB)]
      fn --> sqs[[SQS]]
    end
  end
  user((Customer)) --> cf
```

## Operability
| Metric / SLI | Source | SLO / threshold | Alarm routes to |
|---|---|---|---|

- **Deployment strategy:** <canary / blue-green / rolling>, promotion <dev → staging → prod>
- **Rollback:** <how, and what triggers it automatically>

## Well-Architected Pass
| Pillar | Result | Notes (NFR / decision affected, fix) |
|---|---|---|
| Operational excellence | pass / risk / not applicable | |
| Security | | |
| Reliability | | |
| Performance efficiency | | |
| Cost optimization | | |
| Sustainability | | |

## Assumptions
- <default chosen because the user didn't specify, e.g. "peak 50 requests/s">

## Decisions Worth Keeping
- <decision> → ADR-<nnnn> / not an ADR because …

## Open Questions
- <question, with the NFR it affects>
