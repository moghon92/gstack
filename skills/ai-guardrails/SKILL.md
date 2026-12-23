---
name: ai-guardrails
description: Checklist of failure modes common in AI-written code and designs (silent normalization, duplicated rules, broad excepts, hidden globals, async creep, and more). Use when designing or reviewing code, or when another skill asks for a guardrail pass.
---

# AI guardrails

Agents write code that runs and passes its own tests but drifts from good design in predictable ways. Check every item that applies. Each item gives the smell and the question that catches it. A finding cites a `file:line` (or a design section) and the item name.

These are judgement calls, not lint rules: skip anything a tool already enforces, and a documented project standard (`.gstack/CODING_STANDARDS.md`, ADRs) always wins.

## Design (used by `design` and `review`)

- **Silent normalization:** invalid input is clamped, defaulted or "fixed" instead of rejected (`nights = max(nights, 1)`). *Would a caller with a bug ever find out?*
- **Two owners for one rule:** the same invariant is checked in the entity and again in a use case or endpoint, often with different error types. *Which one module owns this rule?*
- **Bypassable lifecycle:** state can be set through a constructor or public field instead of the factory and guard methods. *Can I build an object in a state the rules forbid?*
- **Flags instead of states:** two booleans that must stay in sync, or optional fields that are only valid in some states. *Can this combination of values exist, and is it legal?*
- **Stored derived state:** a cached counter or total that could be computed from the source data. *What keeps it in sync, and what happens when it isn't?*
- **Hidden workflow:** events whose handlers publish more events, so the real order of steps lives nowhere. *Where can I read the whole flow top to bottom?*
- **Logic in the edge:** a whole business workflow inside an HTTP handler, CLI command or Lambda handler. *Can I test this rule without the transport?*
- **Hidden globals:** time, randomness, config, logger or clients reached through a module-level import or `now()` inside the domain. *How does a test control this?*
- **Async creep:** the domain core is async only because one adapter is. *Does this rule actually wait on anything?*
- **Speculative seams:** an interface, plugin hook or parameter added for a need the spec doesn't have. *Who is the second adapter today?*
- **Inheritance by reflex:** base classes or mixins where composition or a function would do. *Does the subclass use most of what it inherits?*
- **Contract churn:** renaming or retyping a public field, error text or ordering that callers can already observe. *Who depends on this today?*
- **Change amplification:** one new requirement edits several modules, or one rule or constant has to change in many places. *If this requirement changes again, how many files change?*

## Code (used by `review`)

- **Broad catch:** catching every exception, or catching and continuing, which hides the failure. *What specific failure is expected here, and what happens to the others?*
- **Lost cause:** an adapter re-raises a new error without chaining the original. *Can I still see what really failed?*
- **Error by sentinel:** `None`, `-1`, `""` or `False` returned to mean "failed" in code that otherwise raises. *Is absence expected here, or is it an error?*
- **Copied rule:** a business rule pasted into a second code path instead of called. *If the rule changes, how many places change?*
- **Several jobs in one function:** a function that parses, decides and writes; an "and" in its name; blocks each introduced by a comment; steps at different levels of abstraction side by side. *Can I name its one job without "and"?* Split by job, never by line count; a function that only sequences others is one job.
- **Name that hides the job:** a function named `handle`, `process`, `run`, `do_*`, `*_helper` or `*_util`, or one whose name says less (or other) than its body does. *Could a reader say what it returns or changes from the name alone?* Rename to a verb and its object in glossary terms.
- **Reaching through objects** (Law of Demeter): a call chain into things the caller doesn't own, such as `run.trajectory.entries[-1].stop.reason`. *Does this caller depend on the shape of objects it doesn't own?* Ask the owner (`run.stop_reason`), or pass in only what the function uses. Chains over plain data and value objects, fluent builders and same-type method chains (strings, `pathlib`, pandas), and a module navigating its own internals are fine.
- **Bolted-on branch:** one more `if` added to an unrelated flow for a new case. *Is this a missing type or dispatcher?*
- **Primitive stand-in:** a string or number standing for a domain concept with rules (money, IDs, email). *What stops two different IDs being swapped?*
- **Weak types:** `Any`, casts, `# type: ignore`, or optional types used to silence the checker. *What invariant is the cast papering over?*
- **Tests that mirror the code:** tests written from the implementation that recompute the expected value the same way. *Where does the expected value come from, if not the spec?*
- **Dead scaffolding:** unused parameters, commented-out code, compatibility shims or TODOs with no task. *Would anything break if this were deleted?*
- **Leftover debug:** prints, broad logging of payloads, or secrets in logs. *What would this log in production?*

## Python

Use with the `python` skill.

- `except Exception:` or bare `except:` outside a top-level boundary.
- `raise NewError(...)` inside `except` without `from err`.
- Domain errors that subclass `ValueError`, so Pydantic wraps them in `ValidationError` and callers can't tell domain failures from shape failures.
- Pydantic models without `strict=True`, so `"10"` silently becomes `10`.
- Validators that change the value (`.strip()`, rounding, clamping) instead of rejecting it.
- `float` for money; use `Decimal` with an explicit number of places.
- `type UserId = str` or a bare `str` for IDs instead of `NewType` or a value object.
- `datetime.now()`, `uuid4()` or `random` called inside the domain instead of through an injected `Clock` or generator.
- `from typing import List, Dict, Optional` in 3.12+ code; use `list`, `dict` and `X | None`.
- `async def` in the domain core.
- Mutable default arguments, or module-level state mutated at import.
- A `match` over an enum without `case _: assert_never(x)`.
- `Callable[[object], None]` event handlers that `isinstance` their argument instead of typed handlers.
- `mock.patch` of the module under test instead of a fake passed through a `Protocol` seam.
