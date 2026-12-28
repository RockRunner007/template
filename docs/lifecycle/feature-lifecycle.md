# Feature Lifecycle

The path from idea to production. Each phase ends with a gate. Small changes can combine phases, but shouldn't skip the gates.

| Phase | Owner | Output |
|-------|-------|--------|
| 1. Idea | Product | Problem statement |
| 2. Spec | Product and tech lead | `spec.md` |
| 3. Plan | Tech lead | `plan.md`, `tasks.md`, contracts, data model |
| 4. Build | Engineering | Code, tests, docs |
| 5. Verify | QA and engineering | Test results from staging |
| 6. Release | Release owner | Release notes, rollback plan, deployment |
| 7. Support | Engineering and on-call | Metrics, feedback, retrospective |

## Gates

**1. Idea**

- [ ] The problem and who has it are clear
- [ ] It is worth solving and nobody is already solving it

**2. Spec**

- [ ] Acceptance criteria can be tested
- [ ] Security, performance and edge cases are covered
- [ ] No open `[NEEDS CLARIFICATION]` items

**3. Plan**

- [ ] Every acceptance criterion maps to a task
- [ ] Dependencies and risks are identified
- [ ] Data model and API changes are reviewed

**4. Build**

- [ ] Tasks complete and [reviewed](../governance/code-review-standards.md)
- [ ] Tests and security scans pass

**5. Verify**

- [ ] Every acceptance criterion is checked in staging
- [ ] No critical or high-severity bugs
- [ ] Performance meets its target

**6. Release**

- [ ] [Release checklist](release-management.md#release-checklist) complete
- [ ] Health checks pass and error rates are normal

**7. Support** (about 30 days)

- [ ] Metrics are stable and user feedback is reviewed
- [ ] Lessons are fed back into the spec and docs

If a release goes wrong, see [roll back or fix forward](../governance/change-management.md#roll-back-or-fix-forward).
