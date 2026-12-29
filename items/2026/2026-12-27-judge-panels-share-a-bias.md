# When several AI judges agree, part of their agreement is a habit they share

```json
{
  "id": "2026-12-27-judge-panels-share-a-bias",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "When several AI judges agree, part of their agreement is a habit they share",
  "kind": "paper",
  "summary": "Teams often ask several language models to grade an answer, and take their agreement as a sign of quality. A paper compares six such judges with people on seven public collections of ratings. The judges agree with each other more than with people. On five of the seven, 19 to 48% of what the judges have in common is left unexplained by human preference, after correcting for the noise in human ratings. Five usual remedies gave no steady improvement.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer",
    "learner"
  ],
  "notice": {
    "maintainer": "Agreement between AI judges measures how alike they are. Keep a set of answers graded by people, and compare the judges with it.",
    "developer": "Where a program can check an answer, let the program decide. Use a model as judge only for the rest, beside some human grades.",
    "learner": "Three friends who read the same book may repeat the same mistake. Agreement helps when the sources are independent."
  },
  "areas": [
    "stzlib.testoor",
    "stzlib.intelligence"
  ],
  "domains": [
    "models",
    "code"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "wherever a benchmark is graded by a language model, keep a sample graded by at least two people, and report the agreement of people with people, of judges with judges, and of judges with people",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    },
    {
      "area": "stzlib.testoor",
      "do": "treat the agreement of several model judges as one piece of evidence, and say so in the grade",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels",
      "url": "https://arxiv.org/abs/2612.36354",
      "by": "the authors, arXiv",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-06-27",
  "tags": [
    "evaluation",
    "llm-judge",
    "agreement",
    "benchmarks"
  ]
}
```

## What happened

To grade thousands of answers, teams ask language models to be the judges, and often ask several to be safe. If they agree, the
grade is trusted. The paper asks what that agreement is worth.

Six judges graded answers that people had also graded. The table gives the agreement of two raters, where 1 is perfect and 0 is
chance.

| collection | two people | two judges | a judge and a person |
|---|---|---|---|
| MultiPref | 0.27 | 0.75 | 0.32 |
| SummEval, relevance | 0.30 | 0.47 | 0.28 |
| MT-Bench | 0.69 | 0.88 | 0.71 |

People disagree among themselves, and that alone lowers their agreement with any judge. So the authors remove this noise by
calculation, and measure what remains: the part the judges share and human preference does not explain. It is 19 to 48% on five
collections, 8% on MT-Bench, and 3% on the last, FRANK.

They tried five usual remedies, among them a common checklist, adjusted thresholds and rewritten instructions. None lowered
this part steadily, and some raised it.

**The condition.** The calculation supposes that the people share no bias of their own. The authors checked this on one
collection, where two independent groups of people had graded. The desk read the main text and part of its appendices.

## Why it matters to Softanza

Softanza prefers a check that a program can make: a test passes or fails. The desk's survey of the week also contains results
graded by models, and so will Softanza's own work on writing, translation and tutoring. There, three judges in agreement may
count as one voice.

## What we do

- Propose a human sample beside every model judge, with the three agreements reported.
- Propose to Testoor that several model judges count as one piece of evidence.
- Look again by 2027-06-27.

## Sources

- the authors, arXiv, [Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels](https://arxiv.org/abs/2612.36354), read 2026-12-27.
