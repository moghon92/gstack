---
name: python
description: gstack's Python conventions: uv, ruff, pyright strict and pytest in pyproject.toml; strict Pydantic domain models; DomainError hierarchy; Protocol seams. Use when writing, designing, setting up or reviewing Python code.
---

# Python

Defaults for Python 3.12+ projects. A documented project standard (`.gstack/CODING_STANDARDS.md`, ADRs) overrides anything here. For the review checklist, see the Python section of `ai-guardrails`.

## Tooling

Everything is configured in `pyproject.toml`, never in editor settings, so the agent, CI and every editor run the same checks. Start a new project with `uv init --package <name>` (it creates a `src/<pkg>/` layout), then:

```toml
[project]
requires-python = ">=3.12"

[dependency-groups]
dev = ["pytest", "ruff", "pyright"]   # add "hypothesis" for property tests on invariants

[tool.ruff]
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM", "RUF", "C90", "PLR09"]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.pylint]
max-args = 5
max-branches = 12
max-statements = 50
max-returns = 6

[tool.pyright]
typeCheckingMode = "strict"
pythonVersion = "3.12"

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --strict-markers"
```

`C90` and `PLR09` put the complexity limits in the linter, so they hold on every edit without anyone remembering them. Raising a limit is a change to the quality bar (`constraint-driven-development`), not a per-function `# noqa`.

The checks `/verify` runs: `uv run pytest`, `uv run ruff check`, `uv run ruff format --check`, `uv run pyright`, and `uv run lint-imports` once the project has an import-linter contract.

Layout by responsibility, not by technical type: `src/<pkg>/<area>/` with the domain, its ports and its adapters together. `tests/` mirrors `src/<pkg>/`. Functions first; use a class only when there is shared state or context.

## Module interfaces

A package's interface is its `__init__.py`: a reader opens that one file to learn how to use the package.

```
src/<pkg>/agent/
├── __init__.py        # the interface: re-exports, __all__, contract docstring
├── loop.py            # implementation, reached only through __init__.py
├── policy.py
└── model.py           # public Protocol that outside adapters implement
```

- `__init__.py` imports, and lists in `__all__`, only what callers outside the package need: the entry points, the types they pass in and get back, the errors they are expected to catch, and the Protocols outside adapters implement. Everything else stays in its own file and is never imported into `__init__.py`. A long `__all__` is a shallow module.
- Its docstring states what types can't: invariants, error modes, ordering rules.
- Filenames are plain (`loop.py`, not `_loop.py`). The boundary is enforced by a tool, not a naming convention.
- Callers import from the package (`from pkg.agent import run_agent`), never from its implementation files.
- Enforce it with `import-linter` (add it to the `dev` group): a contract that code outside `pkg.agent` imports only `pkg.agent` and the public files that hold its outside adapters' Protocols. Check the contract syntax against import-linter's docs for your version, and run `uv run lint-imports` with the other checks.

## Domain models: strict Pydantic

`strict=True` turns off coercion, so `"10"` is rejected instead of silently becoming `10`. Invalid data is rejected, never corrected.

```python
from decimal import Decimal
from typing import NewType, Self
from pydantic import BaseModel, ConfigDict, PrivateAttr, model_validator

AccountId = NewType("AccountId", str)

class Money(BaseModel):                       # value object
    model_config = ConfigDict(strict=True, frozen=True)
    amount: Decimal

    @model_validator(mode="after")
    def _exact_cents(self) -> Self:
        if self.amount != self.amount.quantize(Decimal("0.01")):
            raise InvalidAmount(amount=self.amount)
        return self
```

- **Value objects:** `frozen=True`. Rules in `@model_validator(mode="after")`. Behavior as methods that return new instances.
- **Entities:** `validate_assignment=True`, so every assignment is re-checked. Lifecycle state goes in a `PrivateAttr`, set only by the factory and changed only by guard methods:

```python
class Booking(BaseModel):
    model_config = ConfigDict(strict=True, validate_assignment=True)
    id: BookingId
    _status: BookingStatus = PrivateAttr(default=BookingStatus.PENDING)

    @classmethod
    def create(cls, id: BookingId) -> Self:
        return cls(id=id)

    def confirm(self) -> None:
        if self._status is not BookingStatus.PENDING:
            raise InvalidTransition(entity="Booking", from_=self._status, to=BookingStatus.CONFIRMED)
        self._status = BookingStatus.CONFIRMED

    @property
    def status(self) -> BookingStatus:
        return self._status
```

- **IDs:** `NewType`, or a value object when the ID has rules. Never a bare `str` or `type X = str`.
- **Money:** `Decimal`, never `float`.
- **Derived values** are computed (`balance` from transactions), not stored.
- **Pydantic at the edges too:** request models and settings. Required settings (`pydantic-settings` `BaseSettings`) have no default, so a missing one fails at startup.

## States

- **Simple transitions:** an `Enum` plus guard methods, as above.
- **Exhaustive dispatch over states:** `match` with `case _: assert_never(state)`, so pyright flags a new state nobody handles.
- **States that carry different data:** a type per state, joined in a discriminated union, so a field can't exist in a state where it's meaningless:

```python
class Pending(BaseModel):
    model_config = ConfigDict(strict=True, frozen=True)
    kind: Literal["pending"] = "pending"

class Shipped(BaseModel):
    model_config = ConfigDict(strict=True, frozen=True)
    kind: Literal["shipped"] = "shipped"
    tracking: TrackingNumber

OrderState = Annotated[Pending | Shipped, Field(discriminator="kind")]
```

## Errors

```python
class DomainError(Exception):                 # NOT ValueError
    """Base for rule violations callers are expected to handle."""

class InvalidAmount(DomainError):
    def __init__(self, *, amount: Decimal) -> None:
        super().__init__(f"amount must be positive with at most 2 places: {amount}")
        self.amount = amount
```

- `DomainError` does **not** subclass `ValueError`. Pydantic wraps `ValueError` raised in validators into `ValidationError`; any other exception passes through unchanged. So rule violations surface as `DomainError`, and type or shape problems as `ValidationError`.
- Each error has structured fields, not just a message.
- Adapters translate infrastructure failures with `raise StorageUnavailable(...) from err`.
- Catch specific exceptions only. `except Exception` belongs at the top-level boundary that logs and reports.
- Exceptions are the default. Return `T | None` only for expected absence (`find_by_id`). Use a result type only where validation must collect several errors at once.

## Seams

- Write a `Protocol` on the caller's side, naming only what the caller needs. It lives in the caller's package, beside the code that calls it, and is exported from that package's `__init__.py` when adapters live elsewhere. Each Protocol sits with its caller; a project-wide `interfaces.py` separates them from the code that gives them meaning.
- A module with one implementation and nothing to swap in tests has no Protocol or ABC: its exported functions are its interface.
- Time, randomness, IDs, storage, network and logging are always behind a seam. A `Clock` is the usual first one:

```python
class Clock(Protocol):
    def now(self) -> datetime: ...
```

- Tests use hand-written fakes that satisfy the `Protocol`, not `mock.patch`.
- The domain core is synchronous. Async lives only in adapters and the orchestration that calls them.

## Tests

- pytest, one behavior per test, named after the spec scenario (`test_fr004_refuses_overdraft`).
- Expected values come from the spec as literals, never recomputed the way the code does.
- Exact `Decimal` equality for money.
- Property tests with `hypothesis` for invariants that must hold for every input (e.g. "balance never below zero").
