# Git Workflow

## Branching Model

Use feature branches for all non-trivial work.

Default branch flow:

```txt
feature/* → development → master
```

- `feature/*` branches are used for active work
- `development` is used for integration
- `master` is reserved for stable production-ready code

Do not commit directly to `master`.

Prefer merging completed feature work into `development` first.

---

## Feature Branches

Create focused feature branches with clear names.

Examples:

```txt
feature/add-user-settings
feature/fix-payment-validation
feature/refactor-auth-flow
```

A feature branch should represent one coherent change.

Avoid mixing unrelated work in the same branch.

---

## Commit Style

Use Gitmoji-style commits.

Examples:

```txt
✨ add user settings page
🐛 fix payment validation
♻️ refactor auth flow
✅ add integration tests
🔥 remove unused service
📝 update documentation
```

Commit messages should be short, clear, and action-oriented.

---

## Small Commits

Prefer small, meaningful commits.

Each commit should ideally:
- compile
- pass relevant tests
- represent one logical step
- be understandable in isolation

Avoid large commits that mix:
- feature work
- refactoring
- formatting
- dependency changes
- unrelated cleanup

---

## Squashing

Squashing is allowed when useful.

Use squash commits when:
- a branch has noisy WIP commits
- intermediate commits are not useful to preserve
- the final history becomes easier to review

Do not squash automatically.

Prefer preserving commits when they tell a useful story.

---

## Agent Instructions

When making changes:

1. Keep diffs focused
2. Avoid unrelated cleanup
3. Do not rename or move files unless necessary
4. Separate refactors from behavior changes
5. Suggest a commit message using Gitmoji
6. If the work becomes too large, suggest splitting it into smaller commits or branches

Before merging, ensure relevant tests pass.
