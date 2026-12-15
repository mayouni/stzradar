# Anthropic raises two of its own risk ratings, and names weight security as the reason

```json
{
  "id": "2026-12-15-anthropic-risk-ratings-raised",
  "date": "2026-12-15",
  "title": "Anthropic raises two of its own risk ratings, and names weight security as the reason",
  "kind": "practice",
  "summary": "On December 10, 2026, Anthropic updated two ratings of its August risk report. Catastrophic misalignment moved from very low to low, because its current best model is substantially more capable, not because of an incident; automated AI research and development moved from low to uncertain, because, in its words, no frontier developer can yet stop the most capable attackers from stealing model weights. It delays its next frontier pretraining to January, tries a 14-day wait before new models are used for capabilities research, and restricts the compute clusters that hold weights.",
  "stance": "learn",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "A frontier lab publishes a qualitative rating, says what moved it and what it does in answer; Softanza's security desk can state its own posture the same way, rating, reason and measure.",
    "learner": "A risk rating is useful when it says what changed it and what is done about it, and this update does both."
  },
  "areas": ["security"],
  "domains": ["models", "security", "society"],
  "concerns": ["trust"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Updating the alignment and AI R&D risk assessments from our August Risk Report", "url": "https://www.anthropic.com/news/risk-report-updates", "by": "Anthropic", "read": "2026-12-15"}
  ],
  "review_by": "2027-03-15",
  "tags": ["anthropic", "risk", "weights", "safety", "governance"]
}
```

## What happened

Anthropic published an update to two ratings of its August risk report on December 10, 2026. The risk of catastrophic
misalignment moved from "very low" to "low", which it attributes to the capability of its current best model and not to
any incident. The risk from automated AI research and development moved from "low" to "uncertain", and the reason given
is security: no frontier developer, it writes, has protections strong enough to stop the most sophisticated attackers
from stealing weights. Its measures are a delay of its next frontier pretraining until January, an experimental 14-day
wait before a new model is used for capabilities research, and restricted clusters for the weights. A full report is
promised in the coming months. The ratings are qualitative; the post gives no scores.

## Why it matters to Softanza

It is a pattern worth copying more than a fact to act on: a rating, the reason it moved, and the measures taken, in
one short public text. Softanza's security desk keeps its posture in its own documents; written in this shape, a change
of posture explains itself. And the reason Anthropic gives, the theft of weights, is the same concern as Softanza's
work on local models and declared model files.

## What we do

- Nothing to route. Recorded as a practice.
- Look again by 2027-03-15, when the full report is due.

## Sources

- Anthropic, [Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates), 2026-12-10.
