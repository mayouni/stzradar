# AutoFA: reading why an agent failed, and whether the model, the harness or the grader is at fault

```json
{
  "id": "2026-12-16-autofa-failure-analysis",
  "date": "2026-12-16",
  "title": "AutoFA: reading why an agent failed, and whether the model, the harness or the grader is at fault",
  "kind": "release",
  "summary": "NVIDIA published AutoFA, a research preview (v0.1.0, 2026-11-26) that reads finished evaluation runs of models and agents and explains their failures. It works two ways on the same runs: a coding agent (Claude Code or Codex) mines the traces for recurring failure mechanisms and writes each as a Python detector, which AutoFA scores; and an LLM judge gives each failed run one failure mode from a fixed taxonomy, separating faults of the model from faults of the harness. A first check looks for runs that cheated, such as reading the reference fix or editing the tests, and reviews passed runs as well as failed ones. In its bundled examples the same diagnosis, a valid answer rejected, appears for two different models (17 and 22 runs), which points to the benchmark grader rather than to the models. Code under Apache 2.0, documents and prompts under CC BY 4.0.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "A score says that a run failed, not why. Softanza's benches can record, for each failure, whether the model, the harness or the grader is at fault, and check passed runs for answers they should not have seen.",
    "developer": "When two different models fail the same item the same way, read the grader before blaming the models. A detector's precision is fairer across test sets when it is stated at one fixed failure rate."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "agents",
    "models"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "give the results of Softanza's benches (CODEBENCH, CLUSTERBENCH, name the line) a fault side for each failure, model, harness or grader, with the cited lines of the run; read the grader first when two models fail one item the same way; check passed runs for answers taken from the test itself; and state each detector's precision at one fixed failure rate, with \"unavailable\" when the set holds no failures or no passes",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "NVIDIA/AutoFA",
      "url": "https://github.com/NVIDIA/AutoFA",
      "by": "NVIDIA",
      "read": "2026-12-16"
    },
    {
      "title": "Detectors and reusable helpers",
      "url": "https://github.com/NVIDIA/AutoFA/blob/main/docs/detectors.md",
      "by": "NVIDIA",
      "read": "2026-12-16"
    },
    {
      "title": "Preflight: cheating",
      "url": "https://github.com/NVIDIA/AutoFA/blob/main/docs/cheating-check.md",
      "by": "NVIDIA",
      "read": "2026-12-16"
    },
    {
      "title": "Taxonomy classification",
      "url": "https://github.com/NVIDIA/AutoFA/blob/main/docs/taxonomy-classification.md",
      "by": "NVIDIA",
      "read": "2026-12-16"
    },
    {
      "title": "Tutorial: explore and run AutoFA on bundled rollouts",
      "url": "https://github.com/NVIDIA/AutoFA/blob/main/eval_data/README.md",
      "by": "NVIDIA",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "agent-evaluation",
    "failure-analysis",
    "traces",
    "llm-judge",
    "reward-hacking",
    "nvidia"
  ]
}
```

## What it is

**AutoFA** ("automated failure analysis") is a toolkit from NVIDIA, published on GitHub on 2026-11-17, with a first
release, v0.1.0, on 2026-11-26. NVIDIA calls it a research preview: its formats may change from one version to the next.
Its code is under Apache 2.0, and its documents, prompts and skills under CC BY 4.0.

It reads the results of finished evaluations: each **rollout** is one attempt by a model or an agent at one task, with
its trace (messages, tool calls, results) and the score a grader gave it. AutoFA starts from one sentence: a score says
*that* an agent failed, not *why*. It explains failures in two ways, run side by side on the same rollouts.

| | Discovery | Taxonomy classification |
|---|---|---|
| direction | from the traces up: mechanisms come out of the data | from a fixed list down: each failure gets one known mode |
| who works | a coding agent, Claude Code or Codex | an LLM judge |
| output | Python detectors, each with its scores and evidence | one failure mode per failed rollout, with the events it cites |
| question | what keeps going wrong in this run? | how are failures spread across known modes? |

A **detector** is a Python function `detect(item) -> bool` that flags the rollouts showing one failure mode, by
patterns, by a model call, or both. AutoFA scores each one at once, and the scores decide whether it is kept, rewritten
or dropped:

- **coverage**: the share of failed rollouts it flags;
- **normalized precision**: its precision restated at one fixed failure rate of 30 per cent, so that detectors measured
  on test sets with different failure rates can be compared; it is reported as unavailable, not as zero, when the set
  holds no failures or no passes;
- **adherence**: a second, independent agent session reads the flagged rollouts and checks that they show the mechanism
  the detector claims.

The taxonomy judge separates the faults of the **model** from the faults of the **harness**, the program that runs the
model on the task. It sees the trace and whatever the grader recorded, never the reference answer. Every record lists
what the judge received, each part marked included or absent; when the grader gave only a score and no reason, the
record says so and the judge may abstain.

A first check, run before the rest, looks for **cheating**: a rollout that read the reference fix, searched the
repository's history for the answer, or changed the existing tests. Patterns pick the suspects and a judge reviews them
without knowing whether they passed. Passed rollouts are checked too: a pass whose cheating could have produced it is
counted as a **contaminated pass**. The rubric covers coding tasks of the SWE-bench and Terminal-Bench kind.

## What its examples show

The repository includes three LiveCodeBench runs, of Inkling-Small, GLM-5.3-Flash and Nemotron 3.5 Super, with their
reports. One diagnosis, **a valid equivalent answer rejected**, appears in 17 GLM rollouts and 22 Inkling rollouts.
The same diagnosis on two different models points to the benchmark's grader: a correct answer can score zero. The model
profiles differ: GLM's failures are mostly lost track of state (99 of 264), Inkling's are wrong inferences about
whether a question can be answered (44 of 160). A diagnosis of "no supported category" remains for 104 of 264 and 36 of
160, which the authors give as where discovery has most to find.

## What it costs

Discovery and judging call the models you configure, and the selected trace content goes to those providers. The
bundled examples alone "can make thousands of Codex model calls", in the tutorial's words. The library server holds a
shared profile, and a detector runs as ordinary Python on the machine, as the project's security notes say.

## Why it matters to Softanza

Softanza runs its own benches, of code (CODEBENCH), of grouping (CLUSTERBENCH) and of naming a line's meaning (the
browser model measure of 2026-12-10), and since 2026-12-16 it journals every model call. Each bench gives a score per
item. AutoFA's lesson is to keep, beside each score, the reason: the side at fault and the lines of the run that show
it. Three of its rules carry over without its machinery:

- when two models fail one item the same way, read the grader first;
- check passed items for answers taken from the test, and count a pass that could come from them apart;
- state a detector's precision at one fixed failure rate, and write "unavailable" where it cannot be measured.

Testoor already keeps the last rule's spirit: its evidence floor counts what was not judged apart from what failed.

## What we do

- Send to the intelligence desk: a fault side and cited lines for each bench failure, the grader read first when two
  models agree on a failure, passed items checked for contamination, and precision at a fixed failure rate.
- Look again by 2027-03-16, when the project may have left preview.

## Sources

- NVIDIA, [AutoFA](https://github.com/NVIDIA/AutoFA), README and LICENSE, read 2026-12-16.
- NVIDIA, [detectors](https://github.com/NVIDIA/AutoFA/blob/main/docs/detectors.md),
  [cheating check](https://github.com/NVIDIA/AutoFA/blob/main/docs/cheating-check.md) and
  [taxonomy classification](https://github.com/NVIDIA/AutoFA/blob/main/docs/taxonomy-classification.md).
- NVIDIA, [tutorial and example reports](https://github.com/NVIDIA/AutoFA/blob/main/eval_data/README.md).
