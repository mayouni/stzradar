# Microsoft's Agent Skills: documentation turned into skills that coding agents load when a task needs them

```json
{
  "id": "2026-12-03-microsoft-agent-skills",
  "date": "2026-12-03",
  "title": "Microsoft's Agent Skills: documentation turned into skills that coding agents load when a task needs them",
  "kind": "practice",
  "summary": "Microsoft publishes Agent-Skills, a curated set of skills for Azure development under CC BY 4.0, with code under MIT, following the open Agent Skills standard and usable from Claude Code, GitHub Copilot, Gemini CLI, Codex CLI, Cursor and others. Each skill is a folder of Markdown instructions, scripts and resources that an agent loads only when a task needs it. The skills are extracted from Microsoft Learn documentation: task-oriented capabilities, classified by purpose such as limits, troubleshooting, configuration and architecture, instead of letting an agent retrieve and summarise raw pages each time. It is the fourth project this week, after Laravel Rust, Declare and cuGeo, to give coding agents a skill for its own technology.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Softanza's documentation already holds what an agent needs to write Softanza code correctly: the library's forms, the engine helpers to prefer, the traps found the hard way. Microsoft's method turns such documentation into skills classified by purpose, loaded on demand, which agents of any vendor read through one open standard."
  },
  "areas": ["softanza"],
  "domains": ["agents", "code"],
  "concerns": ["correctness", "clarity"],
  "actions": [
    {"area": "stzlib", "do": "the documentation desk: weigh turning Softanza's reference documentation into agent skills in the open Agent Skills format, classified as Microsoft does (forms and patterns, limits, troubleshooting, security), so that an agent writing Haro with Softanza loads the right rules on demand", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "MicrosoftDocs/Agent-Skills", "url": "https://github.com/MicrosoftDocs/Agent-Skills", "by": "Microsoft", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["agent-skills", "documentation", "coding-agents", "microsoft"]
}
```

## What happened

Microsoft publishes **Agent-Skills**, a curated collection of skills for building on Azure, the text under CC BY 4.0
and the code under MIT. A skill is a folder of Markdown instructions, scripts and resources that a coding agent loads
only when a task needs it. The skills follow the open Agent Skills standard and work from Claude Code, GitHub Copilot,
Gemini CLI, Codex CLI, Cursor, OpenCode and others.

**How they are made.** Microsoft starts from its Learn documentation, which already holds decisions, procedures,
practices and constraints. Instead of letting an agent search the pages and summarise them on every task, it extracts
task-oriented capabilities and classifies them by purpose: limits, troubleshooting, configuration, architecture,
security and compliance.

This week, Laravel Rust, Declare and cuGeo each shipped a skill for their own technology; Microsoft does it at the
scale of a whole documentation set.

## Why it matters to Softanza

Softanza's documentation holds what an agent needs to write Softanza code correctly: the forms of each function, the
engine helpers to prefer, the rules for secrets and doors, and the traps found the hard way. Turned into skills in the
open format, classified by purpose and loaded on demand, it reaches every agent that writes Haro with Softanza, of any
vendor.

## What we do

- Send to Softanza's documentation desk: weigh turning the reference documentation into skills in the open Agent
  Skills format, classified by purpose.
- Look again by 2027-03-01.

## Sources

- Microsoft, [Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills), README read on 2026-12-03.
