# A coding-agent harness rebuilt five times over six months of real work: a deterministic supervisor in place of an LLM orchestrator, sub-agents in disposable containers, and a local model that prepares a context packet so frontier models take fewer turns

```json
{
  "id": "2026-11-29-coding-agent-harness-five-rewrites",
  "date": "2026-11-29",
  "title": "A coding-agent harness rebuilt five times over six months of real work: a deterministic supervisor in place of an LLM orchestrator, sub-agents in disposable containers, and a local model that prepares a context packet so frontier models take fewer turns",
  "kind": "practice",
  "summary": "Sreeram P's account (Medium, part 1 of 7, 2026-11-28) of agentic-harness, a local CLI harness run since late May 2026 on five projects, measured from its own records: 1,483 commits, 3,821 phase checkpoints, 49 multi-agent missions, 1,757 sub-agent sessions, 230,392 lifecycle events, a Neo4j graph of 20,508 nodes. Each rewrite followed a failure that repeated. Iteration 1, an LLM orchestrator typing into tmux panes: 64% of its shell calls scraped screens, about 10% of runtime was engineering. Iteration 2, native protocols per CLI under a long-lived LLM supervisor: one session sat at 99.93% of a 1M context for 303 turns and cost $515 API-equivalent; a supervisor read 74.18M tokens against 72.12M for its 67 sub-agents; 13 of 30 missions ended handed off. Iteration 3, a Python supervisor ticking at 0 tokens and consulting short-lived models from a 2.8 KB brief, exposed the real failures: a 16.5% first-claim launch rate. Iteration 4, one disposable container per task with limits and liveness probes: launch failures 2,994 to 12, first-claim launches 91.7%, recovery 13.5% to 94.4%. Iteration 5 adds a local Qwen3.8 Flash Next on a DGX Spark that reads and prepares a context packet, with no verdicts; its savings, 80% fewer review turns and 85 to 91% fewer input tokens, are projections from measured baselines.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "If a frontier model runs your agents' loop, it pays frontier prices for scheduling, locks and retries, and it stops when it stops talking. This author measured each step away from that: code owns the mission, models answer bounded questions from a small brief, and each sub-agent runs in its own box. Iteration 5's savings are projections from measured baselines.",
    "maintainer": "Takamba, Softanza's harness, runs many working sessions on one body of work through files, git and laws each cited to the incident that taught it. This account is the same kind of record from another harness: each rewrite cited to the failure that forced it. Its wall at iteration 2, a long-lived model supervisor that costs more than its workers and sleeps between turns, is one to measure in any harness with a coordinating session.",
    "learner": "Coding agents are AI programs that write software. This engineer found that the AI should not run the whole operation: ordinary code should manage the schedule and the retries, and the AI should be called only to judge, with a short, prepared summary in front of it."
  },
  "areas": ["takamba", "agents", "softanza"],
  "domains": ["agents", "models", "code"],
  "concerns": ["cost", "trust", "correctness"],
  "actions": [
    {"area": "takamba", "do": "read the six lessons against Takamba's laws and name which each law already holds; measure, on the estate's own records, the coordinating session's token share against the desks it coordinates and the hours between its turns, the wall this harness hit with a long-lived supervisor; and measure at a desk's start the share of turns that only read, with and without a prepared packet of its queue row, mailbox and recent conclusions", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "I Rebuilt My Coding-Agent Harness Five Times. Here's What Forced Each Rewrite.", "url": "https://medium.com/@psreeram/i-rebuilt-my-coding-agent-harness-five-times-heres-what-forced-each-rewrite-4cce3dcf505a", "by": "Sreeram P", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["coding-agents", "orchestration", "harness", "context-engineering", "local-models", "containers", "observability"]
}
```

## What happened

Sreeram P published, on Medium on November 28, 2026, the first of seven parts on agentic-harness: a local CLI
harness that plans work across five repositories, hands each phase to a coding sub-agent, verifies the result and
records everything. Every feature moves through prd, design, build, a review by another model family and a blind
judge, with acceptance criteria frozen by hash. The figures come from the harness's own records over six months: 1,483
commits, 3,821 phase checkpoints, 49 multi-agent missions, 1,757 sub-agent sessions, 230,392 lifecycle events. The
author calls them field observations, not controlled experiments.

| iteration | what ran the work | what forced the next |
|---|---|---|
| 1, May to July | an LLM orchestrator typing into tmux panes | 64% of its shell calls scraped screens or sent keys; about 10% of one run's time was engineering; 1,116 escalations to the human |
| 2, July to September | native protocols per CLI under a long-lived LLM supervisor | one session at 99.93% of a 1M context for 303 turns, $515 API-equivalent; a supervisor read 74.18M tokens against 72.12M for its 67 sub-agents; 29.6 hours idle between turns; 13 of 30 missions handed off |
| 3, September to October | a Python supervisor and task graph, 0 tokens per 10-second tick, consulting a short-lived model from a 2.8 KB brief | with no model absorbing failures, they showed: 16.5% first-claim launches, 13.5% recovery, one daemon crash stalled a mission 19 hours |
| 4, October to November | one disposable container per task, with limits and liveness probes | launch failures 2,994 to 12; first-claim launches 91.7%; recovery 94.4%; every mission completed |
| 5, from late November | a local Qwen3.8 Flash Next (180B, 6B active) on a DGX Spark prepares a context packet for frontier sub-agents | early: two validation missions |

Iteration 5 rests on one measure: 80 to 89% of frontier sub-agent turns only read, and reading was 75.1% of the text
put into context. A frontier model's input is about context times turns, so the local model does the reading once
and hands over a packet: verbatim diff, acceptance criteria and test failures gathered by code, with the model's
advisory mapping below them. It gives no pass or fail; 90.5% of its code citations checked against git. A review that
takes about 53 turns at 55K context is projected to take about 7 at 35K, with 60 to 65% of the saving from the
deterministic gathering alone.

## Why it matters to Softanza

Takamba is Softanza's harness: many working sessions on one body of work, coordinated through files and git, under
laws each cited to the incident that taught it. This account is a second harness written the same way, each rewrite
cited to the failure that forced it, and several of its lessons are Takamba laws reached from the other side: the
world governs and the model proposes; evidence the environment writes is a record. Two of its measures apply to
Takamba directly: what a long-lived coordinating session costs against the sessions it coordinates, and how many of a
session's first turns only read, which a prepared packet can shorten.

## What we do

- Route to Takamba: read the six lessons against its laws, and measure on the estate's own records the coordinating
  session's share and idle hours and the read-only share of a desk's first turns.
- Read the next parts of the series as they appear. Look again by 2027-02-28.

## Sources

- Sreeram P, [I Rebuilt My Coding-Agent Harness Five Times. Here's What Forced Each
  Rewrite.](https://medium.com/@psreeram/i-rebuilt-my-coding-agent-harness-five-times-heres-what-forced-each-rewrite-4cce3dcf505a),
  read in full on 2026-11-29. All figures are the author's own; those of Iteration 5 are projections.
