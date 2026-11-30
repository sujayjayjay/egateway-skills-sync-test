---
name: release-notes-writer
description: Draft customer-facing release notes or a changelog entry from a GitHub repository's merged pull requests. Use when someone asks for release notes, a changelog, or "what shipped" in a repo for a period.
---

# Release notes writer

Use this when someone asks what shipped in a repository, or for release notes or a changelog.

## Get the changes

1. Confirm the repository (`owner/repo`) and the period. Default to the last 7 days if none is given.
2. Use the GitHub tools from the company gateway (find them with `COMPOSIO_SEARCH_TOOLS`, then search pull requests in the repository with merged = true and a date filter). Ignore PRs that were closed without merging.
3. Do not clone the repository, run git commands or open diffs and file lists. Work from each PR's title and the first lines of its description. One or two tool calls should be enough to list the PRs.
4. Skip changes a customer would not notice: CI, lint, tests only, internal refactors, dependency bumps, docs typo fixes. Count how many you skipped.

## Write the notes

Use exactly this structure:

```
## <repo> release notes, <start date> to <end date>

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

## Before you finish

Show the draft. Do not post it anywhere (Slack, GitHub release, email) unless the person asks you to.
