# Project Constitution

The principles every spec and change must follow. If a spec conflicts with this page, fix the spec or change the constitution first.

## Principles

1. **Specs first.** New features have an approved spec before code. If the plan changes, update the spec too.
2. **Secure by default.** Every spec covers security and privacy. Use the least access needed, and never commit secrets.
3. **Tested.** Every acceptance criterion can be tested, and is.
4. **Reviewed.** Every change goes through a pull request. Nobody pushes directly to `main`.
5. **Simple.** Choose the simplest design that meets the spec. Explain added complexity in the plan.
6. **Documented.** Decisions, docs and diagrams live in the repository and change with the code.

## Technical choices

Fill these in before writing the first plan. Until then, treat each blank as undecided: ask, don't assume.

| Area | Choice | Why |
|------|--------|-----|
| Language and framework | _undecided_ | |
| Data storage | _undecided_ | |
| Authentication | _undecided_ | |
| Hosting | _undecided_ | |
| AI models, if any | _undecided_ | |

Record significant choices with the [research template](research-template.md).

## What a feature needs

| File | When |
|------|------|
| `spec.md` | Always |
| `plan.md` and `tasks.md` | Before building |
| `research.md` | When there is a significant technical choice |
| `data-model.md`, `contracts/`, `diagrams/` | When the feature changes data, APIs or architecture |

Name folders with a three-digit number, such as `specs/004-feature-name/`.

## Detailed rules

These guides hold the details, so they aren't repeated here:

- [Risk levels and approvals](../../docs/governance/change-management.md)
- [Code review](../../docs/governance/code-review-standards.md)
- [Testing](../../docs/testing/test-pyramid.md) and [security testing](../../docs/testing/security-testing.md)
- [Releases](../../docs/lifecycle/release-management.md)
- [Feature lifecycle](../../docs/lifecycle/feature-lifecycle.md)

## Changing this page

Open a pull request that explains the reason, and get two approvals. Then check whether existing specs need to change.
