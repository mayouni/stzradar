# GitHub will block pull_request_target in public repositories from December 2

```json
{
  "id": "2026-11-08-github-blocks-pull-request-target",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "GitHub will block pull_request_target in public repositories from December 2",
  "kind": "practice",
  "summary": "GitHub announced on November 2, 2026 that from December 2, 2026, GitHub Actions, its service that runs automated jobs on a repository, blocks pull_request_target events by default in every public repository, unless an Actions event policy (a setting that says which events may start a job) allows them. pull_request_target starts a job, with access to the repository's secrets, when someone proposes a change. The block is tried in two periods, November 9 and November 16, 16:00 to 18:00 UTC. Private and internal repositories are not affected.",
  "stance": "adopt",
  "relevance": "low",
  "level": "info",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "If the automated jobs of your public project use pull_request_target, expect them to fail on November 9 and 16 between 16:00 and 18:00 UTC, and to stop from December 2 unless you allow them.",
    "maintainer": "Check your public repositories for pull_request_target before December 2; Softanza's own repositories do not use it."
  },
  "areas": ["softanza"],
  "domains": ["security", "web"],
  "concerns": ["trust"],
  "status": "done",
  "confidence": "read",
  "sources": [
    { "title": "pull_request_target blocked by default December 2", "url": "https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2", "by": "GitHub", "read": "2026-11-08" }
  ],
  "review_by": "2026-12-03",
  "tags": ["ci", "github-actions", "supply-chain"]
}
```

## What happened

Some words first. On GitHub, a **pull request** is a proposed change to a repository (a project and its history). A
**fork** is a copy of a repository under another person's account, and anyone can propose changes from a fork. A
**workflow** is an automated job, run by the GitHub Actions service, that starts on an event such as a new pull
request. **Secrets** are the passwords and keys a repository stores for its workflows.

`pull_request_target` is one such event. It runs a workflow in the setting of the main repository, with access to its
secrets, when a pull request arrives, including one from a fork. If such a workflow runs the code that came with the
fork, that code can steal the secrets or change how the project is built and published.

GitHub's changelog, its page of announced changes, said on November 2, 2026 that from December 2 the event is blocked
by default in public repositories on the GitHub Free, Team and Enterprise Cloud plans, unless an Actions event policy
explicitly allows it. Until then the rule runs in an evaluate mode, which shows what it would block without blocking
it, and it is enforced during two trial periods: November 9 and November 16, 2026, from 16:00 to 18:00 UTC. GitHub
had first planned to enforce it from November 2.

## Why it matters to Softanza

Softanza's own repositories are not affected: on 2026-11-08 we checked six of them, and none has a workflow using
`pull_request_target`. The entry is kept for the people who build their own public projects with Softanza, and for
the dates it carries: a workflow that fails for two hours on November 9 is easier to understand when someone said it
would.

Softanza already follows the practice behind the change: code that comes from outside the project never runs where
the secrets are.

## What we do

- Keep this entry as a notice for readers. It carries no task for another part of Softanza.

## Sources

- GitHub changelog, [pull_request_target blocked by default December 2](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2),
  November 2, 2026, read 2026-11-08.

## Corrections

- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
