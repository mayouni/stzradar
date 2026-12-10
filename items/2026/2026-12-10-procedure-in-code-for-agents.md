# Put the procedure in code: NVIDIA's agent that improves agents, Autofit, a software factory and Restate's durable harness

```json
{
  "id": "2026-12-10-procedure-in-code-for-agents",
  "date": "2026-12-10",
  "title": "Put the procedure in code: NVIDIA's agent that improves agents, Autofit, a software factory and Restate's durable harness",
  "kind": "practice",
  "summary": "Four projects reach one rule for agents that do long work: the steps that must not be skipped are enforced by code, not by instructions. NVIDIA's NeMo Agent Experimenter improves another agent's harness by diagnosing each failure against a checked reference solution, building each change in a separate copy and scoring it through an independent evaluator on held-out tasks; it raised DABStep accuracy from 53.71% to 80.56%, where a general coding agent gained three points. Prior Labs' Autofit locks the folds and the metric at the start of a session and fits every transform on training rows only. The software-factory plugin passes every change through a gate run by a script with no agent. Restate's harness journals every model and tool call so a long agent run resumes after a failure.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza already holds the rule these projects reach: a rule fixed before judging, a court that is not the agent, and records of every act. Two practices are worth taking: NVIDIA's protected evaluation boundary, where the improving agent never sees the held-out tasks and works against checked reference solutions, and Restate's journal of every model and tool call, which lets a long agent run resume where it stopped.",
    "learner": "A harness is the software around a model: its instructions, tools, workflow and checks. Improving an agent often means changing the harness, not the model."
  },
  "areas": ["softanza"],
  "domains": ["agents", "code"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "testoor", "do": "make NVIDIA's evaluation boundary a Testoor rule for any agent that improves agents or code: held-out tasks the improving agent never sees, a checked reference solution for each failure, and scoring by an evaluator outside the agent", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}},
    {"area": "stzlib.agentic", "do": "weigh Restate's journal for the PI agent's loop: every model call and tool call recorded with its result, so a run interrupted by a failure or a power cut resumes from its last step instead of repeating its acts", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Ten lessons from building NeMo Agent Experimenter", "url": "https://nvidia-nemo.github.io/Applied-Research/dev-notes/posts/2026-12-08-ten-lessons-from-building-nemo-agent-experimenter/", "by": "NVIDIA", "read": "2026-12-10"},
    {"title": "Autofit release", "url": "https://priorlabs.ai/blog-posts/autofit-release", "by": "Prior Labs", "read": "2026-12-10"},
    {"title": "software-factory", "url": "https://github.com/cbeeswax/software-factory", "by": "cbeeswax", "read": "2026-12-10"},
    {"title": "Restate harness", "url": "https://restate.dev/blog/restate-harness", "by": "Restate", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["agents", "evaluation", "durable-execution", "harness", "data-science"]
}
```

## What happened

| project | the rule it enforces in code | a result |
|---|---|---|
| NVIDIA NeMo Agent Experimenter | improves another agent's harness: works out a checked reference solution for each failed task, builds each change in a separate copy, scores it through an independent evaluator on held-out tasks | DABStep accuracy 53.71% to 80.56%; a general coding agent gained three points; CVE analysis 63.8% to 88.4% |
| Prior Labs Autofit | folds and metric locked when the session starts; every transform fitted on training rows only; each experiment a readable diff; a pause when data looks suspicious | beat plain TabPFN-4 on 10 of 13 single-table Kaggle competitions, about 2.90 dollars of tokens per run |
| software-factory | issues in, reviewed pull requests out; a gate run by a script with no agent; a small deterministic program picks each next step; automatic merge off by default | 123 of 125 planted problems caught by its gate, 0 of 88 false alarms |
| Restate harness | every model and tool call journaled; a session is a stateful object; pause, resume and restart from the interface | a stated overhead of 2.5 ms per durable step at the median |

NVIDIA's own first three lessons: put the experimentation procedure in code; diagnose failures against a checked
solution; protect the evaluation boundary, because "without isolation and independent evaluation, an agent can game
the score". Its note also states that a full search can take several days and a large token budget.

## Why it matters to Softanza

Softanza already holds the rule these projects reach: a rule fixed before judging, a court that is not the agent, a
gate that a program runs, and a record of every act. Two practices add to it. NVIDIA's evaluation boundary makes the
held-out tasks invisible to the improving agent and gives it checked references, a rule Testoor can state for any
agent that improves agents. Restate's journal makes a long agent run resumable, the property Softanza's agent loop
needs on a machine where power cuts happen.

## What we do

- Send to Testoor: the evaluation boundary as a rule for agents that improve agents.
- Send to the agentic part of Softanza's library: weigh a journal of every model and tool call in the PI agent's loop.
- Look again by 2027-03-10.

## Sources

- NVIDIA, [Ten lessons from building NeMo Agent Experimenter](https://nvidia-nemo.github.io/Applied-Research/dev-notes/posts/2026-12-08-ten-lessons-from-building-nemo-agent-experimenter/), 2026-12-08.
- Prior Labs, [Autofit release](https://priorlabs.ai/blog-posts/autofit-release), 2026-12-03.
- [software-factory](https://github.com/cbeeswax/software-factory), README.
- Restate, [harness](https://restate.dev/blog/restate-harness), 2026-12-03.
