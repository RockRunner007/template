# AGENTS.md

Guidance for AI coding agents. This is the only agent instruction file to edit; `CLAUDE.md`, `.aider.conf.yml` and `.gemini/settings.json` just point here.

## Project

`RockRunner007/template` is a secure, spec-driven template for internal services. It is mostly Markdown and GitHub Actions workflows. The only code is `scripts/analyze-repo.py` (Python 3, standard library only).

## Rules

- Never push to `main`. Work on a `scarlson/{feature}` branch and open a PR using `.github/pull_request_template.md`.
- New features need a spec under `specs/`.
- Keep changes small and follow existing conventions.
- When you move or delete a file, update the links to it.
- Keep workflow `permissions` minimal and pin third-party actions to a commit SHA.

## Checks

There is no build or test suite in the template itself. After changing the analyzer, run `./scripts/analyze-repo RockRunner007/template`.

Projects created from this template should replace this section with their own install, lint and test commands.
