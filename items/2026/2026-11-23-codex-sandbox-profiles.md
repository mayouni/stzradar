# OpenAI describes how its coding agent is confined: rules applied by the operating system, a tool server outside those rules by default, and a list of forbidden files made once at start; Softanza checks its own rules at each access

```json
{
  "id": "2026-11-23-codex-sandbox-profiles",
  "date": "2026-11-23",
  "updated": "2026-11-30",
  "title": "OpenAI describes how its coding agent is confined: rules applied by the operating system, a tool server outside those rules by default, and a list of forbidden files made once at start; Softanza checks its own rules at each access",
  "kind": "practice",
  "summary": "On November 18, 2026 OpenAI published an engineering account of the sandbox in Codex, its coding agent. A sandbox is a closed space where a program can reach only what it was given. Codex runs shell commands under each operating system's own mechanism: Seatbelt on macOS, bubblewrap with a seccomp-bpf filter on Linux, and a Microsoft sandbox on Windows. The built-in workspace profile lets a command write inside the project's folder, keeps the .git and .codex folders read-only, and closes the network; an optional proxy, a program that passes network requests on, allows or refuses them by site name. The article names three limits in its own words: a tool server started over standard input and output runs outside the sandbox by default; patterns of forbidden file names are turned into a list when the sandbox starts, so a file created later is outside them; and looking up a site's address can carry data out.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A rule turned into a list once protects only the files that existed at that moment. A file created afterwards has a new name, so a rule that must always hold is checked each time a file is opened.",
    "maintainer": "Softanza decides on a path or a command at the moment an agent asks for it. OpenAI's account names two cases that deserve a check of their own: a forbidden file created after the rules are loaded, and a tool server started for an agent, which should run inside the agent's limits."
  },
  "areas": ["security", "agents"],
  "domains": ["agents", "security", "code"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "add a test that creates a forbidden file after the rules are loaded and shows the agent is refused it, and run a tool server started for an agent under the same file and network limits as the agent, with one measured call", "state": "routed", "dates": {"proposed": "2026-11-23", "routed": "2026-11-23"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Inside the Codex sandbox", "url": "https://openai.com/index/inside-the-codex-sandbox/", "by": "Michael Bolin (OpenAI)", "read": "2026-11-23"}
  ],
  "review_by": "2027-02-23",
  "tags": ["openai", "codex", "sandbox", "coding-agents", "mcp", "permissions"]
}
```

## What happened

Codex is OpenAI's coding agent: a program that uses a language model to write code and to run commands on the
programmer's computer. On November 18, 2026 OpenAI's Michael Bolin described how Codex confines those commands in a
sandbox, a closed space where a command can reach only what it was given.

Codex uses what each operating system already provides, in place of containers (a heavier way of separating programs):

- on macOS, Seatbelt, the system's own sandbox;
- on Linux, bubblewrap, a tool that starts a program in a confined space, with a seccomp-bpf filter, a list of the
  requests to the operating system (system calls) that the program is allowed to make;
- on Windows, a sandbox from Microsoft.

A permission profile is a named set of what a command may do. The built-in workspace profile lets a command write
inside the project's folder, keeps the `.git` folder (the project's history) and the `.codex` folder (Codex's own
settings) read-only, and closes the network. A proxy, a program that passes network requests on, can open the network
for chosen site names.

The account names its own limits precisely:

- **A tool server runs outside the sandbox by default.** A tool server is a helper program that offers tools to the
  agent. One started over standard input and output, the plain text channels every program has, is an ordinary
  process. The article shows how to place one inside a profile with the network closed.
- **Patterns of forbidden files are read once.** A deny pattern names files a rule forbids, such as every file ending
  in `.env`. Codex turns each pattern into a list of files when the sandbox starts, so a file created later that
  matches the pattern is outside the rule.
- **Looking up an address can carry data out.** Before a program reaches a site, it asks the network for the address
  that belongs to the site's name. Even with the network passed through the proxy, that question can carry data.

The release of Codex in the same week, 0.171.0, blocks one more system call in its Linux network filter, and adds an
option that sends every connection through the proxy.

## Why it matters to Softanza

Softanza's governed agent asks before each act: a path, a command or a network call is decided when the agent asks for
it. A boundary outside the agent's process applies the same decisions through the operating system. OpenAI's account
gives two precise tests for any design of this kind. The first is about time: does a rule hold for a file that appears
after the rules were loaded? The second is about reach: does the rule cover the helper programs an agent starts, a tool
server among them? Each test is a few lines of code, and each turns a statement about the design into a measured fact.

## What we do

- Route to Softanza's security work a test for a forbidden file created after the rules load, and a tool server run
  inside the agent's own limits.
- Look again by 2027-02-23.

## Sources

- Michael Bolin, OpenAI, [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/),
  November 18, 2026, read 2026-11-23. The release notes of Codex 0.171.0 were read on its releases page.
