# NVIDIA SkillSpector scans an agent skill before it is installed; Softanza checks its agent files the same way

```json
{
  "id": "2026-11-12-nvidia-skillspector",
  "date": "2026-11-12",
  "updated": "2026-11-29",
  "title": "NVIDIA SkillSpector scans an agent skill before it is installed; Softanza checks its agent files the same way",
  "kind": "release",
  "summary": "NVIDIA SkillSpector is an open-source (Apache 2.0) scanner for the skills that coding agents such as Claude Code, Codex CLI and Gemini CLI install, at v2.13.7 on November 24, 2026. It checks a skill from a directory, a file, a zip, a URL or a Git repository against 71 patterns in 17 categories, among them prompt injection, data exfiltration, excessive agency, memory poisoning and MCP tool poisoning, first by static analysis and optionally by a language model, and reports a 0-100 risk score in terminal, JSON, Markdown or SARIF. Its README cites a study of 31,132 marketplace skills in which 26.1% held at least one vulnerability and 5.2% showed likely malicious intent.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A skill your coding agent installs runs with its trust; scan it first with SkillSpector's static mode, which needs no model and no key.",
    "maintainer": "A Softanza agent file is data that may come from a colleague or a model; Softanza checks its text for the same risks SkillSpector names, and Radar shows the scan before any install it suggests."
  },
  "areas": ["softanza", "aicha", "radar"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "check a .pia agent file at load for the risks SkillSpector names that apply to it (instructions that override the agent's role, endpoints that could carry data out, tools beyond the declared task, MCP servers with broader rights than needed), reported in the unified rule shape through stzRuleReport beside the existing function and posture refusals", "state": "done", "dates": {"proposed": "2026-11-12", "routed": "2026-11-12", "done": "2026-11-13"}},
    {"area": "stzlib.security", "do": "extend the agent-file check to the SkillSpector categories an agent file can still carry: refusal-removing instructions, seed facts that instruct rather than inform, a coverage sentence broad enough to claim every task, instructions in a language other than English, and a file changed after it was reviewed (its digest recorded at review and compared at load)", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}},
    { "area": "radar", "do": "show a SkillSpector static scan before every skill install a Radar lesson suggests", "state": "done", "dates": { "proposed": "2026-11-12", "done": "2026-11-12" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "NVIDIA/SkillSpector (README)", "url": "https://github.com/NVIDIA/SkillSpector", "by": "NVIDIA", "read": "2026-11-12" },
    { "title": "SkillSpector releases (v2.13.7)", "url": "https://github.com/NVIDIA/SkillSpector/releases", "by": "NVIDIA", "read": "2026-11-29" }
  ],
  "review_by": "2027-02-12",
  "tags": ["nvidia", "skillspector", "agent-skills", "supply-chain", "scanner"]
}
```

## What happened

NVIDIA publishes SkillSpector, an open-source scanner for agent skills, under Apache 2.0; its latest release is
v2.13.7, dated November 24, 2026. A skill is a folder of instructions, and often scripts, that a coding agent installs
and then follows with the agent's own trust. SkillSpector answers one question before installation: is this skill
safe to install?

It reads a skill from a local directory, a single `SKILL.md`, a zip, a URL or a Git repository, and checks it against
71 patterns in 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive
agency, output handling, system-prompt leakage, memory poisoning, tool misuse, rogue agents, anti-refusal, trigger
abuse, dangerous code found by syntax tree, taint tracking, YARA signatures, MCP least privilege and MCP tool
poisoning. A fast static stage runs alone with `--no-llm`; an optional second stage asks a language model, hosted or
local, to judge meaning. It caps downloads and archives and fails closed when a cap is reached, looks up known
vulnerabilities in OSV.dev, and writes a 0-100 risk score with findings as terminal text, JSON, Markdown or SARIF for
continuous integration. NVIDIA uses it in its Verified Skills pipeline, which scans, evaluates and signs skills
before they enter NVIDIA's skills catalog.

The README grounds the need in a study it cites, "Agent Skills in the Wild" (Liu et al., 2026): of 42,447 skills
collected from marketplaces, 31,132 were analysed, 26.1% held at least one vulnerability, 5.2% showed likely malicious
intent, and skills with executable scripts were 2.12 times more likely to be vulnerable. Those figures are the study's,
as the README reports them.

## Why it matters to Softanza

Softanza's declarative agents have the same shape as a skill: a `.pia` file is data, and it may come from a folder, a
colleague or a language model composing agents. Softanza already treats it that way where it matters most: code, not
the file, decides which functions an agent may call and under which posture, and a file asking for more is refused at
load. SkillSpector's categories show what else such a file can carry in its text, where a function list cannot see
it: instructions that try to override the agent's role, an endpoint that could carry data out, tools beyond the task,
an MCP server with broader rights than the task needs. Checking those at load, in the rule shape Softanza's other
checks already report in, completes the refusal it has.

Radar applies the lesson to itself today. The lesson written yesterday for A2UI suggested installing a skill in one
command; it now shows the scan first, and every lesson that suggests an install will.

## Its categories against Softanza's agent-file check (read again 2026-11-29)

Softanza built the check this entry proposed on November 13, 2026: every value of an agent file is read at load, and
a finding refuses the file in the rule shape Softanza's other checks report in. Read against SkillSpector's 17
categories:

| SkillSpector category | in a Softanza agent file |
|---|---|
| prompt injection, system-prompt leakage | refused: role-override phrases and chat-template markers, at word boundaries |
| data exfiltration, output handling | refused: a host code did not allow, a markdown image, a long base64 run, hidden characters |
| privilege escalation, excessive agency, tool misuse, MCP least privilege, MCP tool poisoning | held by code: the functions an agent may call and its posture are code's decision, a grant no skill uses is refused, and an MCP server block is refused as a key outside the format |
| supply chain, dangerous code, taint tracking, YARA signatures | outside the format: an agent file carries no code and no dependency |
| anti-refusal | routed: phrases that remove refusals join the check |
| memory poisoning | routed: seed facts that instruct rather than inform |
| trigger abuse | routed: a coverage sentence broad enough to claim every task |
| rogue agent, and rug pull (an extra pattern family) | routed: a file's digest recorded at review and compared at load |

Both checks match phrases in English. Softanza's agents work in several languages, so instructions in other languages
are routed with the rest.

## What we do

- Built in stzlib's security plane on 2026-11-13: a text-level check of agent files at load, in the unified rule
  shape. Its extension to the four categories routed above, and to a file changed after review, is routed.
- Show a SkillSpector static scan before every skill install a Radar lesson suggests: done with this entry.
- Look again by 2027-02-12.

## Sources

- NVIDIA, [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) and its
  [releases](https://github.com/NVIDIA/SkillSpector/releases), read 2026-11-12 and again 2026-11-29. The study figures are cited from the
  README.
