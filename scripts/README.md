# Repository Analyzer

Scores any GitHub repository (0-100) against this template and lists what is missing. Needs Python 3.6+ and no other dependencies.

```bash
./scripts/analyze-repo owner/repo
```

| Variable | Purpose |
|----------|---------|
| `GITHUB_TOKEN` | Needed for private repos. Raises the API limit from 60 to 5,000 requests per hour. |
| `OUTPUT_FORMAT=json` | Prints JSON instead of text. |

The overall score is the average of the category scores (documentation, governance, lifecycle, infrastructure, testing, specs, workflows) and the content checks on `README.md`, `CONTRIBUTING.md` and `SECURITY.md`. The files and weights are in `TEMPLATE_FILES` at the top of `analyze-repo.py`.

A file that can't be fetched counts as missing, so a very low score can mean a bad token, a rate limit or a mistyped repo name.

## JSON examples

```bash
# Score only
OUTPUT_FORMAT=json ./scripts/analyze-repo owner/repo | jq '.overallScore'

# High-priority recommendations
OUTPUT_FORMAT=json ./scripts/analyze-repo owner/repo | jq '.recommendations[] | select(.priority == "HIGH")'
```

To gate CI on the score:

```yaml
- env:
    GITHUB_TOKEN: ${{ github.token }}
    OUTPUT_FORMAT: json
  run: |
    score=$(./scripts/analyze-repo "$GITHUB_REPOSITORY" | jq '.overallScore')
    [ "$score" -ge 70 ]
```
