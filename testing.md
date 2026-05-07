# Testing Principles

## Test-Driven Development

Prefer TDD for meaningful logic.

For non-trivial behavior:

1. Write a failing test first
2. Confirm the failure
3. Implement the smallest useful solution
4. Re-run the test
5. Refactor after the test passes

Do not change tests simply to make failures disappear unless the expected behavior has changed.

## Integration Tests

Once a function chain, workflow, or feature path is complete, add an integration test when useful.

Integration tests are especially valuable when testing:
- multiple functions working together
- data transformations across boundaries
- API behavior
- persistence
- third-party integration boundaries
- important business flows

## Mocking

Mock only when necessary.

Prefer real implementations when they are:
- fast
- deterministic
- local
- simple to set up

Use mocks for:
- external APIs
- slow systems
- nondeterministic behavior
- expensive dependencies
- hard-to-control failure cases

Avoid excessive mocking because it can make tests less meaningful.

## What to Test

Test behavior, not implementation details.

Prioritize tests for:
- business rules
- data transformations
- edge cases
- critical user flows
- integration boundaries
- bug fixes
- complex branching logic

Not every frontend component needs a test.

Frontend tests are useful when a component contains:
- meaningful user interaction
- conditional rendering
- important state transitions
- business behavior
- accessibility-sensitive behavior

Avoid testing purely presentational components unless they protect important behavior.
