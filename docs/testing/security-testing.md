# Security Testing

What to check, when to check it, and how quickly to fix what you find.

## Automated checks

| Check | Tool in this template | When |
|-------|-----------------------|------|
| Secrets | gitleaks (`secret-detection`) | Pull requests and pushes to `main` |
| Code | CodeQL (`codeql-analysis`) | Manual until you add triggers |
| Containers and files | Trivy (`container-scan-trivy`) | Manual until you add triggers |
| Terraform | tfsec (`tfsec-iac-scan`) | Manual until you add triggers |
| Dependencies | Dependabot, plus your package manager's audit command | Monthly, and on each change |
| Running app | Not included; [ZAP](https://www.zaproxy.org/) is one option | Staging, before release |

If a secret is ever committed, follow the [secrets runbook](../runbooks/secrets-management.md). Deleting it in a later commit isn't enough.

## Tests to write

- [ ] Requests without a valid login are rejected
- [ ] Expired and altered tokens are rejected
- [ ] Users can't read or change each other's data
- [ ] Ordinary users can't reach admin functions
- [ ] Invalid input is rejected, including injection attempts
- [ ] User content is escaped when displayed
- [ ] Changes that rely on cookies are protected against CSRF
- [ ] Login and other sensitive endpoints are rate limited
- [ ] Error messages and logs don't reveal sensitive details
- [ ] Security headers are set

For features that use an AI model, also use the [AI security checklist](../ai-security.md).

## Manual testing

Test high-risk features by hand before release, and consider an outside penetration test each year. Only test systems you have permission to test. Focus on what scanners miss:

- Bypassing login, password reset or multi-factor authentication
- Reaching another user's data by changing an ID
- Skipping steps or changing amounts in a workflow
- Sending the same request many times at once

## Fix times

| Severity | CVSS | Fix within |
|----------|------|------------|
| Critical | 9.0 to 10.0 | 24 hours |
| High | 7.0 to 8.9 | 1 week |
| Medium | 4.0 to 6.9 | 30 days |
| Low | 0.1 to 3.9 | Next convenient release |

If a vulnerability may have been exploited, follow the [incident response runbook](../runbooks/incident-response.md).

Further reading: [OWASP Top 10](https://owasp.org/www-project-top-ten/) and the [OWASP testing guide](https://owasp.org/www-project-web-security-testing-guide/)
