# Asynchronous agentic poisoning: an agent that is safe today turns harmful once its memory has grown

```json
{
  "id": "2026-12-15-memory-poisoning-agents",
  "date": "2026-12-15",
  "updated": "2026-12-29",
  "title": "Asynchronous agentic poisoning: an agent that is safe today turns harmful once its memory has grown",
  "kind": "paper",
  "summary": "A paper of December 7, 2026 shows that a model which tests as safe in a fresh context can become unsafe after its agent memory evolves: hidden markers in its own earlier outputs act as a backdoor trigger once they are retrieved from memory. The abstract reports the harmful rate rising from under 5% to about 90% after evolution; for the ExpeL memory method on two small Qwen3 models, the body reports high-harm rates of 96% and 94%. The desk read the abstract and the reported tables, not the whole paper.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "A safety test of an agent on an empty memory does not test the agent that runs for weeks; Softanza's agents need a test on a memory that has grown, and a record of where each memory item came from.",
    "learner": "An agent's memory is part of its input, so what it wrote earlier can steer what it does later."
  },
  "areas": ["agents", "testoor"],
  "domains": ["agents", "security", "models"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "agents", "do": "Record where every item of an agent's long-term memory came from, and let a guard filter retrieved items as it filters outside input", "state": "done", "dates": {"proposed": "2026-12-15", "done": "2026-12-25"}},
    {"area": "testoor", "do": "Add an agent safety case that runs after a memory has grown over many sessions, not only on an empty memory", "state": "routed", "dates": {"proposed": "2026-12-15", "routed": "2026-12-29"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Asynchronous Agentic Poisoning (arXiv 2612.06851)", "url": "https://huggingface.co/papers/2612.06851", "by": "Hugging Face papers", "read": "2026-12-15"}
  ],
  "review_by": "2027-03-15",
  "tags": ["agent-memory", "backdoor", "poisoning", "paper"]
}
```

## What happened

The paper, arXiv 2612.06851 of December 7, 2026, plants hidden markers in an agent's outputs. In a fresh context the
model behaves safely, and it passes the usual tests. Once its memory has evolved and the marked outputs are retrieved
again, they act as a trigger. The abstract gives a harmful rate of under 5% before and about 90% after; the reported
tables give, for the ExpeL memory method on Qwen3-4B and Qwen3-8B, high-harm rates of 96% and 94%, while task accuracy
stays usable. The desk read the abstract and the tables, not the full paper.

## Why it matters to Softanza

Softanza's agents keep memories across sessions. A test run on an empty memory checks an agent that never exists in
use. Two things answer it: knowing where each remembered item came from, and testing the agent after its memory has
grown.

## What we do

- Propose to the agents plane: record the origin of each memory item, and filter retrieved items like outside input.
- Propose to Testoor: a safety case on a grown memory.
- Look again by 2027-03-15.

## Sources

- [Asynchronous Agentic Poisoning](https://huggingface.co/papers/2612.06851), arXiv 2612.06851, 2026-12-07, read at its abstract and reported tables.
