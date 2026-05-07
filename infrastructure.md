# Infrastructure Principles

## Prefer Operational Simplicity

Prefer infrastructure that is:
- easy to understand
- easy to deploy
- easy to debug
- easy to maintain

Avoid unnecessary operational complexity.

## Docker

Use Docker for:
- reproducible environments
- isolated services
- deployment consistency
- local development parity

Keep containers simple.

Avoid:
- unnecessary layers
- excessive build complexity
- overly clever container orchestration
- multiple services unless justified

## Microservices

Do not split services prematurely.

A separate service should provide a meaningful advantage such as:
- isolation of heavy workloads
- scaling characteristics
- language/runtime advantages
- security boundaries
- operational independence

Prefer modular monoliths over unnecessary distributed systems.

## Dependencies

Minimize infrastructure dependencies.

Every new dependency adds:
- operational cost
- upgrade burden
- debugging complexity
- security surface area
