# HarnessMinusMinus: an agent harness that runs an action already decided without asking the model again

```json
{
  "id": "2026-12-15-harness-minus-minus",
  "date": "2026-12-15",
  "title": "HarnessMinusMinus: an agent harness that runs an action already decided without asking the model again",
  "kind": "paper",
  "summary": "Researchers of Tsinghua University and Microsoft Research Asia describe HarnessMinusMinus (arXiv 2610.32813, version 3 of 2026-11-28, code under Apache 2.0). A coding agent's harness normally calls the model again after every tool result, even when the next action is already decided. HarnessMinusMinus keeps each decided action with its literal arguments and the conditions under which it still holds, and runs it through the normal tool interface when those conditions are met, without a model call; any new decision goes back to the model. On HumanEval, DeepSeek Harness rose from 71.43% to 85.71% of tasks solved while its tokens per task fell from 96,280 to 11,620 (87.93% fewer); Codex kept 90.82% with 29.54% fewer tokens. The authors bound it: the rules are written per task, and preparing them can cost more than the calls they save.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "Softanza's agents follow a declared procedure and ask a model at each step. When the next action is already decided, it can run on its stated conditions with no model call, and it must still pass the same allowance check as any action, since a condition read from a tool's output can be written by an attacker."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "agents",
    "models"
  ],
  "concerns": [
    "cost",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "study, in the agent loop, an action decided once and run again on its stated conditions with no model call, as HarnessMinusMinus does: count the model calls and tokens saved on the agents' existing cases, and check that every such action still asks the allowance before it runs",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    },
    {
      "area": "stzlib.security",
      "do": "add to the agent tool layer's checks a case where a stored action fires on tool output an attacker wrote, and confirm that the allowance and the boundary refuse it as they refuse a model's call",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses",
      "url": "https://arxiv.org/abs/2610.32813",
      "by": "Jiang, Xu, Gao, Zhao",
      "read": "2026-12-15"
    },
    {
      "title": "HarnessMinusMinus (code)",
      "url": "https://github.com/microsoft/HarnessMinusMinus",
      "by": "Microsoft",
      "read": "2026-12-15"
    },
    {
      "title": "HarnessMinusMinus (post)",
      "url": "https://www.linkedin.com/posts/drockit_harnessminusminus-a-technical-report-on-activity-7536951250538422272-Qzft",
      "by": "Rokityanskiy",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "agent-harness",
    "token-cost",
    "coding-agents",
    "decision-reuse"
  ]
}
```

## What happened

Yuhua Jiang, Chang Xu, Feifei Gao and Li Zhao, of Tsinghua University and Microsoft Research Asia, published
**HarnessMinusMinus** on arXiv on 2026-10-23, in a third version on 2026-11-28, with its code under Apache 2.0. A post
of about 2026-12-11 brought it to wider notice.

A **harness** is the program around a model that turns it into an agent: it gives the model tools, runs the calls the
model asks for and returns their results. A usual harness asks the model again after every result, even when the next
action was already decided. HarnessMinusMinus keeps the tools, the prompts and the model unchanged, and adds:

- a **graph of decided actions**, each with its literal arguments, what it depends on, and the conditions under which
  it still holds;
- **reuse**: when those conditions are met, the action runs through the normal tool interface with no model call, and
  the calls skipped are recorded;
- any **new decision** goes back to the model.

| measured by the authors | baseline | HarnessMinusMinus |
|---|---|---|
| HumanEval, DeepSeek Harness | 71.43% solved, 96.28k tokens a task | 85.71%, 11.62k (87.93% fewer); 22 tasks better, 8 worse, p = 0.0161 |
| HumanEval, Codex | 90.82%, 66.72k | 90.82%, 47.02k (29.54% fewer) |
| MBPP, Codex | 91.83%, 129.55k | 90.66%, 49.22k |
| Terminal-Bench 2, part of it | 20.63%, 178.19k | 26.03%, 57.67k |

The authors bound their result: the rules are written per task, savings depend on how cached tokens are counted, and
preparing the rules can cost more than the calls they save. A reader of the post adds a risk the paper leaves aside:
an action that fires on a condition read from a tool's output can be set off by whoever wrote that output.

## Why it matters to Softanza

Softanza's agents follow a declared procedure, the subject Radar read on 2026-12-10 as procedure in code, and ask a
model at each step. Where the next step is already decided, running it on its stated conditions saves the model call.
Softanza's agent layer asks the allowance before every call of a tool since 2026-12-10; a reused action must go
through that same check, never around it.

## What we do

- Send to the intelligence part of Softanza's library: count the model calls and tokens a reused decided action saves
  on the agents' cases, each action still asking the allowance.
- Send to the security desk: a case where a stored action fires on output an attacker wrote.
- Look again by 2027-03-15.

## Sources

- Jiang, Xu, Gao, Zhao, [HarnessMinusMinus](https://arxiv.org/abs/2610.32813), 2026-10-23, version 3 2026-11-28, and
  [its code](https://github.com/microsoft/HarnessMinusMinus).
- Rokityanskiy, [post](https://www.linkedin.com/posts/drockit_harnessminusminus-a-technical-report-on-activity-7536951250538422272-Qzft), about 2026-12-11.
