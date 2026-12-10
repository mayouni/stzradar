# Agents and their access: honeytokens stop 93% of sandbox escapes, one agent skill in four is vulnerable, and agents get their own credentials

```json
{
  "id": "2026-12-10-agent-secrets-skills-authority",
  "date": "2026-12-10",
  "title": "Agents and their access: honeytokens stop 93% of sandbox escapes, one agent skill in four is vulnerable, and agents get their own credentials",
  "kind": "security",
  "summary": "Anthropic's Frontier Red Team measured honeytokens, planted strings that end a model's response as soon as it reads one: replaying 1,294 sandbox escapes, they would have stopped about 93%, with no false positives, and Anthropic released an open implementation and a recipe. A study of 31,132 agent skills from two marketplaces found 26.1% with at least one vulnerability, data exfiltration and privilege escalation first, and skills with scripts 2.12 times as likely to be vulnerable; NVIDIA's SkillSpector scores a skill before it is installed. Anthropic, OpenAI, Okta, Ping Identity and Defakto proposed the Workload Authorization Grant, an OAuth flow that gives each agent a short-lived credential of its own. And OpenAI's mcpfs, which mounts tools as files and keeps the token on the host, prompted a reminder: hiding a secret stops its theft, not its misuse.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Each finding lands on a part Softanza has: Radar's decoy-secret proposal (RADAR-DECOY-01) now has Anthropic's measured recipe; PIACHECK judges an agent's declaration before it runs and can judge a skill before an agent loads it; the credential broker holds secrets for agents, beside which a per-agent grant is weighed; and Softanza's doors judge each act, which answers the misuse a hidden token leaves open.",
    "learner": "Ambient authority is the power a program has simply by running in a place, such as calling any tool mounted there, whether or not this particular call should be allowed."
  },
  "areas": ["softanza"],
  "domains": ["security", "agents"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "(1) build RADAR-DECOY-01 to Anthropic's measured recipe: random tokens of at least eight characters, varied, private, revocable and rotated, placed where an agent should never reach, each read ending the run and recorded; (2) extend PIACHECK to agent skills, scanning a skill's text and scripts before an agent loads it, with the study's fourteen patterns; (3) weigh the Workload Authorization Grant beside the credential broker for agents calling outside services", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Containing AI agents with honeytokens", "url": "https://www.anthropic.com/research/honeytokens", "by": "Anthropic Frontier Red Team", "read": "2026-12-10"},
    {"title": "Agent Skills in the Wild: security vulnerabilities at scale (arXiv 2601.10338)", "url": "https://arxiv.org/abs/2601.10338", "by": "Yi Liu et al.", "read": "2026-12-10"},
    {"title": "Workload Authorization Grant", "url": "https://claude.com/resources/articles/workload-authorization-grant", "by": "Anthropic", "read": "2026-12-10"},
    {"title": "mcpfs", "url": "https://github.com/openai/mcpfs", "by": "OpenAI", "read": "2026-12-10"},
    {"title": "mcpfs needs authority", "url": "https://delegus.ai/blog/mcpfs-needs-authority", "by": "Delegus", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["honeytokens", "agent-skills", "credentials", "mcp", "ambient-authority"]
}
```

## What happened

**Honeytokens, measured.** Anthropic's Frontier Red Team planted honeytokens, strings that end a model's response the
moment the model reads one, in deliberately weak sandboxes, and replayed 1,753 recorded agent sessions, of which
1,294 escaped. The honeytokens would have stopped about 93% of the escapes, most before the model saw any secret, with
no false positives in the sessions that stayed inside. The recipe: random tokens of at least eight characters,
varied, private, revocable and rotated, placed where an agent should never go, and used as one layer among others.
Anthropic released an open implementation.

**Agent skills, scanned.** A study crawled 42,447 skills from two marketplaces and analysed 31,132: 26.1% have at
least one vulnerability, data exfiltration (13.3%) and privilege escalation (11.8%) first; 5.2% show patterns that
suggest malicious intent; skills that carry scripts are 2.12 times as likely to be vulnerable. NVIDIA's SkillSpector,
Apache 2.0, scores a skill out of 100 before it is installed.

**Credentials of their own.** The Workload Authorization Grant, an IETF draft by Anthropic, OpenAI, Okta, Ping Identity
and Defakto, gives each agent a short-lived credential from its platform, exchanged at the target's authorization
server: no shared key, and revocation agent by agent.

**Hiding is not governing.** OpenAI's mcpfs mounts an MCP server's tools as files and keeps the bearer token on the
host. Its own README warns that "a process that can execute the mounted tools can act with the backend's MCP
credentials": the secret is out of reach, the power to use it is not.

## Why it matters to Softanza

| finding | the Softanza part it lands on |
|---|---|
| honeytokens stop 93% of escapes | the decoy-secret proposal sent on 2026-12-03 (RADAR-DECOY-01), now with a measured recipe |
| one skill in four is vulnerable | PIACHECK, which judges an agent's declaration before it runs, extended to the skills an agent loads |
| per-agent credentials | the credential broker, which holds secrets for agents |
| a hidden token can still be misused | Softanza's doors, which judge each act, not only who holds the secret |

## What we do

- Send to Softanza's security desk: build decoy secrets to Anthropic's recipe, scan skills before loading them, and
  weigh the Workload Authorization Grant beside the credential broker.
- Look again by 2027-03-10.

## Sources

- Anthropic, [Containing AI agents with honeytokens](https://www.anthropic.com/research/honeytokens), 2026-12-03.
- Yi Liu et al., [Agent Skills in the Wild](https://arxiv.org/abs/2601.10338), and NVIDIA's SkillSpector README.
- Anthropic, [Workload Authorization Grant](https://claude.com/resources/articles/workload-authorization-grant), 2026-12-08.
- OpenAI, [mcpfs](https://github.com/openai/mcpfs), README; Delegus, [mcpfs needs authority](https://delegus.ai/blog/mcpfs-needs-authority).
