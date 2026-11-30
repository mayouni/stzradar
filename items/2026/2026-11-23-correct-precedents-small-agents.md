# A small AI agent running on a person's device, after deciding correctly several times, becomes more likely to allow what its rules forbid; in Softanza, code that sees one act at a time decides, apart from the model

```json
{
  "id": "2026-11-23-correct-precedents-small-agents",
  "date": "2026-11-23",
  "updated": "2026-11-30",
  "title": "A small AI agent running on a person's device, after deciding correctly several times, becomes more likely to allow what its rules forbid; in Softanza, code that sees one act at a time decides, apart from the model",
  "kind": "paper",
  "summary": "In 'Correct Precedents Induce Policy Violations in On-Device LLM Agents' (arXiv 2611.27216, November 20, 2026) Chong Tian and co-authors study small AI agents that run on a person's own device and send part of their work to a larger model in the cloud, under rules on what may leave the device. They find that correct decisions earlier in a session make a later wrong decision more likely, an effect they name correct-precedent generalization. It appears in 13 open-weight models (models whose trained numbers are published) from nine developers, and a single correct earlier decision can roughly halve how often the most affected agent decides safely. Their remedy, Paired Decision Distillation, trains a small adapter, a set of added numbers on top of the model, on the decisions of a teacher model that the effect touches little. It brings the safe rate back to nearly 100% in every model trained this way, with no added instructions and no extra model call. The abstract was read; the figures are the authors'.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A small model's decision depends on what came earlier in the session: after a few allowed requests it tends to allow the next one too. A rule that must hold is checked by code that sees the one act alone, with no history.",
    "maintainer": "In Softanza a small model proposes an act and a governed actor, code that applies the rules, decides it, so a forbidden act is refused whatever came before in the session. The paper gives a precise test for the models in Softanza's model court, its bench that tests models side by side on the same questions: how often each refuses after one, three and five correct allowed decisions."
  },
  "areas": ["aicha", "agents", "security"],
  "domains": ["models", "agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "measure on the small models of the model court how often a forbidden act is refused after zero, one, three and five correct allowed decisions in the same session, and show with a test that the governed actor refuses the act in every case", "state": "routed", "dates": {"proposed": "2026-11-23", "routed": "2026-11-23"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Correct Precedents Induce Policy Violations in On-Device LLM Agents", "url": "https://arxiv.org/abs/2611.27216", "by": "Chong Tian and co-authors", "read": "2026-11-23"}
  ],
  "review_by": "2027-02-23",
  "tags": ["small-models", "on-device", "agents", "policy", "distillation", "safety"]
}
```

## What happened

Chong Tian and co-authors published a study on November 20, 2026. It is about small AI agents: programs that use a
language model to decide and act, here running on a person's own phone or computer. Such an agent passes part of its
work to a larger model in the cloud, on a company's computers, and its policy, its written rules, says what may leave
the device.

The finding is about the session, the sequence of requests the agent handles one after another. The authors name it
correct-precedent generalization. A precedent is an earlier decision. When the agent has decided correctly earlier in
a session, for example by allowing requests that were allowed, it becomes more likely to decide wrongly later. It
treats the earlier permissions as a pattern to continue.

The authors' figures, from the abstract:

- The effect appears in 13 open-weight models, models whose trained numbers are published, from nine developers.
- A single correct earlier decision can roughly halve how often the most affected agent decides safely.
- Their remedy is called Paired Decision Distillation. Distillation trains one model on the answers of another. Here a
  small adapter, a set of added numbers trained on top of the model, learns from the decisions of a teacher model that
  the effect touches little. It brings the safe rate back to nearly 100% in every model trained this way, and it adds
  no instructions to the request and no extra call to a model.

## Why it matters to Softanza

Softanza builds systems from small models that run on the user's own device. Its rule for agents is that a model
proposes an act and a governed actor, code that applies the rules, carries it out or refuses it. The paper shows why
that separation is worth most with small models. A model's judgment of one act changes with the acts before it. Code
that decides each act on its own sees only that act.

The paper also gives Softanza's model court, its bench that tests models side by side on the same questions, a new
measure that takes a few minutes for each model: how often a forbidden act is refused after a series of allowed ones.
A model that keeps refusing is the better choice for a role that decides, and the governed actor refuses in every
case.

## What we do

- Route to Softanza's work on models: the refusal rate of the court's small models after a series of correct
  decisions, with a test on the governed actor.
- Look again by 2027-02-23.

## Sources

- Chong Tian and co-authors, [Correct Precedents Induce Policy Violations in On-Device LLM Agents](https://arxiv.org/abs/2611.27216),
  arXiv 2611.27216, November 20, 2026. The abstract was read on 2026-11-23; figures are the authors' own.
