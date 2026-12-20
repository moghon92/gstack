# Learnings from `moonlight-echo/tropical-dice`

Source: https://gitlab.com/moonlight-echo/tropical-dice (cloned at `74f909a`, last commit 2026-10-06). I only read the files. Nothing was installed or run. Paths below are relative to the repo root.

## 1. What the repo is

This is the code repo for a paid "Software Design Mastery" course (`README.md`: "Code examples for the Software Design Mastery program"). The content is organized by level: `1_core_level_1` … `9_master_level_3`, plus dated `labs/`. It has about 207 Python files (~16k LOC), and each lesson comes with a `lecture_notes.md`. Exercises use an `exercise.py` / `solution.py` / `analysis.md` triad. Every lesson is its own uv project (54 `pyproject.toml` files, all `requires-python = ">=3.14"`). FastAPI, Pydantic and pydantic-settings show up only in a few lessons. It is teaching material rather than a production codebase: there is no CI, no lint config and almost no tests. The value is in the **design guidance and the recurring "AI Guardrail" sections**, not in the tooling.

## 2. Python practices observed

| Practice | Evidence | vs. draft pack |
|---|---|---|
| **No tool config at all.** pyproject has only `[project]`. Strict typing exists only as an editor setting: `"python.analysis.typeCheckingMode": "strict"` in `.vscode/settings.json:2` (commit `ebc4965`). No ruff, no pre-commit, no CI. The only tool mention is `mypy` in `labs/26-06-25/type_annotations/exercise.md:6`. | `.vscode/settings.json` | **Contradicts** in that strictness lives in the IDE. Gstack should put it in `pyproject.toml` (`[tool.pyright] typeCheckingMode = "strict"`) so agents and CI enforce it too. |
| **Layout by responsibility, not technical type**: `src/transactions/`, `src/reports/`, `tests/` mirrors `src/`, plus `scripts/` and `docs/`. pytest is wired with `[tool.pytest.ini_options] pythonpath = ["src"]`. | `5_system_level_2/4_project_structure/lecture_notes.md` ("A better approach is grouping by responsibility"); `.../finance_app/pyproject.toml`; `.../finance_app/docs/structure.md` | **Extends** (the pack says nothing about layout yet). |
| **Modern typing**: PEP 695 `type RoomNumber = int`, `X \| None`, `Self`, builtin generics. The notes explicitly flag `from typing import List, Dict` as an AI habit. | `3_core_level_3/2_invariants/main.py:6-7`; `3_core_level_3/1_types/lecture_notes.md:342-390`; `3_core_level_3/exercise_wildlife/solution.py:4` | **Extends**. One catch: plain `type` aliases add no safety, and the course itself replaces them with value objects when they are "too dangerous" (`3_core_level_3/2_invariants/lecture_notes.md`, "Final structure"). |
| **Frozen dataclasses everywhere** (73 files). Value objects validate in `__post_init__`. `slots=True` is rare (3 files). | `3_core_level_3/3_domain_building_blocks/main.py:17-47` | **Confirms**. |
| **Pydantic only at boundaries**: request models in the FastAPI adapter, `BaseSettings` for config. The domain stays on dataclasses. | `6_system_level_3/exercise_equipment_rental/solution/app.py:23-30`; `7_master_level_1/1_build_vs_buy/models.py:6`; `7_master_level_1/3_config_vs_convention/2_settings_object.py:4-7` | **Confirms**. It also **extends** the idea to config: required settings get no default, so the app fails fast at startup (`3b_better_fail_fast.py`). |
| **Protocol for seams** (37 files), written from the consumer's side. ABC only when implementations share workflow. | `4_system_level_1/3_protocol_abc/lecture_notes.md:12,95`; `6_system_level_3/exercise_equipment_rental/solution/ports.py` | **Confirms**. |
| **`StrEnum` state + guard methods. Zero `match` statements** in the whole repo. | `3_core_level_3/4_protecting_domain/main.py:77-88` | **Contradicts** the `Enum + match` idiom in part. Simple transitions use `if status is not X: raise` guards. |
| **Errors**: a custom hierarchy rooted at a domain base (`FinanceError`), structured fields on each exception, `raise ... from error` translation at adapters, and `T \| None` for expected absence. | `5_system_level_2/3_error_handling/error_handling_exceptions.py:9-76,120-123`; `lecture_notes.md:256-275`; `explicit_absence.py:18` | **Extends**. The pack has no error policy yet. |
| **DI by constructor or parameter; the logger is a Protocol passed in**, not a module-level global. `functools.partial` is used to pre-bind strategies. | `5_system_level_2/1_cross_cutting_concerns/explicit_logger.py:21-29`; `partial_application.py:34,148` | **Extends** the `Protocol` idiom to cross-cutting concerns. |
| **Sync core, async only in adapters.** | `6_system_level_3/3_async/lecture_notes.md:230-240`; `good_ports_adapters/domain/` vs `bad_async_leak/domain/` | **Extends**. |
| **Functions first; a class only when there is shared context or state.** | `4_system_level_1/1_classes_vs_functions/lecture_notes.md:22,252` | **Extends**. |

## 3. Domain modeling / DDD

- **Value objects** are frozen dataclasses that check their own rules (`3_core_level_3/3_domain_building_blocks/main.py:35-47`):
  ```python
  @dataclass(frozen=True, slots=True)
  class Money:
      amount: Decimal
      def __post_init__(self) -> None:
          if self.amount < 0:
              raise ValueError("Money cannot be negative")
      def __add__(self, other: "Money") -> "Money":
          return Money(self.amount + other.amount)
  ```
- **Entities with a lifecycle** use a mutable dataclass with `_status`, a `create()` factory that fixes the initial state, read-only properties, and transition methods (`3_core_level_3/4_protecting_domain/main.py:46-88`):
  ```python
  def confirm(self) -> None:
      if self._status is not BookingStatus.PENDING:
          raise ValueError("Only pending bookings can be confirmed")
      self._status = BookingStatus.CONFIRMED
  ```
  **Weakness:** `_status` is still a constructor parameter, so `Booking(..., _status=CONFIRMED)` gets around `create()`. `field(init=False)` would close that hole. Transition errors are bare `ValueError`, which is inconsistent with the custom hierarchy taught in `5_system_level_2/3_error_handling`.
- **Hard vs soft rules**: invariants live in the model, and changeable business policy (`PricingPolicy`) stays outside it (`3_core_level_3/2_invariants/main.py:93-95`, lecture "Final structure").
- **"Never silently normalize invalid domain data. Reject it early."** The anti-pattern quoted is `nights = max(nights, 1)` (`3_core_level_3/2_invariants/lecture_notes.md:370-384`).
- **Derived state over stored state**: compute balances, don't cache counters (`5_system_level_2/2_state/derived_state.py:18-22`, `lecture_notes.md:241-262`).
- **Aggregates are explicitly deferred** (`3_core_level_3/3_domain_building_blocks/lecture_notes.md:357`). For concurrency the course uses a repository-level atomic `withdraw_if_funds_available` (`8_master_level_2/2_consistency_vs_availability/2_withdrawal_consistency.py:64`).
- **Events** are frozen, past-tense, transport-neutral dataclasses (`6_system_level_3/4_events/domain/events.py`; "Avoid names that expose infrastructure", `lecture_notes.md:83-88`). The guidance on orchestration vs choreography matches gstack's "events only when something reacts": prefer orchestration when order matters or a failure should stop the flow, and watch for "hidden workflows" (`8_master_level_2/3_orchestration_vs_choreography/lecture_notes.md:355-395`). **Anti-patterns in the code:** `EventHandler = Callable[[object], None]` with an `isinstance` check inside every handler (`domain/event_port.py`, `event_handlers.py:4-6`), and `datetime.now()` hidden inside `TransactionCreated.from_transaction` (`events.py`). That is an implicit clock seam.
- **Duplicated invariant**: `rent_equipment` checks `is_rented` and raises `EquipmentAlreadyRentedError` (`6_system_level_3/exercise_equipment_rental/solution/use_cases.py:33`). Then `Equipment.rent_to` checks again and raises `ValueError` (`domain.py:15`). The same rule ends up in two places with two different error types.

## 4. Testing practices

Testing is thin. There are three test functions in the repo:
- `4_system_level_1/3_protocol_abc/test_importer.py:7-42` uses a **hand-written fake** that satisfies the Protocol structurally. There are no mocks anywhere (0 hits).
- `5_system_level_2/4_project_structure/finance_app/tests/{transactions,reports}/test_*.py` uses behavior-named tests (`test_filter_transactions_by_month_returns_only_matching_month`), inline literal data, one Arrange/Act/Assert, and exact `Decimal` equality.

There is no hypothesis, no fixtures and no conftest. The strongest testing content is prose: "AI generates tests that verify the implementation it just produced … It has not made it cheaper to know what should be tested". Before generating tests, it asks which assumptions, missing rules, edge cases and invariants apply (`9_master_level_3/3_correctness_vs_delivery_speed/lecture_notes.md:193-212`).

## 5. Agent/workflow practices

There are no AGENTS.md/CLAUDE.md files, specs or ADRs, and no sign the repo was built with agents. However, **almost every lesson ends with an "AI Guardrail" section**, 30+ in total (`grep '^#.*AI' **/lecture_notes.md`). Each one names a failure mode of AI-generated code and gives a review question. Examples: broad `except` (`5_system_level_2/3_error_handling/lecture_notes.md:105`), global imports for convenience (`5_system_level_2/1_cross_cutting_concerns/lecture_notes.md:254-269`), whole workflows inside endpoints (`6_system_level_3/1_ports_adapters/lecture_notes.md:266-285`), async creep, extra cached state, bypassing lifecycle methods (`3_core_level_3/4_protecting_domain/lecture_notes.md:330-342`), copying a business rule into a second flow (`2_core_level_2/1_reasons_to_change/lecture_notes.md:272-291`), reaching for inheritance or mixins (`2_core_level_2/2_composition/lecture_notes.md:303`), renaming public fields (`9_master_level_3/1_stability_vs_speed_of_change/lecture_notes.md:235-241`), and `Any` or outdated typing. The exercise `analysis.md` files score designs against the course's own 5-force rubric **CARDS** (Clarity, Alignment, Resilience, Domain integrity, Separation; `1_core_level_1/1_working_code_vs_design/lecture_notes.md:130-160`, e.g. `1_core_level_1/exercise_drone_fleet/analysis.md`).

## 6. Recommended learnings for gstack

| # | Learning | Evidence | Target | Decision |
|---|---|---|---|---|
| 1 | Turn the "AI Guardrail" items into a review checklist of agent-specific smells: broad except, silent normalization, global singletons, logic in endpoints, async creep, cached derived state, bypassed factories, duplicated rules, unintended public-contract renames | `**/lecture_notes.md` AI sections (see §5) | review (+ design) | **Adopt**: this is the most reusable content in the repo, and it is grounded |
| 2 | "Reject, never silently normalize, invalid domain data" | `3_core_level_3/2_invariants/lecture_notes.md:384` | design, python-pack, review | **Adopt**: short, testable rule |
| 3 | Error policy: domain base exception, structured fields, `raise X from e` at adapters, `T \| None` only for expected absence | `5_system_level_2/3_error_handling/error_handling_exceptions.py:9-76`; `lecture_notes.md:256-275` | python-pack | **Adopt**: fills a gap in the pack |
| 4 | Lifecycle entity: `create()` factory, private state, guard methods; use `field(init=False)` for state | `3_core_level_3/4_protecting_domain/main.py:46-88` | python-pack | **Adapt**: close the constructor bypass |
| 5 | Simple transitions use `if status is not X: raise` guards; keep `match` + `assert_never` for exhaustive dispatch over state | 0 `match` uses repo-wide | python-pack | **Adapt**: narrow the "Enum + match" idiom |
| 6 | Put strict typing in `pyproject` (`[tool.pyright]`), not `.vscode` | `.vscode/settings.json:2`; no tool config in any pyproject | python-pack, constitution | **Adopt (as a contrast)**: the IDE-only setting is the anti-pattern |
| 7 | Sync domain core; async only in adapters and orchestration | `6_system_level_3/3_async/lecture_notes.md:230-240` | design, python-pack | **Adopt** |
| 8 | Cross-cutting concerns (logger, clock) are injected Protocols, not globals and not `datetime.now()` in the domain | `explicit_logger.py:21-29` vs `4_events/domain/events.py` | python-pack, design | **Adopt**, and add `Clock` as an explicit seam |
| 9 | Hard invariants in the model, changeable policies outside it as injected objects | `3_core_level_3/2_invariants/main.py:93`; lecture "Final structure" | design | **Adopt** |
| 10 | Prefer orchestration; use events only for independent consequences; flag hidden workflows (handlers that publish more events) | `8_master_level_2/3_orchestration_vs_choreography/lecture_notes.md:355-395` | design, review | **Adopt**: sharpens the existing "events only when something reacts" rule |
| 11 | Typed events: avoid `Callable[[object], None]` plus `isinstance` | `4_events/domain/event_port.py`; `event_handlers.py:4-6` | python-pack, review | **Adopt (anti-pattern)** |
| 12 | An invariant has one owner: don't re-check entity rules in use cases with a different error type | `exercise_equipment_rental/solution/use_cases.py:33` vs `domain.py:15` | review, design | **Adopt (anti-pattern)** |
| 13 | Before writing tests, list assumptions, missing rules, edge cases and invariants. Tests must come from the spec, not the implementation | `9_master_level_3/3_correctness_vs_delivery_speed/lecture_notes.md:193-212` | tdd, spec | **Adopt**: supports spec-first TDD and the case for property tests on invariants |
| 14 | Hand-written Protocol fakes, no mocks; behavior-named tests | `4_system_level_1/3_protocol_abc/test_importer.py:7-35` | tdd, python-pack | **Adopt** |
| 15 | Layout by responsibility; `tests/` mirrors `src/`; `pythonpath = ["src"]` | `5_system_level_2/4_project_structure/` | python-pack | **Adapt**: prefer a real `src/<pkg>` package installed by uv over a `pythonpath` hack |
| 16 | Functions first; a class only for shared context or state | `4_system_level_1/1_classes_vs_functions/lecture_notes.md:22,252` | python-pack, design | **Adopt** |
| 17 | Required settings have no default (`BaseSettings`); fail at startup | `7_master_level_1/3_config_vs_convention/3b_better_fail_fast.py` | python-pack | **Adopt** |
| 18 | A named force rubric (CARDS) for scoring designs | `1_core_level_1/1_working_code_vs_design/lecture_notes.md:152-160` | design / review | **Skip as a brand, but consider a rubric**: it overlaps deep modules and complexity justification |
| 19 | One uv project per lesson, `requires-python >= 3.14`, PEP 695 `type` aliases | 54 `pyproject.toml` | python-pack | **Skip** the per-lesson layout. Pick the Python floor deliberately (§7) |
| 20 | Aliases like `type GuestEmail = str` | `3_core_level_3/4_protecting_domain/main.py:8-10` | python-pack | **Skip**: they give no safety. Use a value object or `NewType` |

## 7. Open questions

1. **Python floor**: the repo targets 3.14 (PEP 695 `type`, `Self`). Should the pack assume 3.12+ syntax, or support 3.10/3.11 for AWS Lambda and CDK runtimes?
2. **State-machine idiom**: keep `match` as the default, or switch to guard methods with `match` reserved for exhaustive dispatch (#5)? And should state be a single enum field or a type per state (a union of dataclasses), which is stronger at making invalid states unrepresentable?
3. **Error types for invariant violations**: always custom domain exceptions, or is `ValueError` acceptable inside value objects?
4. **Result types**: the repo mentions them and still defaults to exceptions (`5_system_level_2/3_error_handling/lecture_notes.md:220-275`). Should the pack forbid, allow, or prefer `Result` for parsing and validation?
5. **Where the AI-guardrail checklist lives**: a section in `review`, a shared reference loaded by `design` and `review`, or the constitution?
6. **Primitive aliases**: ban plain `type X = str` for domain IDs in favour of `NewType` or value objects, or allow them as documentation?
