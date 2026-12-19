# NeMo Switchyard and Nemotron 3.5 Decision: a capable model starts a coding task, and a small decision model chooses when a cheaper one takes over

```json
{
  "id": "2026-12-19-switchyard-model-handoff",
  "date": "2026-12-19",
  "title": "NeMo Switchyard and Nemotron 3.5 Decision: a capable model starts a coding task, and a small decision model chooses when a cheaper one takes over",
  "kind": "release",
  "summary": "NVIDIA's NeMo Switchyard (Apache 2.0, v0.5.0 on 2026-12-18) sits between an application and its model providers, keeps their OpenAI and Anthropic interfaces, and routes each call to a model by a policy. Its policies include Stage, which starts on one model and switches after a tool error or a context compaction, and Composite, which asks a decision model at the start of each session how to run it. Nemotron 3.5 Decision (8.49 billion parameters, OpenMDW 1.1) is that decision model: it reads the evidence and answers with choices, probabilities or scores, and can be fine-tuned on one's own labelled decisions. Switchyard's published DeepSWE results, three runs of 113 tasks: Composite solved 245 of 339 attempts like the strong model alone, at 28.7 per cent lower model cost; with open models, 252 of 339 at about 75 dollars a run against 259 at about 110. An NVIDIA post of 2026-12-18 reports a fine-tuned handoff policy cutting coding-model spend by 44.2 per cent on Terminal-Bench 2.1 at a similar solve rate, and by 39 per cent on DeepSWE 1.1 at 2.95 points lower.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza places each task on a model (model placement, MP4 and MP5 still open) and journals every model call. Switchyard measures the same choice made during a task: which model starts, which events move the work to another, and the cost counted with the decision calls and the cache lost by switching.",
    "developer": "Switching models mid-task breaks the reuse of the cached prefix; Switchyard's own notes say so and add cache-aware switching in 0.5.0. A cost figure for routing that omits the router's calls and the lost cache is too low."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "agents"
  ],
  "concerns": [
    "cost",
    "correctness"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "for model placement (MP4, MP5), measure a handoff policy on CODEBENCH: a capable model starts, a small local model takes over on a decision, with the switch events named (tool error, context compaction), three repeats per policy, and the cost counted with the decision calls and the prefix cache lost by each switch, from the model-call journal",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "NVIDIA-NeMo/Switchyard",
      "url": "https://github.com/NVIDIA-NeMo/Switchyard",
      "by": "NVIDIA",
      "read": "2026-12-19"
    },
    {
      "title": "Switchyard benchmarks",
      "url": "https://github.com/NVIDIA-NeMo/Switchyard/blob/main/docs/benchmarks.md",
      "by": "NVIDIA",
      "read": "2026-12-19"
    },
    {
      "title": "NVIDIA-Nemotron-3.5-Decision-8B-BF16 (model card)",
      "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16",
      "by": "NVIDIA",
      "read": "2026-12-19"
    },
    {
      "title": "Nemotron 3.5 Decision fine-tuning recipe",
      "url": "https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision",
      "by": "NVIDIA",
      "read": "2026-12-19"
    }
  ],
  "review_by": "2027-03-19",
  "tags": [
    "model-routing",
    "coding-agents",
    "cost",
    "nemotron",
    "handoff"
  ]
}
```

## What it is

**NeMo Switchyard** is a router for language-model calls, published by NVIDIA under Apache 2.0 (v0.5.0 on
2026-12-18). It sits between an application, such as a coding agent, and its model providers, keeps their OpenAI and
Anthropic interfaces unchanged, and sends each call to a model chosen by a **policy**. Two policies matter here:

| policy | what it does |
|---|---|
| Stage | starts on one model and switches to another on named events: a tool error, or the agent compacting its context |
| Composite | at the start of each session, asks a decision model how to run it: on the capable model first, or on the efficient one with Stage |

**Nemotron 3.5 Decision** is NVIDIA's decision model for such choices: 8.49 billion parameters, under the OpenMDW 1.1
licence, about 17 GB of weights in BF16. It reads the evidence it is given and answers with a choice, a yes-or-no
probability or a score, in one forward pass, and NVIDIA publishes a recipe to fine-tune it on one's own labelled
decisions.

## What it measures

Switchyard's own benchmark page reports DeepSWE v1.1, 113 coding tasks run three times each:

| strategy | solved | accuracy | model cost |
|---|---|---|---|
| strong model alone | 245 / 339 | 72.27% | reference |
| Composite | 245 / 339 | 72.27% | 28.7% lower |
| Stage | 247 / 339 | 72.86% | 22.6% lower |
| efficient model alone | 212 / 339 | 62.54% | 96.4% lower |

With open models through OpenRouter, Composite solved 252 of 339 at about 75 dollars a run, against 259 at about 110
for the stronger model alone. An NVIDIA post of 2026-12-18 adds a recipe in which a fine-tuned Decision model learns
when an efficient model can take over: 44.2 per cent less coding-model spend on Terminal-Bench 2.1 at a similar solve
rate, 39 per cent less on DeepSWE 1.1 at 2.95 points lower, and agreement with labelled decisions raised from 76 to 87
per cent by fine-tuning. Those three figures are the post's.

The project's notes are exact about cost: a switch of model breaks the reuse of the cached prefix, so v0.5.0 adds an
alpha of **cache-aware switching**, which estimates the next call's cost on both models before moving; and session
costs now include the decision calls themselves.

## Why it matters to Softanza

Softanza already places each task on a model (model placement, rungs MP4 and MP5 open), runs its own coding bench
(CODEBENCH) and journals every model call. Switchyard measures the same choice inside a task: which model starts,
which events move the work, and what each switch costs, decision calls and lost cache included. Its method of three
repeats with execution errors counted as failures is the one Softanza's benches use.

## What we do

- Send to the intelligence desk: measure a handoff policy on CODEBENCH, capable model first and a small local model
  after a decision, with named switch events, three repeats, and the full cost from the model-call journal.
- Look again by 2027-03-19.

## Sources

- NVIDIA, [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard), README, release notes of v0.5.0 and
  [benchmarks](https://github.com/NVIDIA-NeMo/Switchyard/blob/main/docs/benchmarks.md), read 2026-12-19.
- NVIDIA, [Nemotron 3.5 Decision model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) and
  [fine-tuning recipe](https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision).
- Ian Cairns (NVIDIA), LinkedIn post of 2026-12-18.
