# Design: <name>        Status: draft | approved

Spec: .gstack/specs/<capability>/spec.md (v<N>)

## Summary
<2–4 sentences: the shape of the solution and the one decision that matters most.>

## Files
```diff
 src/<pkg>/
 ├── <module>/
+│   ├── <new_file>.py      # <one-line responsibility>
~│   └── <changed_file>.py  # <what changes>
 tests/<module>/
+    └── test_<new_file>.py # <scenarios it proves>
```

## Entities Touched
| Entity | New / changed | Owning module | Source of truth |
|---|---|---|---|
| `<Entity>` | new | `<module>` | <where it is stored> |

## Codebase Map Changes
- <module, entity or dependency rule added to / moved in `architecture.md`>, or "none"

## Domain Model
Source of truth: <where each core fact is stored; what is derived from it>

### Value objects
- `<Name>`: <what it holds>; valid when <rule> (FR-###)

### Entities and aggregates
- `<Aggregate>` (root) contains `<Entity>`, …
  - INV-1: <invariant> (FR-###)

### States
| From | Event | To | Guard |
|---|---|---|---|
| pending | confirm | confirmed | <rule> (FR-###) |

### Policies (outside the model)
- `<Policy>`: <what may change, and who supplies it>

### Domain events
- `<SomethingHappened>`: <who reacts, and why an event instead of a call>

## Modules and Seams
| Module | Interface (what callers see) | Hides | Depth note |
|---|---|---|---|
| `<module>` | `<operation(args) -> result>`; raises `<Error>` | <what's inside> | deep / shallow and why |

| Seam | Real adapter | Test adapter | Agreed in spec as |
|---|---|---|---|
| `<Clock>` | system clock | fixed clock | <seam name> |

## Interfaces and Contracts
- **Errors:** <one error shape; domain vs input vs infrastructure; how adapters translate>
- **Validation:** <where outside data enters and is checked>
- **Idempotency:** <which operations, keyed on what>
- **Evolution:** <what's public; how it grows by addition>

## Alternatives Considered
| Option | Trade-off | Outcome |
|---|---|---|
| A: <option> | <cost / benefit> | chosen |
| B: <option> | <cost / benefit> | rejected because <reason> |

## Complexity Tracking
| Choice | Why needed | Simpler alternative rejected because |
|---|---|---|

## Patterns
| Pattern | Where | Forces | Simpler alternative rejected because |
|---|---|---|---|
| Strategy and Adapter | `<PaymentGateway>` (`StripeGateway`, `FakeGateway`) | two providers (FR-###); tests need a fake | a direct client call: no fake, so tests hit the network |
| Command | `<queue entries Refund \| Retry>` | stored now, run later, retried by key | a callback: can't be stored or deduplicated |

Avoided: <pattern a reader would expect>: <why, e.g. Singleton would be a hidden global>

## Guardrail pass
| Check | Result | Why |
|---|---|---|
| <ai-guardrails or python item> | pass / deviation | <reason, e.g. existing project pattern> |

## Decisions Worth Keeping
- <decision>: hard to reverse because …; surprising because …; trade-off … → ADR? yes / no

## Risks and Open Questions
- <risk or question, with the FR it affects>
