# A list of 14 code repositories said to be SpaceXAI's overlooked Grok toolkit, checked on GitHub: all 14 exist, Grok Build's coding agent, written in Rust, has 27,910 stars, and the published Grok prompts were last changed in November 2025

```json
{
  "id": "2026-11-28-grok-toolkit-list-checked",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "A list of 14 code repositories said to be SpaceXAI's overlooked Grok toolkit, checked on GitHub: all 14 exist, Grok Build's coding agent, written in Rust, has 27,910 stars, and the published Grok prompts were last changed in November 2025",
  "kind": "practice",
  "summary": "A widely shared post lists 14 repositories on GitHub, the website where programmers publish code, as a free toolkit for Grok, the AI assistant made by the company SpaceXAI, that almost nobody opened. Checked on GitHub on 2026-11-28, all 14 exist. Seven belong to xai-org, SpaceXAI's account on GitHub. grok-build is the source code, in the Rust language, of its coding agent: a program in which an AI edits files and runs commands to complete a programming task, used from the terminal, the window where commands are typed (Apache 2.0 licence, opened 2026-07-14, 27,910 stars, the marks of interest GitHub users give). It is copied from the company's monorepo, the single repository that holds all its code, with a SOURCE_REV file naming the commit, the saved version, it comes from. grok-build-plugin-cc is an add-on for Claude Code, Anthropic's coding agent, that passes reviews and tasks to the grok command (Apache 2.0). The others are plugin-marketplace (no licence file), the libraries for calling Grok from Python and TypeScript (Apache 2.0), xai-cookbook, and grok-prompts (AGPL 3.0, 4,686 stars), whose system prompts, the hidden instructions Grok receives before a user's message, were last changed on 2025-11-17. The other seven are projects of other people, among them orca (MIT, 143,324 stars), OpenHands (MIT, 94,494), litellm and MetaGPT. Grok Build installs by downloading a script from x.ai and running it at once, or by building it from its source code.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "learner"],
  "notice": {
    "developer": "Grok Build is a company's coding agent with its Rust source code published, and the commit of the company's monorepo recorded beside it. Read it as an example of the program that runs an AI agent and gives it its tools. Check a list before acting on it: the published Grok prompts are a year old, and one repository in the list carries no licence file.",
    "learner": "Posts that list many tools often add claims that were never checked. Here every link was real, but the tools were already well known, and the prompts called 'the real ones' had not changed for a year."
  },
  "areas": ["agents", "radar"],
  "domains": ["agents", "code"],
  "concerns": ["trust", "correctness"],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "xai-org on GitHub", "url": "https://github.com/xai-org", "by": "SpaceXAI", "read": "2026-11-28"},
    {"title": "grok-build", "url": "https://github.com/xai-org/grok-build", "by": "SpaceXAI", "read": "2026-11-28"},
    {"title": "grok-build-plugin-cc", "url": "https://github.com/xai-org/grok-build-plugin-cc", "by": "SpaceXAI", "read": "2026-11-28"},
    {"title": "grok-prompts", "url": "https://github.com/xai-org/grok-prompts", "by": "SpaceXAI", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["coding-agents", "grok", "open-source", "prompts", "verification", "licensing"]
}
```

## What happened

A post shared on LinkedIn on November 28, 2026 presents 14 GitHub repositories as SpaceXAI's free Grok toolkit,
"almost nobody opened", that turn a chat bot into a software company. GitHub is the website where programmers publish
code; a repository is one project's code and its history there; and stars are the marks of interest its users give.
Grok is the AI assistant made by the company SpaceXAI. Radar, Softanza's reading of outside news, checked each
repository on GitHub the same day. The licence column names the terms under which anyone may use the code.

| repository | owner | licence | opened | stars |
|---|---|---|---|---|
| grok-build | xai-org | Apache 2.0 | 2026-07-14 | 27,910 |
| grok-prompts | xai-org | AGPL 3.0 | 2025-05-15 | 4,686 |
| xai-cookbook | xai-org | not stated by GitHub | 2025-02-23 | 677 |
| xai-sdk-python | xai-org | Apache 2.0 | 2025-06-09 | 634 |
| plugin-marketplace | xai-org | no licence file | 2026-05-15 | 374 |
| grok-build-plugin-cc | xai-org | Apache 2.0 | 2026-07-10 | 291 |
| xai-sdk-ts | xai-org | Apache 2.0 | 2026-08-26 | 78 |
| orca | stablyai | MIT | 2026-03-17 | 143,324 |
| OpenHands | OpenHands | MIT | 2024-03-13 | 94,494 |
| MetaGPT | FoundationAgents | MIT | 2023-06-30 | 71,508 |
| litellm | BerriAI | not stated by GitHub | 2023-07-27 | 64,067 |
| OpenMausBot | milind-soni | Apache 2.0 | | 28,704 |
| happy | slopus | MIT | 2025-07-18 | 24,880 |
| suparagent | Anil-matcha | Apache 2.0 | | 7,199 |

- **Grok Build** is SpaceXAI's coding agent: a program in which an AI edits files, runs commands and searches the web
  to complete a programming task. It is used from the terminal, the window where commands are typed. It can also run
  without a screen, inside scripts, or inside code editors through the Agent Client Protocol, a common way for editors
  to talk to such agents. The repository holds its source code in the Rust language, copied from the company's
  monorepo, the single repository that holds all its code. A SOURCE_REV file names the commit, the saved version of
  the monorepo, it was copied from. Ready-made programs install by downloading a script from x.ai and running it at
  once in the terminal.
- **grok-build-plugin-cc** is an add-on for Claude Code, Anthropic's coding agent. It calls the grok command to review
  or criticise work, or to take over a task.
- **grok-prompts** holds the system prompts, the hidden instructions a chat assistant receives before the user's
  message, of Grok 3, Grok 4 and Grok 4.1 and of the @grok account on X, with the prompts about safety. Its last change
  is dated 2025-11-17.

## Why it matters to Softanza

Softanza's agents work under rules that are written down, and Radar reads every claim before it reaches a team of
Softanza. The list's links are real, and its description is false: the tools are among the most starred agent
projects, and the prompts it calls the real ones are a year old. Two things in it are useful. One is a company's
coding agent published as source code, with the commit of its monorepo recorded. The other is an add-on that lets one
company's agent pass review work to another company's agent.

## What we do

- No action. Look again by 2027-02-28.

## Sources

- The repositories above, read through GitHub's API, its interface for programs, on 2026-11-28: their records, the
  READMEs (front pages) of grok-build and grok-build-plugin-cc, and the file list and history of changes of
  grok-prompts.
