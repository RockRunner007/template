# Testing Strategy

Use many fast unit tests, fewer integration tests and a small number of end-to-end tests.

| Level | Checks | Aim for | Runs |
|-------|--------|---------|------|
| **Unit** | One function or class, with dependencies mocked | Most of the suite, in seconds | Every commit |
| **Integration** | Components together, such as code and database | Every critical path and failure mode | Every pull request |
| **End-to-end** | A complete user workflow | Only the flows that must never break | Before release |
| **Manual** | Usability and unusual cases | New or changed features | Before release |

See also [security testing](security-testing.md) and [performance testing](performance-testing.md). If the project calls an AI model, add [evals](../../evals/README.md).

## Writing good tests

- Test behavior, not implementation details.
- Cover success, invalid input, failures and permission checks.
- Link tests to the spec's acceptance criteria.
- Add a failing test before fixing a bug.
- Keep tests independent, so they can run in any order.
- Fix or remove flaky tests quickly, because people learn to ignore them.

## Coverage

Start with a minimum of 80%, and aim higher for security-critical code. Coverage shows what isn't tested. It doesn't prove that the rest is tested well.

## Test data

- Use made-up data, never real customer data.
- Create what each test needs and clean up afterward.
- Use a separate database for tests.

## Before merging

- [ ] New behavior has tests at the right level
- [ ] All tests pass in CI
- [ ] Coverage hasn't dropped below the minimum

## Project commands

Add your real commands here and to `.github/workflows/test-and-build.yml`:

| Task | Command |
|------|---------|
| Unit tests | _add_ |
| Integration tests | _add_ |
| End-to-end tests | _add_ |
| Coverage | _add_ |
