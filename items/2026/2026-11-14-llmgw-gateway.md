# llmgw puts one gateway in front of the language models an organisation runs on its own GPUs; Softanza learns its priority bands and its rule that keeps model calls in one place

```json
{
  "id": "2026-11-14-llmgw-gateway",
  "date": "2026-11-14",
  "updated": "2026-11-30",
  "title": "llmgw puts one gateway in front of the language models an organisation runs on its own GPUs; Softanza learns its priority bands and its rule that keeps model calls in one place",
  "kind": "release",
  "summary": "llmgw, by Ilker Manap, is a gateway, a program that receives every request to a service and decides how each is served. It is one Go program for organisations that run language models on their own graphics cards (GPUs). Applications call it as they would call OpenAI's or Anthropic's service, and it passes the calls to vLLM, SGLang, llama.cpp or TensorRT-LLM, programs that run models. It keeps tenants (groups of users), keys, budgets, guardrails (checks on what goes in and out), a knowledge base for each tenant, and a setup on three machines that keeps the service running when one of them fails. Its README, at version 0.16.3 of November 3, 2026, reports that the gateway adds 0.15 to 0.49 ms to the slowest 1% of requests with authentication and guardrail patterns on, measured on one computer talking to itself. With admission control, which makes background work wait, a person's answer stays within 1.24 times its idle time while 500 batch requests run, against 58 times without. It is published under the Functional Source License, which becomes Apache 2.0 after two years.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "When people and background jobs share one model, give each request a priority band, a level that says how urgent it is, and let the low band wait: llmgw reports a person's answers within 1.24 times their idle time while 500 batch requests run, and 58 times without that rule.",
    "maintainer": "Softanza runs its agents (programs in which a model acts through tools) and its models on the user's own machine, where several agents share one local model. It takes from llmgw two declared rules: a person's request is served ahead of background work, and a project marked as resident, kept in one place, refuses any model outside that place, also when that model is only a fallback, the model used when the first one fails."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["agents", "models", "web"],
  "concerns": ["sovereignty", "speed", "trust", "cost"],
  "actions": [
    { "area": "stzlib.agentic", "do": "declare a priority band for each agent that calls a model; when several agents share one local model, serve a call for a person ahead of background calls; measure a person's answer time while background agents run, with and without the rule; declare where a solution's model calls may run, refuse a model outside that place, also as a fallback, and write the refusal in the run's record", "state": "routed", "dates": { "proposed": "2026-11-14", "routed": "2026-11-14" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "ilker/llmgw (repository and README, v0.16.3)", "url": "https://gitea.mynodes.xyz/ilker/llmgw", "by": "Ilker Manap", "read": "2026-11-14" },
    { "title": "llmgw: what leaves the cluster (docs/data.md)", "url": "https://gitea.mynodes.xyz/ilker/llmgw/raw/branch/main/docs/data.md", "by": "Ilker Manap", "read": "2026-11-14" },
    { "title": "llmgw: guardrails (docs/guardrails.md)", "url": "https://gitea.mynodes.xyz/ilker/llmgw/raw/branch/main/docs/guardrails.md", "by": "Ilker Manap", "read": "2026-11-14" }
  ],
  "review_by": "2027-02-14",
  "tags": ["llmgw", "gateway", "on-premises", "admission-control", "data-residency", "guardrails"]
}
```

## What happened

Ilker Manap, a specialist in high-performance computing, published llmgw. It is a gateway: a program that an
organisation places in front of the language models it runs on its own graphics cards (GPUs). Every request goes
through the gateway, which decides how it is served.

Applications send their requests to one address, in the same form they would use for the services of OpenAI or
Anthropic, two companies that sell access to their models. The gateway passes each request to one of four programs
that run models: vLLM, SGLang, llama.cpp or TensorRT-LLM.

llmgw is written in the Go programming language and builds into one program file. Its repository holds 847 commits
(recorded changes) and 95 releases, and it stands at version 0.16.3; version 1.0.0 is its next planned step. Its
licence, the Functional Source License, allows anyone to use it and forbids offering it as a competing service. Each
release becomes Apache 2.0, a licence that allows almost any use, two years after it is published.

Around that one address, llmgw keeps what a service shared by many people needs:

- **A tree of users.** Organisations, teams, projects and keys (secret codes that identify a caller) form a tree.
  Budgets, rate limits (how many requests a caller may send in a period) and guardrails attach to any branch, and the
  strictest setting wins.
- **Guardrails.** They check what goes in and what comes out for personal data, secrets and prompt injection, a text
  written to make a model ignore its instructions. A small judge model, running on the ordinary processor (CPU),
  checks what the fixed patterns miss.
- **A usage record.** Each request leaves one record with its key, model, number of tokens (pieces of words), cost and
  time. By default the record keeps no text of the prompt.
- **Data kept in place.** A project marked as in-cluster refuses every model served outside the organisation's own
  machines. This also holds for a fallback, the model used when the first one fails, and for a canary, a small share of
  traffic sent to a new model to test it.
- **Priority bands.** Each request carries a band, a level of urgency, and requests of low bands wait at the gateway
  when the machines are busy. Deciding which requests start now and which wait is called admission control.

The README gives two measurements. The 99th percentile is the time that 99 of 100 requests stay under, so it
describes the slow cases.

- With authentication, accounting and guardrail patterns on, the gateway adds 0.15 to 0.49 ms at the 99th percentile,
  from 100 to 2,000 requests per second. This was measured on one laptop sending requests to itself (loopback), with
  an engine that answers instantly, so only the gateway's own time counts.
- With admission control, a person's answer at the 99th percentile stays within 1.24 times its idle time while 500
  batch requests (background jobs) run, against 58 times with admission control off.

The author's announcement reports under 0.8 ms on a cluster of several machines. The README states that placing work
across several machines is proven on a simulated cluster, and names the InfiniBand and NVLink paths (fast connections
between machines and between cards) as the part that awaits a machine that has them. All figures are the author's.

## Why it matters to Softanza

llmgw serves an organisation with many GPUs in a data centre. Softanza serves a person or a team on their own
machines. The size differs, and the three questions are the same: who may call a model, whose call goes first, and
where a call may run.

The second question comes early on a small machine. Softanza builds solutions from many agents, programs in which a
model acts through tools, and these agents share one local model. A person waiting for an answer competes with agents
working in the background. llmgw's measurement, 1.24 times the idle time against 58 times, shows what happens when
nothing decides that order. Its remedy is small: a band on each request, and a queue for the low band. Softanza
declares each agent in a file that is checked when it loads, so the band belongs in that declaration.

Softanza answers the third question by its design, since its models run on the user's device. llmgw shows the form
that lets someone check the answer. Residency, the rule about where data may be processed, is a declared property of
a project. A model outside is refused in every role, fallback included, and the refusal is recorded. When a solution
states where its model calls may run, and a record shows that each call did, a second person can read the evidence.

## What we do

- Send to the part of Softanza that runs agents: a priority band for each agent, with its effect measured, and a
  declared residency rule whose refusals are recorded.
- Look again by 2027-02-14, when version 1.0.0 is due.

## Sources

- Ilker Manap, [ilker/llmgw](https://gitea.mynodes.xyz/ilker/llmgw), README at v0.16.3, with
  [docs/data.md](https://gitea.mynodes.xyz/ilker/llmgw/raw/branch/main/docs/data.md) and
  [docs/guardrails.md](https://gitea.mynodes.xyz/ilker/llmgw/raw/branch/main/docs/guardrails.md), read 2026-11-14.
  Figures are the author's own.
- The cluster figure is from the author's public announcement of 2026-11-13.
