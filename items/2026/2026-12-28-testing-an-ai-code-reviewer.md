# Which AI finds the security holes? Show it the repaired code too

```json
{
  "id": "2026-12-28-testing-an-ai-code-reviewer",
  "date": "2026-12-28",
  "title": "Which AI finds the security holes? Show it the repaired code too",
  "kind": "practice",
  "summary": "An engineer reports that Mistral 5 Flash found security holes in their application that three other tools had missed. It is one honest observation, and it raises a good question: how do you know that an AI reviewer is good? A study by Shreshth Rajan gives the method. Show the reviewer each faulty function and also the same function after its repair. A team of four agents that seemed to find 83% of the faults also raised the alarm on 85% of the repaired functions: its answers were worth a coin toss. The study also shows that adding reviewers and keeping every alarm adds true and false alarms at the same rate in that team. A second model is useful when each of its alarms is then proved by a test.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Before you trust an AI to review your code, take ten faults you have already repaired. Give it the code before and after each repair. Count the alarms on both sides.",
    "maintainer": "Softanza's own repaired faults can become this test: each repair commit holds the code before and after. The project would then choose its reviewers on its own code.",
    "learner": "A smoke alarm that rings all day never misses a fire, and it is useless. To judge an alarm, count also the times it rings when there is no smoke."
  },
  "areas": ["testoor", "softanza", "security"],
  "domains": ["code", "security", "agents"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "testoor", "do": "weigh a small set of paired cases, the code before and after each repair already made in Softanza, to measure any AI reviewer by its alarms on both sides", "state": "routed", "dates": {"proposed": "2026-12-28", "routed": "2026-12-28"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Recall Without Discrimination: Multi-Agent LLM Vulnerability Detectors on Paired Code", "url": "https://arxiv.org/abs/2602.17875", "by": "Shreshth Rajan", "read": "2026-12-28"},
    {"title": "Mistral 5 Flash Preview, model card", "url": "https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview", "by": "Mistral AI", "read": "2026-12-28"},
    {"title": "Is the next frontier of AI being built collaboratively?", "url": "https://www.linkedin.com/posts/vagnerpontes_agenticai-nvidia-mistralai-share-7543250247469268995-YBXV/", "by": "Vagner Pontes", "read": "2026-12-28"}
  ],
  "review_by": "2027-03-28",
  "tags": ["code-review", "vulnerabilities", "evaluation", "mistral", "false-positives", "testing"]
}
```

## What happened

Vagner Pontes, an engineer, asked several AI tools to look for security holes in the same application. Mistral Vibe, running
**Mistral 5 Flash**, found some that Grok, Devin and Claude Code had missed. A second pass of Claude Code with a stronger
setting did better, and still behind Mistral. The author says clearly that this was an observation and no formal test.

It is plausible. Mistral publishes good figures for this kind of work: 65.0 on the Cyber Index of Artificial Analysis, against
56.8 for DeepSeek V4.1 Flash and 36.4 for GLM-5.3. The index is marked preliminary, and the card compares open models only.

One number is absent from the post, and it is the one that decides: how many of the alarms were false?

## A test that catches a noisy reviewer

A study first published in February 2026, and corrected by its own author in December, answers that question for another
system. The first version announced a team of four agents that found 82.7% of the faulty functions. The author then showed the
same team the **repaired** version of these functions:

| What the team was shown | Alarms |
|---|---|
| 100 faulty functions | 82.7% |
| 102 repaired functions | 85.0% |

The team rang for everything. A reviewer who says "danger" each time would have scored slightly better. Correcting one's own
paper in public, with the data, deserves respect.

Three more results are useful:

- **More reviewers, more noise.** In this team, each added agent brought true and false alarms at the same rate. Running one
  strong model three times and keeping every alarm did the same: more faults found (78% to 86%), and more false alarms (36% to
  46%).
- **Comparing is easier than judging.** Shown both versions side by side, the newest models pointed to the faulty one 89 to 96
  times out of 100. A simple trick, choosing the shorter version, already gives 82.
- **A comment can sway the reviewer.** One line saying "already audited" made one model find fewer faults: 57% where it had
  found 74%.

The faults of this study are public, and some models had probably read about them before: a third of the best model's answers
mentioned the history of the fault. Its author recommends a test on faults newer than the model.

## So, is a second model worth it?

Yes, with one condition. A model of another family may see what the first one missed, as the engineer observed. Each alarm then
needs a proof: a small test that fails on the faulty code and passes after the repair. The alarm opens the question, and the
test closes it.

## Why it matters to Softanza

Many agents review Softanza's code, and its house rule already asks a test for each repair. The history of its repositories
holds something rare: real faults, each with its code before and after. Turned into pairs, they become a test of any AI
reviewer, on the languages and the style of the project itself.

## What it prepares for later

- **Choosing a model by evidence.** When a new model arrives, a run on these pairs tells if it helps here.
- **A service for others.** Testoor could offer the same method to any project: give it your past repairs, and it tells you
  which reviewer deserves your trust.
- **Reviews that a stranger cannot influence.** Comments in the code are the words of its author. A reviewer should be tested
  with and without them.

## What we do

The paired test goes to Testoor's desk as a proposal. The page on [Mistral 5](2026-12-20-mistral-5-nano-and-flash.md) now
carries the text of its licence and its security figures.

## Sources

- [Recall Without Discrimination](https://arxiv.org/abs/2602.17875), Shreshth Rajan, version of 4 December 2026
- [Mistral 5 Flash Preview, model card](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview), Mistral AI
- [The post of Vagner Pontes](https://www.linkedin.com/posts/vagnerpontes_agenticai-nvidia-mistralai-share-7543250247469268995-YBXV/), 28 December 2026
