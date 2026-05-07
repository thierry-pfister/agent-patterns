# Architecture Principles

## Choose the Right Paradigm

Use the paradigm that best fits the problem.

Prefer functional programming for:
- domain logic
- data transformation
- validation
- rules
- calculation-heavy logic
- pipeline-style workflows

Prefer object-oriented or service-oriented code for:
- APIs
- infrastructure
- third-party integrations
- orchestration
- framework boundaries

## Stack Preferences

This codebase may use different technologies for different strengths.

Preferred tendencies:

- F# for functional domain logic and data-heavy workflows
- C# for APIs, services, orchestration, and third-party integrations
- React for frontend interfaces
- Rust for isolated services where performance, safety, or systems-level control provides a clear advantage

Do not introduce a new service or language casually.

Use Rust or separate services only when the advantage is significant enough to justify the operational cost.

## Data Flow First

Architecture should follow data flow.

Before introducing modules, services, or abstractions, understand:
- where the data starts
- how it is validated
- how it is transformed
- where side effects occur
- where errors are handled
- what the final output should be

Prefer clear pipelines over tangled control flow.

## Boundaries

Keep boundaries explicit.

Separate:
- pure logic from side effects
- domain rules from infrastructure
- data transformation from I/O
- UI state from server state
- orchestration from business logic

## Abstractions

Do not abstract too early.

Prefer duplication over premature abstraction when the duplication is still easy to understand.

Introduce abstraction when:
- the pattern is stable
- duplication causes real maintenance cost
- the abstraction improves readability
- the abstraction reduces future change risk

Avoid abstractions that only exist because code might be reused later.
