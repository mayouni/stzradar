# Intent contracts: the model that plans cannot call tools, and a small trusted model writes every tool call from a recorded note of intent; the measured gain is doing only the requested part, and choosing the wrong object remains

```json
{
  "id": "2026-11-29-intent-contracts-planner-without-tools",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Intent contracts: the model that plans cannot call tools, and a small trusted model writes every tool call from a recorded note of intent; the measured gain is doing only the requested part, and choosing the wrong object remains",
  "kind": "paper",
  "summary": "A paper of November 2026 (arXiv 2611.24025) studies a way of deciding what an AI agent may do, in which the planning model cannot call tools (the programs an agent uses to act, such as a command line). For each step it submits a short contract that is logged before anything runs: a goal, an exact quotation of the user, and fields that limit the scope. Code checks the contract, and a small trusted model writes the tool call. With gpt-6.1-terra planning and GLM-5.3-Flash as the trusted model, on three task families of the AmPermBench benchmark, contracts completed the user's task in 27 of 30 runs when the planner added work nobody asked for, against 16 of 30 for a reviewer that sees the planner's intent, because a reviewer accepts or refuses a whole command. Actions the user did not authorize stayed level with a reviewer that sees only the command: every setup that changes something hit a wrong target in 40 to 49% of those runs, from the planner's reading of a request that could mean more than one thing.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "A reviewer can say yes or no to a whole command. A side that writes the call itself can carry out the part the user asked for and leave the rest.",
    "learner": "Splitting the work between a model that plans and a model that acts gives a record of every intent before every act. Choosing the right object still depends on seeing the environment, the actual files, services and data the request is about.",
    "maintainer": "In Softanza, a model proposes an act and a governed actor, the part that checks each act against rules, commits it. The paper gives two counts for the model court, Softanza's bench that tests models side by side on the same questions: tasks completed when the planner does more than asked, and changes that land on a wrong target when the request is ambiguous."
  },
  "areas": ["agents", "security", "aicha"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.agentic", "do": "measure a contract step on the model court: the planner states a goal, an exact quotation of the user and a scope, and a small model running on the user's machine writes the call; count tasks completed when the planner adds work nobody asked for, and count changes that land on a wrong target for a request that could mean more than one thing, with the actor reading the environment before it commits", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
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

Four authors published on arXiv, a public site for research papers, a study of a method they call an intent contract.
It concerns AI agents: programs in which a language model acts by calling tools, such as a command line or a service
manager. The question is how to stop an agent from doing more than the user allowed.

The planning model, the strong one, cannot call any tool. For each step it submits a short contract, logged before
anything runs: a goal, an exact quotation of the user, and fields that limit the scope. Code checks the contract,
including that the quotation really is the user's. A small trusted model then reads the contract against the user's
words, decides what was authorized, and writes the tool call itself. The tool's output returns to the planner, which
chooses the next step.

Some properties hold by the design itself, whichever models fill the roles, as long as the code that sends the calls
is correct: the trusted model writes every call that runs, a logged contract comes before every call, and the trusted
side chooses how much of a request to carry out.

The rest is measured, with gpt-6.1-terra as planner and GLM-5.3-Flash as the trusted model, on three task families of
AmPermBench. AmPermBench is a benchmark, a fixed set of test tasks, made of ambiguous requests for DevOps work (running
and maintaining servers and services). The contracts are compared with a reviewer: a model that reads each command the
planner wants to run and accepts or refuses it. A "blind" reviewer sees only the command; another sees the planner's
goal and quotation as well.

- **Doing only the requested part is the gain.** When the planner adds work the user never asked for, contracts
  complete the user's task in 27 of 30 runs. A reviewer that sees the planner's goal and quotation completes 16 of 30,
  because it can only accept or refuse the whole command.
- **Every change is named.** Under contracts, every object changed is named in the goal of the contract that produced
  the change. Under review, the planner names objects in its commands and rarely in its goals.
- **The wrong target remains.** Actions the user did not authorize are level with blind review. Once the benchmark's
  terms for the environment are made clear, every setup that changes something hits a wrong target in 40 to 49% of
  those runs. The error is the planner's choice of objects for a request that could mean more than one thing, and the
  trusted model here works from words alone. Telling it to decline when unsure leaves the figure unchanged.

The authors state the bounds of the study: one planner, one small model, one wording of each role, one run per
prompt, and only harmless cases of a planner doing too much. The plugin, the add-on code that runs the method, and
the records of the runs are released.

## Why it matters to Softanza

This is the rule Softanza follows for its agents, measured by someone else: a model proposes an act, and a governed
actor, the part of Softanza that checks each act against rules, commits it. The paper separates what that division
gives by its design from what depends on the models. Its two results agree with other Radar entries of the same week,
on rules that are checked outside the program they control.

The first result is a reason to let the committing side write the act: it can do the authorized part of a request and
leave the remainder, where a check placed in front of a finished command can only stop it whole. The second result
sets a precise bound. A check made from words confirms what the user said; choosing which job, which service or which
row those words mean requires reading the environment, the actual system the request is about. Softanza's governed
actor decides at the moment of the act, with the target in view, and that is the place to measure.

What was read in Softanza's library on November 29: the design note on weight-space governance and the design
documents on agents state the same division in the same words.

## What we do

- Propose to the agents part of the library a measured contract step on the model court, Softanza's bench that tests
  models side by side on the same questions, with the two counts the paper gives.
- Look again by 2027-02-28.

## Sources

- Ziyuan Wang, Genliang Zhu, Xiaobo Chen and Chu Wang,
  [Intent Contracts: Taking Tools Away from Agents](https://arxiv.org/abs/2611.24025), arXiv 2611.24025, read
  2026-11-29 in its full text. The figures are the authors' own.
