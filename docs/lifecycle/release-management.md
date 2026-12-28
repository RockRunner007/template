# Release Management

How to version, document and ship releases.

## Versions

Use [semantic versioning](https://semver.org/), `MAJOR.MINOR.PATCH`:

| Change | Example | Bump |
|--------|---------|------|
| Breaking change or removed feature | `1.2.3` to `2.0.0` | Major |
| New backward-compatible feature | `1.2.3` to `1.3.0` | Minor |
| Bug or security fix | `1.2.3` to `1.2.4` | Patch |

`0.x` versions are for early development. Mark prereleases with a suffix, such as `2.0.0-rc.1`.

## Changelog

Keep a `CHANGELOG.md` in the [Keep a Changelog](https://keepachangelog.com/) format, written for the people who use the project:

```markdown
## [1.3.0] - YYYY-MM-DD

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
```

## Release checklist

**Prepare**

- [ ] Planned work merged, and acceptance criteria verified in staging
- [ ] Tests and security scans pass
- [ ] Version and changelog updated
- [ ] Rollback steps ready
- [ ] Migration guide written if anything breaks
- [ ] Users told in advance about breaking changes

**Release**

- [ ] Tag `vX.Y.Z` on `main` and publish a GitHub release
- [ ] Deploy using the [deploy runbook](../runbooks/deploy.md)
- [ ] Run smoke tests and watch metrics

**Afterward**

- [ ] Announce the release and update the docs
- [ ] Hold a retrospective if there were problems

## Hotfixes

Use a hotfix for data loss, security problems, outages or a broken major feature. Everything else waits for the next release.

1. Branch from the released tag.
2. Make the smallest fix, with a test that reproduces the bug.
3. Get a review, bump the patch version, then follow the release checklist.
4. Merge the fix back to `main`.

## Automation

This template has no release workflow. When you add one, automate the version bump, changelog, tag and GitHub release.

To remove a feature, follow the [deprecation policy](deprecation-policy.md).
