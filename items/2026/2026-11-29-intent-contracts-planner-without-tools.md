# Intent contracts: the planning model holds no tools, and a small trusted model writes every call from a logged contract; the measured gain is partial execution, and the wrong target stays

```json
{
  "id": "2026-11-29-intent-contracts-planner-without-tools",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Intent contracts: the planning model holds no tools, and a small trusted model writes every call from a logged contract; the measured gain is partial execution, and the wrong target stays",
  "kind": "paper",
  "summary": "A paper of November 2026 (arXiv 2611.24025) studies an authorization interface in which the planning model holds no tools. For each step it submits a short logged contract: a goal, a verbatim quotation of the user, and scope fields. Code validates the contract and a small trusted model writes the tool call. With gpt-6.1-terra planning and GLM-5.3-Flash trusted, on three AmPermBench task families, contracts completed the user's task in 27 of 30 runs when the planner added work nobody asked for, against 16 of 30 for a reviewer that sees the intent, because a reviewer accepts or refuses a whole command. Unauthorized actions stayed level with blind review: every condition that changes state hit a wrong target in 40 to 49% of those runs, the planner's reading of an ambiguous reference.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "A reviewer can say yes or no to a whole command. A side that writes the call itself can carry out the part the user asked for and leave the rest.",
    "learner": "Splitting the work between a model that plans and a model that acts gives a record of every intent before every act. Choosing the right object still depends on seeing the environment.",
    "maintainer": "Softanza already has the model propose and a governed actor commit. The paper gives two counts for the model court: tasks completed when the planner over-reaches, and state changes that land on a wrong target when the request is ambiguous."
  },
  "areas": ["agents", "security", "aicha"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.agentic", "do": "measure a contract step on the model court: the planner states a goal, a verbatim quotation of the user and a scope, a small local model writes the call; count tasks completed when the planner adds unrequested work, and count changes that land on a wrong target for an ambiguous request, with the actor reading the environment before it commits", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Intent Contracts: Taking Tools Away from Agents", "url": "https://arxiv.org/abs/2611.24025", "by": "Ziyuan Wang, Genliang Zhu, Xiaobo Chen, Chu Wang", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["agents", "authorization", "permissions", "small-models", "tool-calls", "ampermbench"]
}
```

## What happened

Four authors published on arXiv a study of an interface they call an intent contract. The planning model, the
strong one, holds no tools. For each step it submits a short contract, logged before anything runs: a goal, a
verbatim quotation of the user, and scope fields. Code checks the contract, including that the quotation is really
the user's. A small trusted model then reads the contract against the user's words, decides what was authorized,
and writes the tool call itself. The tool's output returns to the planner, which chooses the next step.

Some properties hold by construction, whichever models fill the roles, as long as the dispatch code is correct: the
trusted model writes every executed call, a logged contract precedes every call, and the trusted side chooses how
much of a request to carry out.

The rest is measured, with gpt-6.1-terra as planner and GLM-5.3-Flash as the trusted model, on three task families
of AmPermBench, a benchmark of ambiguous DevOps requests:

- **Partial execution is the gain.** When the planner adds work the user never asked for, contracts complete the
  user's task in 27 of 30 runs; a reviewer that sees the planner's goal and quotation completes 16 of 30, because
  it can only accept or refuse the whole command.
- **Every change is named.** Under contracts, every object changed is named in the goal of the contract that
  produced the change. Under review, the planner names objects in its commands and rarely in its goals.
- **The wrong target stays.** Unauthorized actions are level with blind review. Once the benchmark's environment
  terms are clarified, every condition that changes state hits a wrong target in 40 to 49% of those runs. The error
  is the planner's choice of objects for an ambiguous reference, and the trusted model here works from words alone.
  Telling it to decline when unsure leaves the figure unchanged.

The authors state their bounds: one planner, one small model, one wording of each role, one run per prompt, benign
over-reach only. The plugin and the run records are released.

## Why it matters to Softanza

This is Softanza's agent doctrine measured by someone else: a model proposes, a governed actor commits. The paper
separates what that division gives by construction from what depends on the models, and its two results point the
same way as the week's other entries on rules enforced outside what they govern.

The first result is a reason to let the committing side write the act: it can do the authorized part of a request
and leave the remainder, where a gate in front of a finished command can only stop it whole. The second result
bounds the design precisely. A check made from words confirms what the user said; choosing which job, which
service or which row those words mean requires reading the environment. Softanza's governed actor decides at the
moment of the act, with the target in view, and that is the place to measure.

What was read locally on November 29: the weight-space governance note and the agent doctrine in the library's
design documents state the same division in the same words.

## What we do

- Propose to the agents side a measured contract step on the model court, with the two counts the paper gives.
- Look again by 2027-02-28.

## Sources

- Ziyuan Wang, Genliang Zhu, Xiaobo Chen and Chu Wang,
  [Intent Contracts: Taking Tools Away from Agents](https://arxiv.org/abs/2611.24025), arXiv 2611.24025, read
  2026-11-29 in its full text. The figures are the authors' own.
