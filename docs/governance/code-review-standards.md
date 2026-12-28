# Code Review Standards

Reviews check that a change is correct, secure and easy to maintain. Aim to give a first response within one working day.

## Authors

- [ ] Small, focused pull request that uses the template
- [ ] Spec or issue linked
- [ ] Self-reviewed, with tests and checks passing
- [ ] Breaking changes, migrations and deployment steps described
- [ ] Screenshots included for visual changes

## Reviewers

- [ ] Meets the acceptance criteria
- [ ] Tests cover the new behavior, edge cases and errors
- [ ] Input is validated and errors are handled
- [ ] No secrets, injection risks or missing permission checks
- [ ] No obvious performance problems at expected scale
- [ ] Logs help with debugging and contain no sensitive data
- [ ] Clear to someone new to the code
- [ ] Backward compatible, or the break is documented

For **bug fixes**, check that the change fixes the root cause and has a regression test. For **dependency updates**, use the [dependency checklist](dependency-management.md). For **docs**, check that commands and examples work.

## Specs

- [ ] A developer could build it from the user stories
- [ ] Acceptance criteria can be tested ("p95 under 200 ms", not "fast")
- [ ] Edge cases, dependencies, security and performance are covered
- [ ] Open questions are marked `[NEEDS CLARIFICATION: question]`

## Approvals

Code needs the approvals listed for its [risk level](change-management.md#risk-levels). Documentation needs one.

**Block the merge** for failing checks, missing tests, secrets, security vulnerabilities, a schema change without a migration, or no linked spec or issue.

## Writing comments

- Explain the problem and suggest a fix. "This loop is O(n²) and could be slow with 10,000 users; a set lookup would fix it" is useful. "This is inefficient" is not.
- Ask before assuming: "Have you considered X? I'm concerned about Y."
- Say which comments must be fixed and which are optional.
- Point out good work too.

Further reading: [Google's code review guide](https://google.github.io/eng-practices/review/)
