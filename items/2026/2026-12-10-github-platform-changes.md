# GitHub's week: pull_request_target blocked in public repositories, SHA-256 Git repositories, and eight-hour user tokens

```json
{
  "id": "2026-12-10-github-platform-changes",
  "date": "2026-12-10",
  "title": "GitHub's week: pull_request_target blocked in public repositories, SHA-256 Git repositories, and eight-hour user tokens",
  "kind": "feature",
  "summary": "GitHub announced three changes in the week of November 30. Since 2026-12-02, affected public repositories block workflows triggered by pull_request_target unless a policy allows them, because such workflows run with the base repository's secrets while handling code from a fork. On 2026-12-03, repositories that name their objects with SHA-256, 64-character identifiers, entered public preview; an existing repository cannot be converted. And from 2027-01-05, new GitHub Apps and OAuth apps can only issue user tokens that expire after eight hours. Softanza's thirteen repositories checked use no pull_request_target workflow.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "The blocking change breaks nothing of Softanza's: none of the thirteen repositories checked uses pull_request_target, and only three have workflows. SHA-256 repositories mean that every Softanza tool reading commit identifiers must accept 64 characters as well as 40, a check for the estate's own tools."
  },
  "areas": ["softanza"],
  "domains": ["code", "security"],
  "concerns": ["correctness"],
  "actions": [
    {"area": "softanza", "do": "Central: check the estate's tools that read or write Git commit identifiers (Radar's, Testoor's, the mailbox tools) for an assumption of 40 characters, so that SHA-256 repositories with 64-character identifiers read correctly", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "GitHub Actions will block pull_request_target by default in affected public repositories", "url": "https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/", "by": "GitHub", "read": "2026-12-10"},
    {"title": "SHA-256 Git repositories are now in public preview", "url": "https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/", "by": "GitHub", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["github", "ci", "git", "sha-256", "tokens"]
}
```

## What happened

| date | change |
|---|---|
| 2026-12-02 | Affected public repositories block workflows triggered by `pull_request_target` unless an Actions event policy allows them. Such workflows run with the base repository's secrets while handling code from a fork. The fix is `pull_request`, or a policy scoped to named workflow files. |
| 2026-12-03 | Repositories naming their objects with SHA-256, 64-character identifiers, enter public preview; an existing repository cannot be converted, and Git 2.30 or later is needed. |
| from 2027-01-05 | New GitHub Apps and OAuth apps can only issue user tokens that expire after eight hours, renewed with refresh tokens. |

## Why it matters to Softanza

Thirteen of Softanza's repositories were checked on 2026-12-10: none uses `pull_request_target`, and only three have
workflows at all, so the blocking change breaks nothing. SHA-256 repositories matter later: any tool of the estate that
reads a commit identifier as exactly 40 characters will misread one of 64.

## What we do

- Send to Central: check the estate's tools for a 40-character assumption about commit identifiers.
- Look again by 2027-03-10.

## Sources

- GitHub changelog, [pull_request_target blocked by default](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/), 2026-12-02.
- GitHub changelog, [SHA-256 Git repositories](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/), 2026-12-03.
