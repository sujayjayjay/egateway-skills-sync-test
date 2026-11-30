---
name: release-notes-writer
description: Draft customer-facing release notes or a changelog entry from a GitHub repository's merged pull requests. Use when someone asks for release notes, a changelog, or "what shipped" in a repo for a period.
---

# Release notes writer

Use this when someone asks what shipped in a repository, or for release notes or a changelog.

## Get the changes

1. Confirm the repository (`owner/repo`) and the period. Default to the last 7 days if none is given.
2. Use the GitHub tools to list pull requests merged into the default branch in that period. Ignore PRs that were closed without merging.
3. Skip changes a customer would not notice: CI, lint, tests only, internal refactors, dependency bumps, docs typo fixes. Count how many you skipped.

## Write the notes

Use exactly this structure:

```
## <repo> release notes, <start date> to <end date>

**TL;DR:** <one sentence on the most important change for customers>

### New
- <one plain sentence per change, written for a customer> (#<PR number>)

### Improved
- ...

### Fixed
- ...

<N> internal changes (CI, tests, refactors) not listed.
```

Rules:
- One sentence per change. Say what the user can now do or what no longer breaks. No ticket IDs (like PLEN-123), no author names, no internal jargon.
- Leave out an empty section rather than writing "None".
- If a change removes or renames something a customer uses, put it first under a **Breaking** heading above New.
- Link each PR number to its GitHub URL.
- The TL;DR names the single change a customer is most likely to care about, in under 25 words.

## Before you finish

Show the draft. Do not post it anywhere (Slack, GitHub release, email) unless the person asks you to.
