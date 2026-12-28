# Dependency Management

How to choose, update and retire third-party packages.

## Adding a dependency

- [ ] Needed, and not simple to write or already covered by another package
- [ ] Actively maintained, with a good security record
- [ ] License allowed (see below)
- [ ] From the official registry, with the name checked for typosquatting
- [ ] Lock file committed

## Updating

| Type | When | How |
|------|------|-----|
| Security fix | Based on [severity](../testing/security-testing.md#fix-times) | Pull request, tests, prompt release |
| Patch | Monthly | Grouped Dependabot pull request |
| Minor | Monthly | Read the changelog, then review as normal |
| Major | Planned, at least quarterly | Own branch, migration guide, staging test |

Dependabot is configured in `.github/dependabot.yml`. It covers GitHub Actions only, so add your package ecosystem.

Before merging an update:

- [ ] Changelog read, and breaking changes handled
- [ ] Tests pass and no new vulnerabilities are reported
- [ ] License unchanged or still allowed
- [ ] Performance checked if it is on a critical path

## Licenses

| License | Policy |
|---------|--------|
| MIT, Apache 2.0, BSD, ISC | Allowed |
| LGPL, MPL | Review first |
| GPL, AGPL | Legal review before use |
| Commercial, custom or none | Not without approval |

This is a starting policy, not legal advice. Confirm it with whoever handles legal questions for your organization.

## Retiring a dependency

When a package is deprecated or abandoned, record it as tech debt, pick a maintained replacement using the checklist above, and migrate before the next major upgrade. Remove unused packages as you find them.
