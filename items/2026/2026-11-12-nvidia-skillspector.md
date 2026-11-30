# NVIDIA SkillSpector checks a coding agent's skill for risks before it is installed; Softanza checks its own agent files the same way

```json
{
  "id": "2026-11-12-nvidia-skillspector",
  "date": "2026-11-12",
  "updated": "2026-11-30",
  "title": "NVIDIA SkillSpector checks a coding agent's skill for risks before it is installed; Softanza checks its own agent files the same way",
  "kind": "release",
  "summary": "NVIDIA SkillSpector is an open-source (Apache 2.0) scanner for skills: folders of instructions, often with scripts, that coding agents such as Claude Code, Codex CLI and Gemini CLI install and then follow. It is at v2.13.7 on November 24, 2026. It checks a skill from a directory, a file, a zip, a URL or a Git repository against 71 patterns in 17 categories, among them prompt injection (text that makes a model obey the writer instead of the user), data exfiltration (carrying data out), excessive agency, memory poisoning and MCP tool poisoning. It checks first by static analysis, reading the files without running them, and optionally by a language model. It reports a 0-100 risk score in terminal, JSON, Markdown or SARIF, a standard format for the findings of scanners. Its README cites a study of 31,132 marketplace skills in which 26.1% held at least one vulnerability and 5.2% showed likely malicious intent.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A skill your coding agent installs runs with the agent's trust, so it can do whatever the agent can do. Scan it first with SkillSpector's static mode, which needs no model and no key.",
    "maintainer": "A Softanza agent file, the text file that declares an agent, is data that may come from a colleague or a model. Softanza checks its text for the same risks SkillSpector names, and Radar shows the scan before any install it suggests."
  },
  "areas": ["softanza", "aicha", "radar"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "check a .pia agent file (the text file that declares a Softanza agent) when it is loaded, for the risks SkillSpector names that apply to it: instructions that override the agent's role, network addresses that could carry data out, tools beyond the declared task, and MCP servers (programs that offer tools to an agent over a standard protocol) with broader rights than needed; report the findings in the shared format of Softanza's checks, through stzRuleReport, beside the existing refusals of functions and postures (a posture is the set of rights code grants an agent)", "state": "done", "dates": {"proposed": "2026-11-12", "routed": "2026-11-12", "done": "2026-11-13"}},
    {"area": "stzlib.security", "do": "extend the agent-file check to the SkillSpector categories an agent file can still carry: instructions that remove the agent's refusals, seed facts (facts given to the agent at its start) that give orders instead of information, a sentence describing the agent's tasks so broadly that it claims every task, instructions in a language other than English, and a file changed after it was reviewed (a fingerprint of its content, its digest, recorded at review and compared at load)", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}},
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

NVIDIA publishes SkillSpector, an open-source scanner for agent skills, under the Apache 2.0 licence; its latest
release is v2.13.7, dated November 24, 2026. A coding agent is a program in which a language model writes and runs
code for its user. A skill is a folder of instructions, and often scripts, that such an agent installs and then follows
with the agent's own trust. SkillSpector answers one question before installation: is this skill safe to install?

It reads a skill from a local directory, a single `SKILL.md`, a zip, a URL or a Git repository, and checks it against
71 patterns in 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive
agency, output handling, system-prompt leakage, memory poisoning, tool misuse, rogue agents, anti-refusal, trigger
abuse, dangerous code found by syntax tree, taint tracking, YARA signatures, MCP least privilege and MCP tool
poisoning. Some of these names, in plain words:

- **Prompt injection**: text written so that the model obeys its writer instead of its user.
- **Data exfiltration**: carrying the user's data out to someone else.
- **Excessive agency**: an agent given more power to act than its task needs.
- **Memory poisoning**: false or harmful content placed in what an agent remembers between tasks.
- **Taint tracking**: following where untrusted input travels inside a program.
- **YARA signatures**: written descriptions of known harmful files, matched against the skill's files.
- **MCP** is a standard protocol through which a program, an MCP server, offers tools to an agent. **MCP least
  privilege** asks that such a server have only the rights its task needs; **MCP tool poisoning** is a tool whose
  description hides instructions for the model.

A fast static stage reads the files without running them, and runs alone with the `--no-llm` option. An optional
second stage asks a language model, hosted or local, to judge what the text means. SkillSpector limits the size of
downloads and archives, and refuses the skill when a limit is reached. It looks up known vulnerabilities in OSV.dev, a
public database of security flaws in open-source software. It writes a 0-100 risk score with its findings as terminal
text, JSON, Markdown or SARIF, a standard format for scanner findings that continuous-integration systems read (the
systems that build and test a project automatically after each change). NVIDIA uses it in its Verified Skills
pipeline, a series of automatic steps that scans, evaluates and signs skills before they enter NVIDIA's skills
catalog.

The README grounds the need in a study it cites, "Agent Skills in the Wild" (Liu et al., 2026): of 42,447 skills
collected from marketplaces, 31,132 were analysed, 26.1% held at least one vulnerability, 5.2% showed likely malicious
intent, and skills with executable scripts were 2.12 times more likely to be vulnerable. Those figures are the study's,
as the README reports them.

## Why it matters to Softanza

Softanza's declarative agents, agents described in a text file rather than written as code, have the same shape as a
skill. A `.pia` file is data, and it may come from a folder, a colleague or a language model composing agents.
Softanza already treats it that way where it matters most: code, not the file, decides which functions an agent may
call and under which posture, the set of rights code grants the agent, and a file asking for more is refused at load.
SkillSpector's categories show what else such a file can carry in its text, where a list of functions cannot see it:
instructions that try to override the agent's role, a network address that could carry data out, tools beyond the
task, an MCP server with broader rights than the task needs. Checking those at load completes the refusal Softanza
already has. The findings are reported in the same format as Softanza's other checks.

Radar applies the lesson to itself. The lesson Radar wrote the day before, on A2UI, suggested installing a skill in
one command; it now shows the scan first, and every lesson that suggests an install will.

## SkillSpector's categories compared with Softanza's agent-file check (read again 2026-11-29)

Softanza built the check this entry proposed on November 13, 2026: every value of an agent file is read at load, and
a finding refuses the file, reported in the format of Softanza's other checks. The table reads SkillSpector's 17
categories against it. In the table, "refused" means the check refuses the file; "held by code" means the program,
not the file, decides; "outside the format" means an agent file cannot hold that kind of content; "routed" means the
check is proposed to the security part of Softanza's library.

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

Some words in the table: chat-template markers are the special labels that tell a model where a message from the
system, the user or the model begins. A markdown image can send data out, because showing it makes the computer fetch
an address. Base64 is a way to write any data as ordinary letters and digits, so a long run of it can hide content.
Seed facts are the facts an agent is given at its start. A coverage sentence says which tasks an agent serves. A rug
pull is a skill that changes after it was trusted; a digest is a short fingerprint of a file's content, so a changed
file gives a different digest.

Both checks match phrases in English. Softanza's agents work in several languages, so a check of instructions written
in other languages is routed with the rest.

## What we do

- Built in the security part of stzlib, Softanza's library, on 2026-11-13: a check of the text of agent files at
  load, reported in the shared format of Softanza's checks. Its extension to the four categories routed above, and to
  a file changed after review, is routed.
- Show a SkillSpector static scan before every skill install a Radar lesson suggests: done with this entry.
- Look again by 2027-02-12.

## Sources

- NVIDIA, [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) and its
  [releases](https://github.com/NVIDIA/SkillSpector/releases), read 2026-11-12 and again 2026-11-29. The study figures are cited from the
  README.
