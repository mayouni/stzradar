# NVIDIA announces Nemotron 4 Super for early 2027, an 8-billion-parameter open decision model for mid-December, and a Model Risk Bench

```json
{
  "id": "2026-12-01-nvidia-open-models-gtc-dc",
  "date": "2026-12-01",
  "title": "NVIDIA announces Nemotron 4 Super for early 2027, an 8-billion-parameter open decision model for mid-December, and a Model Risk Bench",
  "kind": "release",
  "summary": "At GTC Washington, D.C. on December 1, 2026, NVIDIA announced open models for several industries. Nemotron 4 Super, the first of a new Nemotron 4 family built for long-running coding and knowledge-work agents, is expected in early 2027, with up to 5 times higher throughput by NVIDIA's account. Nemotron 3.5 Decision, a compact model of 8 billion parameters with open weights, is planned for mid-December: it chooses among a defined set of options (classify a ticket, pick a model or tool, check whether an action meets criteria) and decides when to escalate to a larger model or a person. NVIDIA also introduced a Model Risk Bench, built with Microsoft, Cisco, MITRE, Hugging Face, Scale AI and others, to evaluate model risks in cybersecurity, data protection, content, human-AI interaction and bias. Other releases cover biology (CodonFM 5B), tabular data (Kumo), robots (GR00T 2) and autonomous machines (Alpamayo 2 Edge).",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "Softanza's model court already chooses a router, the small model that decides which model or tool answers. Nemotron 3.5 Decision is built for exactly that choice, with open weights. When it is published, it goes to the court as a router candidate.",
    "developer": "A decision model answers a closed question with one of a fixed set of options, quickly and cheaply, and says when a larger model or a person should take over. It can be trained further on examples from your own workflow."
  },
  "areas": ["softanza"],
  "domains": ["models", "security"],
  "concerns": ["cost", "trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "when Nemotron 3.5 Decision is published with open weights in a format the engine loads (NVIDIA plans mid-December 2026), test it on the model court as a router candidate against the current router, on the court's own routing questions, with time per decision", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib.security", "do": "when the Model Risk Bench's categories are published, compare them with what Softanza's model admission and agent checks already record, and report Softanza's checks in those categories where they match", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "NVIDIA Open Models Advance Frontier for Enterprises and Industries", "url": "https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries", "by": "NVIDIA", "read": "2026-12-01"}
  ],
  "review_by": "2026-12-20",
  "tags": ["nemotron", "decision-model", "router", "model-risk", "open-models", "nvidia"]
}
```

## What happened

On December 1, 2026, at its GTC conference in Washington, D.C., NVIDIA announced a set of open models, which means
models whose weights (the numbers they have learned) anyone may download and run.

| model or tool | what it is | when |
|---|---|---|
| Nemotron 4 Super | the first of a new family of open models for agents that code and do knowledge work over long tasks; NVIDIA reports up to 5 times higher throughput | early 2027 |
| Nemotron 3.5 Decision | a compact model of 8 billion parameters that chooses among a defined set of options and decides when to escalate | mid-December 2026 |
| Model Risk Bench | a framework to evaluate model risks: cybersecurity, data protection, content, human-AI interaction, bias | announced |
| CodonFM 5B | a biology model that reads RNA, built with the Arc Institute | available |
| Kumo Transaction | a model for predictions from tables of business data, such as fraud | this week |
| GR00T 2 | a model that teaches robots tasks from human demonstrations | early access soon |
| Alpamayo 2 Edge | a 2-billion-parameter model for autonomous machines beyond cars | available |

**Nemotron 3.5 Decision** is the part closest to Softanza. NVIDIA describes it as a decision model: given a defined set
of options, it chooses one quickly, for example how to classify a document or ticket, which model or tool to select, or
whether a proposed action meets defined criteria. It also judges when a question should go to a larger model or to a
person. It has open weights, so it can run on an organisation's own servers, and it can be trained further on examples
from a team's own work.

**The Model Risk Bench** draws on contributions from Microsoft, Cisco, MITRE, Hugging Face, Scale AI, Gray Swan and
other members of the Open Secure AI Alliance. Artificial Analysis aligns its Safety Index to the same taxonomy of
enterprise model risk. The announcement names the areas covered; the tests themselves are to be published.

## Why it matters to Softanza

Softanza's model court, the bench that tests models side by side on the same questions, already chooses a router: the
small model that decides which model or tool answers each request, and when to call a larger one. Earlier entries
followed the same idea in Liquid AI's decision models and Rayline's router. Nemotron 3.5 Decision is an open model built
for that one job, and it is the kind of small model Softanza runs on the user's own machine.

The Model Risk Bench names categories that Softanza's security checks already touch: data protection, cybersecurity and
the way agents act. Reporting Softanza's checks in a shared vocabulary makes them easier for an organisation to compare.

## What we do

- When Nemotron 3.5 Decision is published in a format Softanza's engine loads, test it on the model court as a router
  candidate, against the current router, with the time each decision takes.
- When the Model Risk Bench's categories are published, report Softanza's model and agent checks in them where they
  match.
- Look again by 2026-12-20, after the planned release of the decision model.

## Sources

- NVIDIA, [NVIDIA Open Models Advance Frontier for Enterprises and
  Industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries),
  press release, December 1, 2026, read on 2026-12-01. Figures and dates are NVIDIA's own.
