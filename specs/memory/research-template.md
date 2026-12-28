# Research Template

Records why a significant technical choice was made, so nobody has to guess later. Use it for choices that are costly to reverse, such as a database, framework, login method or AI model. Skip it for small details and routine updates.

Copy the block below to `specs/NNN-feature-name/research.md`. Keep each decision to a page or two.

```markdown
# Research: [topic]

**Decision:** [what was chosen]
**Status:** Proposed, accepted or replaced by [link]
**Date and owner:** [date, name]

## Question

[What needs deciding, and why now]

## Requirements

- [Must have, with numbers where possible]

## Options

| | Option A | Option B | Do nothing |
|---|---|---|---|
| Meets requirements | | | |
| Cost | | | |
| Security and privacy | | | |
| Team experience | | | |
| Effort to run | | | |
| Effort to replace later | | | |

## Why this one

[The deciding reasons, and why the others were rejected]

## Trade-offs

[What gets worse, and how it will be handled]

## Revisit if

[What would change the decision, such as cost or traffic passing a limit]

## Sources

- [Link, with the date checked]
```

## Tips

- Put the decision first.
- Back up claims about cost, speed and limits with a source or your own test, because they go out of date.
- Say what you don't know.
- When a decision changes, mark the old one as replaced instead of deleting it.

Further reading: [Architecture Decision Records](https://adr.github.io/)
