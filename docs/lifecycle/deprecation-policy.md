# Deprecation Policy

Users should never be surprised by a breaking change. Remove features in stages, with notice and a replacement.

## Stages

| Stage | What users see | What to do |
|-------|----------------|------------|
| **1. Announce** | Works as before | Ship the replacement and migration guide. Note it in the changelog and docs. Tell affected users. |
| **2. Warn** | Works, with warnings | Log a warning that names the replacement and removal version. Track usage. |
| **3. Remove** | Fails with a clear message | Remove it in a major version. APIs return `410 Gone` with a link to the guide. |

Give at least **six months** between announcement and removal, and longer for widely used features. A serious security problem can shorten this; explain why when you announce it.

While a feature is deprecated, fix security and data-loss bugs but don't add to it.

## Before announcing

- [ ] The replacement is available and covers the main uses
- [ ] The migration guide has been tested
- [ ] You know who uses the feature and how much
- [ ] Removal version and date are set
- [ ] Support knows what to tell users

## Before removing

- [ ] The notice period has passed
- [ ] Usage is close to zero, or the remaining users have been contacted
- [ ] The release notes explain the removal

If users can't migrate in time, extend the deadline or help them move.

## Announcement template

```text
Deprecated: [feature]
Replacement: [new feature]
Why: [reason]
Warnings start: [version, date]
Removed in: [version, date]
How to migrate: [link]
Questions: [contact]
```
