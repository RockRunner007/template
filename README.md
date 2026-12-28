# Template: Secure Project Blueprint

A language-agnostic starting point for internal services, with spec-driven development, security scanning workflows, and process docs you can adapt.

## Getting started

1. Click **Use this template** on GitHub, or clone the repo.
2. Put code in `src/` and tests in `tst/`, then replace the placeholder steps in `.github/workflows/test-and-build.yml`.
3. Make it yours:
   - Update `AGENTS.md`, and add your copyright line to `LICENSE`.
   - Delete or replace `.github/FUNDING.yml`, which points to this template's author.
   - Turn on **private vulnerability reporting** in the repo's security settings, because `SECURITY.md` links to it.
   - Add a `.github/CODEOWNERS` file if you want automatic review requests.
4. Record your technical choices in the [constitution](specs/memory/constitution.md), then write your first spec by copying the structure of `specs/001-example/`. See [specs/readme.md](specs/readme.md).
5. If your project calls an AI model, use the [AI security checklist](docs/ai-security.md) and [evals](evals/README.md). If not, delete both. Never commit env files, including examples.
6. Fill in the blanks in `docs/`, starting with [first-time setup](docs/runbooks/first-time-setup.md), and delete guides you don't need. The thresholds and time limits are suggested defaults.

## Layout

| Path | Contents |
|------|----------|
| `src/`, `tst/` | Source code and tests |
| `specs/` | Feature specs in [spec-kit](https://github.com/github/spec-kit) format, with examples |
| `docs/` | Process guides, runbooks, [AI prompts](docs/prompts.md) and [stakeholder personas](docs/personas.md) |
| `evals/` | Quality checks for AI output |
| `infrastructure/terraform/` | Infrastructure as code |
| `scripts/` | [Repository analyzer](scripts/README.md), which scores a GitHub repo against this template |
| `_static/` | Sample architecture diagram and threat model to replace with your own |
| `AGENTS.md` | Instructions for AI coding agents |

## Docs

- **Lifecycle:** [features](docs/lifecycle/feature-lifecycle.md), [releases](docs/lifecycle/release-management.md), [deprecation](docs/lifecycle/deprecation-policy.md)
- **Governance:** [code review](docs/governance/code-review-standards.md), [change management](docs/governance/change-management.md), [dependencies](docs/governance/dependency-management.md), [onboarding](docs/governance/onboarding.md)
- **Testing:** [strategy](docs/testing/test-pyramid.md), [security](docs/testing/security-testing.md), [performance](docs/testing/performance-testing.md), [AI security](docs/ai-security.md)
- **Infrastructure:** [overview](docs/infrastructure-overview.md), [environments](docs/environment-strategy.md)
- **Runbooks:** [setup](docs/runbooks/first-time-setup.md), [deploy](docs/runbooks/deploy.md), [rollback](docs/runbooks/rollback.md), [incidents](docs/runbooks/incident-response.md), [on-call](docs/runbooks/on-call.md), [secrets](docs/runbooks/secrets-management.md), [monitoring](docs/runbooks/monitoring-observability.md)
- **Specs:** [tickets](docs/spec-integration/tickets.md), [diagrams](docs/spec-integration/diagrams.md), [knowledge base](docs/spec-integration/knowledge-base.md)

## Workflows

| Workflow | Runs on | Purpose |
|----------|---------|---------|
| `test-and-build` | PRs and pushes to `main` | Placeholder for your build and tests |
| `codeql-analysis` | Manual | Static analysis (set `languages` for your stack) |
| `secret-detection` | PRs and pushes to `main` | gitleaks (organizations need a license key) |
| `container-scan-trivy` | Manual | Trivy filesystem scan |
| `tfsec-iac-scan` | Manual | Terraform scan |

To run a manual workflow automatically, add triggers to its `on:` block:

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
  pull_request:
```

Dependabot checks GitHub Actions versions monthly. Add your package ecosystem in `.github/dependabot.yml`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities through [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
