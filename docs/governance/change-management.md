# Change Management

How to plan, approve and ship a change according to its risk. The thresholds are starting points; adjust them for your team.

## Risk levels

| Level | Examples | Approval | Testing | Watch after deploy |
|-------|----------|----------|---------|--------------------|
| **1. Low** | Bug fix, text change, docs, internal refactor | 1 reviewer | Unit | Routine alerts |
| **2. Medium** | New endpoint, added database field, dependency update | 2 reviewers | Unit and integration | 1 hour |
| **3. High** | Data migration, auth or architecture change | 2 reviewers, tech lead, security lead | Full suite and staging | 24 hours |
| **4. Critical** | Payment changes, data deletion, service migration | Level 3 plus the service owner | Full suite, staging and a rehearsed rollback | 72 hours |

Move a change up a level if it writes to production data, affects every user, touches several systems, has weak test coverage or is hard to undo.

An urgent security fix can move faster, but it still needs a pull request and one reviewer.

## Before development (levels 3 and 4)

- [ ] Reason for the change and affected systems
- [ ] Technical approach, linked to the spec
- [ ] Rollback plan
- [ ] Owner and timeline
- [ ] Approvals from the table above

## Before deployment

- [ ] Reviews complete, tests and security scans passing
- [ ] Verified in staging
- [ ] Rollback steps written, and tested for levels 3 and 4
- [ ] Backup confirmed if data changes
- [ ] On-call engineer and affected teams told what changes, when, and the expected impact

Follow the [deploy runbook](../runbooks/deploy.md). Roll out levels 3 and 4 in stages, for example 5%, 25%, then 100%, checking metrics at each stage.

## Roll back or fix forward

**Roll back** when any of these is true:

- Data is being lost or corrupted
- The change introduced a security vulnerability
- A critical feature is broken and can't be fixed within 15 minutes
- Error rate is above 1% or five times the baseline
- p99 latency is more than twice the target

**Fix forward** when the problem is minor, affects very few users or can be turned off with a feature flag.

See the [rollback runbook](../runbooks/rollback.md).

## After deployment

- [ ] Error rates, latency and business metrics look normal
- [ ] Changelog and affected runbooks updated
- [ ] Post-mortem scheduled if there was an incident

Useful measures over time: deployment frequency, lead time, change failure rate and recovery time.
