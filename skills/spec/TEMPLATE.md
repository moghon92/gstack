# Spec template

Copy into `.gstack/specs/<capability>/spec.md`. Delete sections that don't apply.

```markdown
# Spec: <Capability> — v1
Status: draft | approved | implemented

## Problem
The problem, from the user's perspective.

## Solution
The solution, from the user's perspective. No modules, schemas or libraries.

## User Stories
### US1: <title> (P1)
As a <actor>, I want <capability>, so that <benefit>.
- Why P1: <why this priority>
- Independent test: <how this story can be demonstrated on its own>

### US2: <title> (P2)
…

## Requirements

### FR-001: The system SHALL <one behavior>.
Stories: US1

#### Scenario: <name>
- GIVEN <state, with concrete values>
- WHEN <action>
- THEN <observable outcome>

#### Scenario: <error or edge path>
- GIVEN …
- WHEN …
- THEN …

### FR-002: The system SHALL …

## Edge Cases
- <boundary, empty, concurrent, failure-of-dependency cases and which FR handles each>

## Success Criteria
- SC-001: <measurable, technology-agnostic outcome, e.g. "a user completes checkout in under 3 steps">

## Test Seams
- <seam>: catches <…>; misses <…>

## Assumptions
- <informed default taken where information was missing>

## Out of Scope (Deferred)
- <idea discussed and pushed to a later version>

## Open Questions
- [NEEDS CLARIFICATION: <question that would change scope, security or UX>]
```
