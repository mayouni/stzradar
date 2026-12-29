# Five security checks read a request in one form, and the program acted on another

```json
{
  "id": "2026-12-27-checks-that-read-one-form",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "Five security checks read a request in one form, and the program acted on another",
  "kind": "security",
  "summary": "On 2026-12-22 GitHub's reviewed database added advisories for three tools used with AI agents or by developers. mcp-shell-server let an agent run git and refused three dangerous git settings, while git has many others that start a program: two of them ran any command. OpenClaw compared a command's kind in exact case, then lowered the case and ran it; it also checked a path that could change before the action, and believed a sender's name supplied by the caller. pnpm 12 checked that a package stays inside its store on one install route and left the other route unchecked. All five are fixed.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Check the exact value the program will act on, after every conversion, and on every route that reaches the action.",
    "developer": "Update mcp-shell-server to 1.1.2, OpenClaw to 2026.7.1 and pnpm to 12.10.0 if you use them. When a tool may run git, list the arguments you accept and refuse the rest."
  },
  "areas": [
    "stzlib.testoor",
    "stzlib.agentic",
    "stzlib.security"
  ],
  "domains": [
    "agents",
    "security"
  ],
  "concerns": [
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.testoor",
      "do": "add four planted cases to the tool layer's suite: an action name in mixed case, an allowed program given an argument that starts another program (git -c core.fsmonitor), a path changed between its check and its use, and a sender's name supplied by the caller",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    },
    {
      "area": "stzlib.agentic",
      "do": "when an agent's tool may start a program, declare the arguments it accepts and refuse every other one",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "GHSA-56qh-7rgp-wfgr: mcp-shell-server, allowed git runs any command",
      "url": "https://github.com/advisories/GHSA-56qh-7rgp-wfgr",
      "by": "GitHub Advisory Database",
      "read": "2026-12-27"
    },
    {
      "title": "GHSA-8xxh-v4vc-qvm4: OpenClaw, mixed-case command payloads",
      "url": "https://github.com/advisories/GHSA-8xxh-v4vc-qvm4",
      "by": "GitHub Advisory Database",
      "read": "2026-12-27"
    },
    {
      "title": "GHSA-crg9-c62w-j2p5: OpenClaw, path validation race",
      "url": "https://github.com/advisories/GHSA-crg9-c62w-j2p5",
      "by": "GitHub Advisory Database",
      "read": "2026-12-27"
    },
    {
      "title": "GHSA-4wvr-f35r-f8w4: OpenClaw, spoofed requester",
      "url": "https://github.com/advisories/GHSA-4wvr-f35r-f8w4",
      "by": "GitHub Advisory Database",
      "read": "2026-12-27"
    },
    {
      "title": "GHSA-jg5c-8mvg-5wph: pnpm 12, writes outside the store",
      "url": "https://github.com/advisories/GHSA-jg5c-8mvg-5wph",
      "by": "GitHub Advisory Database",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-03-27",
  "tags": [
    "mcp",
    "openclaw",
    "pnpm",
    "git",
    "allowlist",
    "path-traversal"
  ]
}
```

## What happened

Five advisories reached GitHub's reviewed database on December 22, 2026. In each, a check exists and does its work. The
program then acts on something slightly different from what was checked.

| the tool | what was checked | what the program used | fixed in |
|---|---|---|---|
| mcp-shell-server | three git settings that start a program | any git setting, such as `core.fsmonitor` or `diff.external` | 1.1.2 |
| OpenClaw, scheduled jobs | the kind of job, in exact case | the same word after its case was lowered | 2026.7.1 |
| OpenClaw, files | the path, at the time of the check | the path at the time of the action | 2026.7.1 |
| OpenClaw, messages | the sender's name, as the caller gave it | the rights of that sender | 2026.7.1 |
| pnpm 12 | that a package stays in the store, on installs from a frozen lock file | the version text of a package, on a fresh install | 12.10.0 |

The git case teaches the most. An agent was allowed to run git and nothing else. The tool refused the settings its authors
knew to be dangerous. Git keeps adding settings whose value is a program to run, so a list of refused settings is always
behind. A plain `git status` was enough to run any command.

The pnpm flaw needs an option, `enable-global-virtual-store`, that is off by default. The advisory says pnpm turns it on
itself for some of its own installs. It is rated 10 out of 10.

## Why it matters to Softanza

Softanza's agents act through a checked layer, and Testoor tests that layer by planting escapes. These five are new escapes
to plant. The desk looked on Softanza's main branch on the day of writing:

- in the agent and security folders, its search for a list of allowed programs, or a git command built for an agent, found
  none;
- the guard of an agent's acts lowers the case of an action before it compares it, which is the right order;
- none of the three tools was found on the development machine's command path.

## What we do

- Propose to Testoor the four planted cases.
- Propose to the agent layer that a tool which may start a program names the arguments it accepts.
- Look again by 2027-03-27.

## Sources

- GitHub Advisory Database, [GHSA-56qh-7rgp-wfgr: mcp-shell-server, allowed git runs any command](https://github.com/advisories/GHSA-56qh-7rgp-wfgr), read 2026-12-27.
- GitHub Advisory Database, [GHSA-8xxh-v4vc-qvm4: OpenClaw, mixed-case command payloads](https://github.com/advisories/GHSA-8xxh-v4vc-qvm4), read 2026-12-27.
- GitHub Advisory Database, [GHSA-crg9-c62w-j2p5: OpenClaw, path validation race](https://github.com/advisories/GHSA-crg9-c62w-j2p5), read 2026-12-27.
- GitHub Advisory Database, [GHSA-4wvr-f35r-f8w4: OpenClaw, spoofed requester](https://github.com/advisories/GHSA-4wvr-f35r-f8w4), read 2026-12-27.
- GitHub Advisory Database, [GHSA-jg5c-8mvg-5wph: pnpm 12, writes outside the store](https://github.com/advisories/GHSA-jg5c-8mvg-5wph), read 2026-12-27.
