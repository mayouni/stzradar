# A coding agent's "don't ask again" writes secrets into a file that gets published

```json
{
  "id": "2026-11-08-agent-approvals-leak-secrets",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "A coding agent's \"don't ask again\" writes secrets into a file that gets published",
  "kind": "security",
  "summary": "Apiiro, a security company, reports on Claude Code, a coding agent (an AI program that writes code and runs commands for a programmer). When a user approves a command with \"Yes, and don't ask again\", the exact command, including any password or key typed into it, is saved as a permission rule in .claude/settings.local.json inside the project. Git, the tool that records a project's history, is told to leave this file out only by an ignore list on the programmer's own machine, not by the .gitignore file that travels with the project. Apiiro counted 1,122 public copies on GitHub holding a real secret, out of 104,185.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Open .claude/settings.local.json in each project where you use a coding agent. Delete any rule that contains a password, key or token. If the file was ever committed (saved into the project's history), rotate the secret: replace it with a new one.",
    "maintainer": "Add .claude/settings.local.json to your repository's own .gitignore, the file that lists what git leaves out. Scan agent folders, session transcripts and memory files for passwords written inside commands."
  },
  "areas": ["softanza", "stzlib", "stzlib.security", "haro"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib", "do": "add .claude/settings.local.json to the repository's own .gitignore, so the protection goes with every copy of the repository and does not depend on one machine", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } },
    { "area": "haro", "do": "add .claude/settings.local.json to the repository's own .gitignore, for the same reason", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } },
    { "area": "stzlib.security", "do": "add a check that finds passwords written inside commands (PGPASSWORD=, sshpass -p, mysql -p, bearer headers) in agent settings, session transcripts, memory files and handoff notes", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } },
    { "area": "softanza", "do": "write Softanza's working rule: a command refers to a secret by the name of an environment variable, and never contains the secret itself", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Coding Agents Copy Your Secrets to a Hidden File. Thousands Are on GitHub", "url": "https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again", "by": "Apiiro", "read": "2026-11-08" }
  ],
  "review_by": "2027-02-08",
  "tags": ["coding-agents", "secrets", "permissions", "supply-chain"]
}
```

## What happened

On November 5, 2026, the security company Apiiro published a study of a file that Claude Code writes. Claude Code is
a coding agent: an AI program that reads a project, writes code and proposes shell commands (instructions typed to the
computer's command line), which the user approves before they run. When the user answers "Yes, and don't ask again",
Claude Code saves a permission rule so that it will not ask again, and the rule is the text of the command itself. If
the command carried a database password, a key for a cloud service or a token (a string that proves who you are to a
service), the secret is now in `.claude/settings.local.json`, in the project folder.

The file is meant to stay on the programmer's machine. Git is the tool that records a project's files and their
history; a project kept this way is a repository, and saving a change into it is a commit. Git skips the files named
in ignore lists. According to the study, Claude Code adds the file to the programmer's global ignore list, the one
that belongs to that machine, when it creates the file inside a repository. That does not protect a folder that
becomes a repository later, a copy of the repository on another machine, or a file already committed, because the
rule is never written into the repository's own `.gitignore`, the ignore list that travels with the repository.
Apiiro also traced commits that changed the file and that the agent itself had co-authored.

Apiiro's counts come from read-only searches on GitHub, from November 1 to 3, 2026; they are Apiiro's measurement,
not ours. There were 104,185 public copies of the file, and 1,122 of them held a real secret. Apiiro found 2,539
distinct secrets across 1,994 repositories when it also searched the earlier versions of files, the shared
`settings.json`, agent transcripts (the record of a working session), memory files (notes an agent keeps between
sessions) and handoff notes (notes one session leaves for the next). Secret scanners are programs that search files
for keys by their known shapes. Two common ones, used together, missed 215 of the 1,122 files, mostly passwords typed
inside commands. Apiiro reproduced the behaviour with current models and says it comes from how the tool works, not
from the model. It reports that Anthropic, the company that makes Claude Code, is looking into ways to prevent it, and
that secret scanning is among the approaches it plans to try.

## Why it matters to Softanza

Softanza is built every day with coding agents, across many repositories, several of them public. So this concerns
Softanza's own way of working first.

We checked six Softanza repositories on 2026-11-08. None of them tracks the file, and no local copy holds a line that
looks like a secret. Four of them, this one included, list their whole `.claude/` folder in their own `.gitignore`.
For stzlib, Softanza's library, and Haro, Softanza's programming language, the protection comes from the global
ignore list of the machine that works on them. One line in each repository's own `.gitignore` makes the protection go
with every copy, as the study recommends.

The second lesson is wider. Softanza keeps memory files, handoff notes and session transcripts on purpose, because
they are how its working sessions coordinate. The study found the same leak in all three kinds of file: a secret
typed into a command is recorded in every place where an agent records what it ran.

## What we do

- Propose to stzlib and Haro, through Central (the session that coordinates Softanza's work across its
  repositories), a `.gitignore` line for `.claude/settings.local.json`.
- Propose to the security part of stzlib a check for passwords inside commands in agent files: the case that
  scanners looking for the known shapes of keys miss.
- Propose a working rule for Softanza: a command refers to a secret as `$NAME`, the name of an environment variable
  (a named value kept by the shell, outside the project's files), and never contains the secret itself. An approved
  rule then records the name and not the value.

## Sources

- Apiiro, [Coding Agents Copy Your Secrets to a Hidden File. Thousands Are on GitHub](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again),
  November 5, 2026, read 2026-11-08. First seen as a link on Hacker News, a news discussion site; the entry is written
  from the post itself.

## Corrections

- 2026-11-09: the paragraph on Softanza now says what holds and what is proposed, in affirmative sentences; the facts are unchanged.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
