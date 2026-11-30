# A system for running AI coding agents, rebuilt five times over six months of real work: a fixed program in place of an AI model to direct the work, each helper agent in its own short-lived container, and a model on the author's own machine that prepares a summary so the most capable models take fewer steps

```json
{
  "id": "2026-11-29-coding-agent-harness-five-rewrites",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "A system for running AI coding agents, rebuilt five times over six months of real work: a fixed program in place of an AI model to direct the work, each helper agent in its own short-lived container, and a model on the author's own machine that prepares a summary so the most capable models take fewer steps",
  "kind": "practice",
  "summary": "Sreeram P's account (Medium, part 1 of 7, 2026-11-28) of agentic-harness, a program run from the command line on the author's own computer since late May 2026. A harness is the program that runs AI coding agents: it hands them work, starts and stops them, and records what they do. A coding agent is an AI program that writes and runs code. The account is measured from the harness's own records over five projects: 1,483 commits (saved changes to code), 3,821 saved stages of work, 49 tasks given to several agents together (missions), 1,757 sessions of helper agents (sub-agents), 230,392 recorded events, and a Neo4j graph database of 20,508 entries. Each rewrite followed a failure that kept coming back. Iteration 1: a large language model (LLM) directed the work by typing into tmux panes, text windows on screen; 64% of its commands read the screen, and about 10% of its time went to building software. Iteration 2: each agent program was driven through its own interface, under an LLM supervisor that stayed running. One session filled 99.93% of a context window of 1 million tokens (the text a model can read at once) for 303 turns and cost $515 at API prices (the prices paid per use of a model); a supervisor read 74.18M tokens against 72.12M for its 67 sub-agents; 13 of 30 missions ended handed to the human. Iteration 3: a supervisor written in Python checks the work every few seconds with no model and no tokens, and asks short-lived models questions from a summary of 2.8 KB. With no model hiding failures, the real failures showed: only 16.5% of sub-agents started on the first attempt. Iteration 4: one container (an isolated, throwaway environment) per task, with limits on resources and regular checks that it is still alive. Failed starts fell from 2,994 to 12, starts on the first attempt rose to 91.7%, and recovery from failures from 13.5% to 94.4%. Iteration 5 adds a model running locally, Qwen3.8 Flash Next on an Nvidia DGX Spark desktop computer, which reads the material and prepares a summary (a context packet) and gives no verdicts. Its savings, 80% fewer review turns and 85 to 91% fewer input tokens, are projections from measured starting figures.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "If one of the most capable and most expensive AI models directs your agents, you pay its prices for scheduling, coordination and retries, and the work stops whenever the model stops answering. This author measured each step away from that: ordinary code directs the work, models answer narrow questions from a short summary, and each helper agent runs in its own container. The savings of the fifth version are projections from measured starting figures.",
    "maintainer": "Takamba, the harness that runs Softanza's working sessions, runs many sessions on one body of work through files, git (the version-control system) and written rules, each rule tied to the incident that taught it. This account is the same kind of record from another harness: each rewrite tied to the failure that forced it. Its main problem in the second version, a supervising model that stayed running, cost more than the agents it supervised and stayed idle between its turns, is one to measure in any harness where one session coordinates the others.",
    "learner": "Coding agents are AI programs that write software. This engineer found that the AI should not run the whole operation: ordinary code should manage the schedule and the retries, and the AI should be called only to judge, with a short, prepared summary in front of it."
  },
  "areas": ["takamba", "agents", "softanza"],
  "domains": ["agents", "models", "code"],
  "concerns": ["cost", "trust", "correctness"],
  "actions": [
    {"area": "takamba", "do": "compare the six lessons with Takamba's rules and name which rule already holds each one; measure, on the records of Softanza's own working sessions, the share of tokens used by the coordinating session against the sessions it coordinates, and the hours between its turns, the problem this harness met with a supervising model that stayed running; and measure, at the start of a session, the share of turns that only read, with and without a prepared summary of its next task, its messages and the recent conclusions of other sessions", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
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

Sreeram P published, on the blogging site Medium on November 28, 2026, the first of seven parts on agentic-harness.
A coding agent is an AI program that writes and runs code. A harness is the program that runs such agents: it hands
them work, starts and stops them, and records what they do. agentic-harness runs from the command line on the
author's own computer. It plans work across five code repositories, hands each stage to a coding helper agent (a
sub-agent), checks the result and records everything.

Every feature goes through the same stages: a written statement of what is needed, a design, the building, a review
by a model of another family, and a final judge that is not told which model wrote the work. The conditions for
accepting the work are fixed at the start, and a fingerprint of their text (a hash) shows they were not changed. The
figures come from the harness's own records over six months: 1,483 commits (saved changes to code), 3,821 saved
stages, 49 tasks given to several agents together (missions), 1,757 helper-agent sessions and 230,392 recorded
events. The author calls them observations from real work, not controlled experiments.

In the table, an LLM (large language model) is an AI model that writes text, such as the models behind chat
assistants. A token is a piece of a word, the unit in which models read text and are paid for. The context window is
the text a model can read at once, and a turn is one exchange with the model.

| iteration | what directed the work | what forced the next rewrite |
|---|---|---|
| 1, May to July | an LLM typing commands into tmux panes, text windows on the screen | 64% of its commands read the screen or sent keystrokes; about 10% of one run's time went to building software; 1,116 calls to the human for help |
| 2, July to September | each agent program driven through its own interface, under an LLM supervisor that stayed running | one session at 99.93% of a context window of 1 million tokens for 303 turns, $515 at the prices paid per use of the model; a supervisor read 74.18M tokens against 72.12M for its 67 helper agents; 29.6 hours idle between turns; 13 of 30 missions handed to the human |
| 3, September to October | a supervisor and plan of tasks written in Python, using 0 tokens each time it checks the work (every 10 seconds), asking a short-lived model questions from a 2.8 KB summary | with no model hiding failures, they showed: 16.5% of helper agents started on the first attempt, 13.5% recovered from failure, one crash of the supervisor's background program stopped a mission for 19 hours |
| 4, October to November | one throwaway container per task, an isolated environment with limits on resources and regular checks that it is still alive | failed starts from 2,994 to 12; first-attempt starts 91.7%; recovery 94.4%; every mission completed |
| 5, from late November | a local model, Qwen3.8 Flash Next (180 billion parameters, 6 billion used for each token), on an Nvidia DGX Spark desktop computer, prepares a summary for the most capable models | early: two test missions |

The fifth version rests on one measure: 80 to 89% of the turns of the most capable helper agents only read, and
reading was 75.1% of the text they took in. What such a model is paid for is about the text it reads times the number
of turns. So the local model does the reading once and hands over a summary, which the author calls a context packet.
It holds the exact list of changes (the diff), the conditions for accepting the work and the failing tests, all
gathered by ordinary code, with the local model's notes on how they connect placed below them. The local model gives
no verdict of pass or fail; 90.5% of its references to the code matched what git, the version-control system,
records. A review that takes about 53 turns over 55,000 tokens of context is projected to take about 7 turns over
35,000, with 60 to 65% of the saving from the code that gathers the material alone.

## Why it matters to Softanza

Takamba is the harness that runs Softanza's working sessions: many sessions on one body of work, coordinated through
files and git, under written rules each tied to the incident that taught it. This account is a second harness written
the same way, each rewrite tied to the failure that forced it. Several of its lessons are Takamba rules, reached
independently: the program and its records decide, and the model only proposes; a record written by the system
itself counts as evidence. Two of its measures apply to Takamba directly: what
a long-running coordinating session costs against the sessions it coordinates, and how many of a session's first
turns only read, which a prepared summary can reduce.

## What we do

- Send to Takamba: compare the six lessons with its rules, and measure on the records of Softanza's own sessions the
  coordinating session's share of tokens and its idle hours, and the share of a session's first turns that only read.
- Read the next parts of the series as they appear. Look again by 2027-02-28.

## Sources

- Sreeram P, [I Rebuilt My Coding-Agent Harness Five Times. Here's What Forced Each
  Rewrite.](https://medium.com/@psreeram/i-rebuilt-my-coding-agent-harness-five-times-heres-what-forced-each-rewrite-4cce3dcf505a),
  read in full on 2026-11-29. All figures are the author's own; those of the fifth version are projections.
