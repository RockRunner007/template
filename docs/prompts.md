# AI Prompts

Prompt templates for common tasks. Fill in the placeholders before use.

## Project Context

### Placeholders

- PURPOSE
- RUNTIME
- FRAMEWORKS
- INFRA
- CONSTRAINTS

### Task

Return a short JSON object containing these fields filled from provided context.

### Output

JSON with keys: `purpose`, `runtime`, `frameworks`, `infra`, `constraints`.

## Coding Standards

Provide a concise list of project coding standards covering:

- Code formatting and style guidelines
- Linting and static analysis rules
- Testing requirements (unit, integration, security)
- Documentation standards
- Key security checks and practices
- Performance and accessibility considerations

### Example Output Format

- Code must pass all linting and formatting tools configured in CI/CD
- All new code must have unit tests with >80% coverage
- Comments required for complex logic or non-obvious decisions
- All security scanning (CodeQL, dependency checks, secret scanning) must pass
- Performance: API responses <500ms p99, database queries <100ms
- Accessibility: WCAG 2.1 AA compliance for UI components
- PR review required from at least one code owner before merge

## Security Requirements

Provide a concise bullet list of security requirements for code and infrastructure including:

- Secrets handling and credential management
- TLS/encryption requirements
- Logging and audit trails
- Access control and least privilege principles
- Vulnerability scanning and dependency management
- Compliance requirements and security standards

### Example Output Format

- All secrets must be managed via environment variables or secrets manager (no hardcoded credentials)
- TLS 1.2+ required for all external communications
- Audit logs must capture all authentication and administrative actions
- Principle of least privilege for all service accounts and API tokens
- Automated dependency scanning on all pull requests
- Annual penetration testing and security assessments

## Deploy

### Context

You are an expert Release Engineer. A manual production deploy is planned.

### Placeholders

- ARTIFACT_TAG
- TARGET_ENV
- RISK_NOTES (optional)

### Task

Return a concise deploy checklist, one-line CI/CLI commands to run it, key health checks, and escalation criteria.

### Output

- Bullet checklist
- Code lines for commands
- Short escalation note
- Critical metrics and logs to monitor during deploy
- Thresholds that indicate rollback is needed

## Rollback

### Context

- Runbook: `runbooks/rollback.md`

### Placeholders

- CURRENT_TAG
- PREVIOUS_GOOD_TAG
- DETECTED_FAILURES (optional)

### Task

Return a numbered rollback plan, one-line CI/CLI commands to execute it, and post-rollback verification steps.

### Output

- Numbered rollback steps
- One-line CLI commands to execute
- Short verification checklist

## Incident Response

### Placeholders

- INCIDENT_SUMMARY
- START_TIME
- KEY_LOGS (optional)
- SUSPECTED_CHANGE (optional)

### Task

Return a short triage checklist, ordered containment actions with one-line commands where relevant, and a 3-line incident status message.

### Output

- Triage checklist (bullets)
- Ordered containment actions
- 3-line incident status paragraph

## On-Call

### Context

- Runbook: `runbooks/on-call.md`

### Placeholders

- ALERT_SUMMARY
- MONITORED_SERVICE
- CURRENT_STATUS (optional, e.g., `degraded`, `down`, `partial`)

### Task

Return a short triage checklist, a 2-line incident message, and a 1-line escalation note. Include prioritized safe actions.

### Output

- Triage checklist (bullets)
- 2-line incident message
- 1-line escalation note
- Keep instructions terse and minimize risky operations unless necessary

## Secrets Management

### Context

- Runbook: `runbooks/secrets-management.md`

### Placeholders

- SECRET_IDENTIFIER (e.g., AWS access key, API token)
- LOCATION (where the secret was found - repo path, logs, paste site)
- SCOPE (optional - systems/services using the secret)

### Task

Return an ordered remediation plan (revoke/rotate, update services, verify), one-line non-destructive search suggestions, and an incident opening message.

### Output

- Ordered remediation steps
- One-line commands for searching and verification
- Incident opening message
- Emphasize fast revocation, minimal blast radius, and preserving evidence for post-incident analysis
