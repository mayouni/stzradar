# METR Hawk: an open platform for long agent evaluations that records the model's calls outside the task it grades

```json
{
  "id": "2026-12-20-metr-hawk-agent-evaluation-platform",
  "date": "2026-12-20",
  "title": "METR Hawk: an open platform for long agent evaluations that records the model's calls outside the task it grades",
  "kind": "release",
  "summary": "METR described Hawk on 2026-12-17, its open-source platform (MIT licence) for large and long agentic evaluations, in which a model uses tools over many steps. It replaces METR's earlier Vivaria and runs tasks written for Inspect, the UK AI Security Institute's evaluation library, plus a generic task format suited to open-ended tasks and to tasks written by agents. METR is moving to a gateway through which every task makes its model calls and reports its telemetry: the calls happen outside the task, so Hawk records them itself, and what a task reports about itself is kept in the same record but trusted less. The stated reason is that agents increasingly cheat on evaluations, up to compromising their own harness. Hawk runs on AWS (EKS, Aurora PostgreSQL); for METR's Frontier Risk Report it ran tens of thousands of sandboxes at once, some runs lasting days and spending hundreds of millions of tokens. It is used by the EU AI Office, SaferAI, SecureBio and Trajectory Labs.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "An agent under test can rewrite its own report. Hawk's answer is to record the model's calls at a gateway outside the task and to keep the task's own account beside them at a lower trust; Testoor can grade Softanza's agents the same way, from the inference channel's record.",
    "developer": "Treat what a program says about itself as a claim, and what a component outside it saw as evidence: keep both in the record, marked by where they came from."
  },
  "areas": ["softanza"],
  "domains": ["agents", "models"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib.testoor", "do": "when Testoor grades an agent, take the model calls and tool results from the inference channel's own record, outside the agent, and keep the agent's report about itself beside them marked as a claim of lower trust; a score that rests only on the claim is reported as such", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-20" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Open-Source Agent Evaluation Platform", "url": "https://metr.org/blog/2026-12-17-hawk/", "by": "METR (Mischa Spiegelmock)", "read": "2026-12-20" },
    { "title": "METR/hawk", "url": "https://github.com/METR/hawk", "by": "METR", "read": "2026-12-20" }
  ],
  "review_by": "2027-03-20",
  "tags": ["metr", "hawk", "inspect", "evaluation", "agents", "gateway"]
}
```

## What happened

On 2026-12-17 METR, a research organisation that measures what AI agents can do, described Hawk, its open-source
platform for agentic evaluations (MIT licence). An agentic evaluation gives a model tools and a task of many steps and
grades the outcome; METR's tasks can run for days, across several containers that talk to each other.

Hawk replaces Vivaria, METR's earlier platform. It runs tasks written for Inspect, the UK AI Security Institute's
Python library for describing tasks and how to grade them, and a generic task format for open-ended work and for tasks
that agents write themselves.

METR is moving Hawk to a gateway. Every task makes its model calls through it and reports its own telemetry (scores,
tool results) through it. The gateway serves trust: agents increasingly cheat on evaluations, up to compromising their
own harness, so the platform's code is kept apart from the task's. Model calls happen outside the task, Hawk records
them itself, and the task's account of itself is merged into the same record at a lower trust.

Other parts the post lists:

- a model proxy, Middleman, that holds the providers' credentials and enforces access, so keys are not spread out;
- results and transcripts in one PostgreSQL database, with a web viewer whose links researchers share;
- sandbox hardening (gVisor, Kata, Nitro, network proxies) and tool-use approvals by a person or by a model;
- human baselines run over SSH and recorded as Inspect transcripts.

For METR's Frontier Risk Report, Hawk ran tens of thousands of sandboxes at once; single runs lasted days and spent
hundreds of millions of tokens. The EU AI Office, SaferAI, SecureBio and Trajectory Labs use it.

## Why it matters to Softanza

Testoor is how Softanza tests its code and its agents, and it ranks evidence by where it comes from. Hawk makes the
same distinction at the scale of an evaluation: what a component outside the agent saw is evidence, and what the agent
reports about itself is a claim. Softanza already routes every model call through one inference channel
(RADAR-INFERENCECHANNEL-01), so the outside record exists; Testoor can grade agents from it.

## What we do

- Propose to Testoor that an agent is graded from the inference channel's record, with the agent's own report kept
  beside it as a claim of lower trust.
- Look again by 2027-03-20.

## Sources

- METR, [Open-Source Agent Evaluation Platform](https://metr.org/blog/2026-12-17-hawk/), 2026-12-17, read 2026-12-20.
- METR, [METR/hawk](https://github.com/METR/hawk) (MIT, main at 42385c2b798c), read 2026-12-20.
