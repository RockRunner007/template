# Environment Strategy

How changes move from a laptop to production, and what each environment is for.

| | Development | Staging | Production |
|---|---|---|---|
| **Purpose** | Build and experiment | Test releases | Serve users |
| **Data** | Made up | Made up or anonymized | Real |
| **Deploys** | Any time | On merge to `main` | Approved release |
| **Access** | Developers | Team and testers | Few people, logged |
| **Scale** | Minimal | Similar shape to production | Sized for traffic |
| **Alerts** | None | Team channel | On-call |
| **URL** | _fill in_ | _fill in_ | _fill in_ |

## Rules

- Never copy real customer data into development or staging without anonymizing it.
- Give each environment its own accounts, credentials and network.
- Build once and promote the same artifact, so production runs what you tested.
- Keep differences between environments in configuration, not code.
- Make every environment reproducible from [infrastructure as code](infrastructure-overview.md#infrastructure-as-code).

## Path to production

1. Pull request: automated checks and review.
2. Merge to `main`: deploys to staging.
3. Staging: smoke tests, acceptance checks and any load tests.
4. Approval: based on the change's [risk level](governance/change-management.md#risk-levels).
5. Production: gradual rollout, with the previous version ready to restore.

A blue/green deployment runs the old and new versions side by side and moves traffic across. A canary sends a small share of traffic to the new version first. Either makes rollback quick.

## Configuration and secrets

Keep secrets in a secret manager, separate for each environment. Never commit env files, including examples. Document the names of required settings, not their values:

| Setting | Purpose | Secret? |
|---------|---------|---------|
| _`LOG_LEVEL`_ | _How much to log_ | _No_ |
| _`DATABASE_URL`_ | _Database connection_ | _Yes_ |

See the [secrets runbook](runbooks/secrets-management.md) for rotation.

## Database changes

Old and new code run at the same time during a rollout, so make schema changes in steps:

1. **Add** the new column or table without removing anything.
2. **Write** to both old and new, and copy existing data across.
3. **Read** from the new one.
4. **Remove** the old one in a later release.

- [ ] Tested on a production-sized copy in staging
- [ ] Backup taken
- [ ] Rollback tested
