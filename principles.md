# Engineering Principles

## Core Philosophy

Prefer simple, explicit, maintainable code.

Optimize for:
- local reasoning
- clear data flow
- small focused functions
- small focused files
- behavior that is easy to test
- architecture that is easy to change

Avoid cleverness unless it clearly improves readability, correctness, or maintainability.

## Single Responsibility

Functions should do one thing well.

Avoid functions that:
- validate data
- transform data
- perform side effects
- update state
- format output

all at the same time.

Prefer splitting logic into small, composable functions.

## Small Files

Keep files small and focused.

As a guideline, prefer files under roughly 100 lines.

This is not a hard rule, but if a file grows beyond that, consider whether it should be split by responsibility.

Do not split files mechanically if it makes the code harder to understand.

## Data-Driven Design

Think about data flow before implementation.

Before creating components, services, or functions, understand:
- what data enters the system
- how it changes
- where validation happens
- where transformation happens
- where side effects happen
- what data leaves the system

Design functions and components around clear data movement.

## Functional Style

Prefer functional concepts where they improve clarity.

Use:
- pure functions
- composition
- pipelines
- immutable transformations
- explicit inputs and outputs

This applies even inside object-oriented projects.

Avoid unnecessary mutation and hidden state.
