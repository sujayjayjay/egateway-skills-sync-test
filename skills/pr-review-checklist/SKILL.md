---
name: pr-review-checklist
description: Review a GitHub pull request against the engineering review checklist (tests, security, data changes, observability, docs). Use when someone shares a PR link or number and asks for a review, a second look, or whether it is ready to merge.
---

# PR review checklist

Use this when someone asks you to review a pull request or whether it is ready to merge.

## Read the PR

1. Get the PR with the GitHub tools: title, description, author, base branch, changed files and the diff. For very large PRs, read the files that change behaviour first (source over generated files and lockfiles).
2. Note the CI status if the tools return it.

## Check each item

| # | Check | What counts as a pass |
|---|---|---|
| 1 | Purpose | The description says what changes and why, in plain words. |
| 2 | Tests | Behaviour changes come with new or updated tests. |
| 3 | Secrets | No keys, tokens, passwords or internal hostnames added in code, config or tests. |
| 4 | Data changes | Schema or migration changes are backward compatible, or the PR says how they roll out. |
| 5 | Errors and logs | New failure paths return a clear error and are logged without personal data. |
| 6 | Permissions | New endpoints or tools check who is calling before acting. |
| 7 | Docs | User-facing changes update the docs or the changelog. |

## Report

Reply with:
1. A one-line verdict: **Ready**, **Ready with nits**, or **Needs changes**.
2. The table above with Pass / Flag / N/A per row, and for each Flag the file and line plus one sentence on the fix.
3. At most three other observations, most important first.

Do not post comments, approve or request changes on GitHub unless the person asks you to.
