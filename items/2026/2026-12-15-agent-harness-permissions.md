# Coding agents tighten their permissions: Claude Code's sandbox, Copilot's programs, secrets in CI logs

```json
{
  "id": "2026-12-15-agent-harness-permissions",
  "date": "2026-12-15",
  "updated": "2026-12-29",
  "title": "Coding agents tighten their permissions: Claude Code's sandbox, Copilot's programs, secrets in CI logs",
  "kind": "feature",
  "summary": "Three releases of Claude Code, 2.1.345 to 2.1.347, close gaps in how an agent's commands are allowed: an allow rule no longer covers a command run through xargs, a sandboxed command is no longer approved just because it is sandboxed, hooks of skills can no longer approve actions in auto mode, and a check refuses to delete the home folder or a system folder. On December 10, GitHub Copilot let a model write a short program that calls tools in one step, each call still passing the usual permission prompts and sandbox. On December 8, GitHub's secret scanning of Actions workflow logs became generally available.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "An allow rule written for one command can be reached through another, such as xargs; write rules for what runs, and let a sandbox contain a command without approving it.",
    "maintainer": "Each gap closed here is a case Softanza's tool layer can test: a command reached through another, approval taken from a sandbox, and approval given by a skill's own hook."
  },
  "areas": ["agents", "testoor"],
  "domains": ["agents", "security", "code"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "testoor", "do": "Add three cases to the agent tool layer's tests: an allowed command reached through xargs or a similar runner, a sandboxed command that must still be approved, and an approval given by a skill's own hook that must be ignored", "state": "routed", "dates": {"proposed": "2026-12-15", "routed": "2026-12-29"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Claude Code changelog, 2.1.345 to 2.1.347", "url": "https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md", "by": "Anthropic", "read": "2026-12-15"},
    {"title": "Programmatic tool calling in GitHub Copilot", "url": "https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/", "by": "GitHub", "read": "2026-12-15"},
    {"title": "Secret scanning for GitHub Actions workflow logs is generally available", "url": "https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/", "by": "GitHub", "read": "2026-12-15"}
  ],
  "review_by": "2027-03-15",
  "tags": ["coding-agents", "sandbox", "permissions", "hooks", "secret-scanning"]
}
```

## What happened

| change | where |
|---|---|
| A rule such as `Bash(rm *)` no longer covers the same command run through `xargs`. | Claude Code 2.1.347 |
| A check refuses to delete the home folder, a whole disk or a top-level system folder, even inside a script. | Claude Code 2.1.347 |
| The sandbox keeps the agent's own program read-only; on Linux it starts the system's own `bwrap` and `socat` whatever comes first on the path. | Claude Code 2.1.346 |
| A sandboxed command is checked like any other, no longer approved because it is sandboxed; hooks shipped inside skills can no longer approve. | Claude Code 2.1.345 |
| A model may write a short program that calls several tools at once; each call still passes the permission prompts, hooks and sandbox. | GitHub Copilot, 2026-12-10, preview |
| Secrets printed in Actions workflow logs raise alerts; the alert does not revoke the secret. | GitHub, 2026-12-08, for paid security plans |

## Why it matters to Softanza

Every line closes a path by which an allowed action reached further than its rule: a command through another command,
approval borrowed from a sandbox, approval given by the very package being run. Softanza's agent tool layer decides the
same questions, and last week Testoor took on gates judged by the violations that escape them. These are three
violations to plant.

## What we do

- Propose to Testoor: three escape cases for the agent tool layer.
- Look again by 2027-03-15.

## Sources

- Anthropic, [Claude Code changelog](https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md), versions 2.1.345 to 2.1.347 (the file carries no dates).
- GitHub changelog, [Programmatic tool calling in GitHub Copilot](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/), 2026-12-10.
- GitHub changelog, [Secret scanning for Actions workflow logs](https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/), 2026-12-08.
