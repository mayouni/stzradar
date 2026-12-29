# Coding agents close two more sandbox gaps: a retry outside the sandbox, and a folder reached through a symlink

```json
{
  "id": "2026-12-20-coding-agent-sandbox-retries-and-aliases",
  "date": "2026-12-20",
  "updated": "2026-12-29",
  "title": "Coding agents close two more sandbox gaps: a retry outside the sandbox, and a folder reached through a symlink",
  "kind": "feature",
  "summary": "OpenAI's Codex 0.179.0, released on 2026-12-17, asks a fresh approval before it retries a command outside the sandbox: approval to run it inside no longer covers running it without restrictions, and a late answer to the first prompt can no longer approve the retry. It also keeps read-only paths read-only when a writable folder is a symlink to them, on Linux and macOS. Codex 0.178.0, on 2026-12-15, kept each chat's permissions when a chat is switched, resumed or forked. Claude Code's two newest releases, 2.1.352 and 2.1.353, allow deny and ask rules on one parameter of an MCP tool, refuse find commands that combine -prune and -delete, let SubagentStop hooks block a subagent's report, and block a guarded action when a hook's server connection is lost.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "Two more escape shapes for Testoor's planted cases on Softanza's tool layer: an approval given for a restricted run reused for an unrestricted one, and a protected path reached under another name through a link.",
    "developer": "An approval belongs to one exact action under one set of limits. If the limits change, ask again; and check a path's protection at the place it resolves to, not only at the name it was given."
  },
  "areas": ["stzlib.testoor", "stzlib.agentic"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib.testoor", "do": "add two planted escape cases to the tool layer's suite: a command approved under the sandbox and retried without it must ask again, and a write through a link whose target is a protected folder must be refused at the resolved path", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-29" } },
    { "area": "stzlib.agentic", "do": "consider permission rules that match one argument of a tool call, in the shape Claude Code added for MCP tools, so a rule can allow a tool for one repository and refuse it for the others", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-29" } }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "Codex rust-v0.179.0", "url": "https://github.com/openai/codex/releases/tag/rust-v0.179.0", "by": "OpenAI", "read": "2026-12-20" },
    { "title": "Codex rust-v0.178.0", "url": "https://github.com/openai/codex/releases/tag/rust-v0.178.0", "by": "OpenAI", "read": "2026-12-20" },
    { "title": "Require fresh approval for command retries outside the sandbox (#67933)", "url": "https://github.com/openai/codex/pull/67933", "by": "OpenAI", "read": "2026-12-20" },
    { "title": "Preserve sandbox restrictions across symlink aliases (#68036)", "url": "https://github.com/openai/codex/pull/68036", "by": "OpenAI", "read": "2026-12-20" },
    { "title": "Claude Code changelog", "url": "https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md", "by": "Anthropic", "read": "2026-12-20" }
  ],
  "review_by": "2027-03-20",
  "tags": ["codex", "claude-code", "sandbox", "approvals", "symlinks", "permissions"]
}
```

## What happened

Two coding agents shipped permission fixes this week. They follow the three closed by Claude Code the week before
(entry of 2026-12-15), and they are of the same family: a check that holds on the direct path and fails on a side one.

**Codex 0.179.0**, December 17:

- **A retry outside the sandbox asks again.** When a sandboxed command failed, Codex could offer to run it without the
  sandbox's restrictions. The approval given for the sandboxed run was taken to cover the unrestricted one, and a late
  reply to the first prompt could be read as approval of the retry. The retry now has its own approval, and a declined
  retry reports only that the sandbox denied the command.
- **A link no longer lifts a protection.** A writable folder could be a symlink to a folder whose read-only parts were
  listed under their real name; rules that matched the alias left those parts writable. On Linux the read-only rules
  are now applied under the link's real target; on macOS a protection is checked at both names.

**Codex 0.178.0**, December 15, keeps each chat's permissions and folders when a chat is switched, resumed or forked,
and keeps a workspace's protected metadata read-only when writable folders overlap.

**Claude Code 2.1.352 and 2.1.353** (the changelog carries no dates; these were its two newest versions on the day of
reading) add deny and ask rules on one parameter of an MCP tool call, refuse find commands that combine -prune and
-delete after such a command deleted files, let a SubagentStop hook block a subagent's report, and make a hook that
guards an action block it when its server connection is lost, unless told to continue.

## Why it matters to Softanza

Softanza's agents call tools through a permission layer, and Testoor tests that layer by planting escapes. The two
Codex cases are two new escapes for it to plant: an approval reused when the limits under it change, and a protected path
reached under another name. Claude Code's per-argument rules answer a need of the same layer: allowing a tool for one
target and not for every target.

## What we do

- Propose to Testoor the two planted cases above.
- Propose to the agent layer per-argument permission rules, to be weighed.
- Look again by 2027-03-20.

## Sources

- OpenAI, [Codex rust-v0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0), 2026-12-17, read 2026-12-20.
- OpenAI, [Codex rust-v0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0), 2026-12-15, read 2026-12-20
  (its later part through a summary).
- OpenAI, [pull request 67933](https://github.com/openai/codex/pull/67933) and
  [pull request 68036](https://github.com/openai/codex/pull/68036), read 2026-12-20.
- Anthropic, [Claude Code changelog](https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md),
  versions 2.1.352 and 2.1.353, read 2026-12-20.
