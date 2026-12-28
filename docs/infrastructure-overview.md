# Infrastructure Overview

Describes where the system runs and how it recovers from failure. Replace the blanks and delete what doesn't apply.

## Components

```mermaid
flowchart LR
  U[Users] --> LB[Load balancer]
  LB --> APP[Application]
  APP --> DB[(Database)]
  APP --> CACHE[(Cache)]
  APP --> Q[Queue]
  APP --> EXT[External services]
```

| Component | Service used | Owner | Notes |
|-----------|--------------|-------|-------|
| Hosting and region | _fill in_ | | |
| Load balancer | _fill in_ | | |
| Application | _fill in_ | | |
| Database | _fill in_ | | |
| Cache or queue | _fill in_ | | |
| Secrets | _fill in_ | | |
| Monitoring | _fill in_ | | |

## Infrastructure as code

Define all infrastructure in `infrastructure/terraform/` and change it through pull requests, not by hand. Review the `terraform plan` output before applying it. Keep state in a remote, encrypted, access-controlled location, and never commit state files or secrets.

## Network and security

- [ ] Only the load balancer is reachable from the internet
- [ ] The database and cache accept connections only from the application
- [ ] Traffic is encrypted with TLS 1.2 or later
- [ ] Data and backups are encrypted at rest
- [ ] Each service has its own identity with the least access it needs
- [ ] Administrative access uses multi-factor authentication and is logged

List the compliance requirements that apply, such as GDPR or PCI DSS: _fill in_

## Scaling

| Setting | Value |
|---------|-------|
| Minimum and maximum instances | _fill in_ |
| What triggers scaling | _fill in_ |
| Known limits | _fill in_ |

Run at least two production instances if downtime matters.

## Backup and recovery

| Data | Backup frequency | Kept for | Last restore test |
|------|------------------|----------|-------------------|
| _Database_ | _fill in_ | _fill in_ | _date_ |

- **Longest acceptable outage (RTO):** _fill in_
- **Most data you can lose (RPO):** _fill in_

Test a restore at least twice a year. A backup that has never been restored can't be relied on.

Write down what happens when an instance, the database or the whole region fails, and who acts.

## Cost

- [ ] Resources tagged by owner and environment
- [ ] Budget alerts set
- [ ] Unused resources reviewed monthly
- [ ] Non-production environments shut down when idle

See also [environments](environment-strategy.md), [monitoring](runbooks/monitoring-observability.md) and [deployment](runbooks/deploy.md).
