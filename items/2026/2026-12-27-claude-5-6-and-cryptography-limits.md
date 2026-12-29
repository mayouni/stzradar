# Claude Opus 5.6 and Sonnet 5.6 arrive, and two companies limit cryptography research with their models

```json
{
  "id": "2026-12-27-claude-5-6-and-cryptography-limits",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "Claude Opus 5.6 and Sonnet 5.6 arrive, and two companies limit cryptography research with their models",
  "kind": "release",
  "summary": "Anthropic released Claude Opus 5.6 and Sonnet 5.6 on 2026-12-21 at the price of the models before them. By its own figures, Opus 5.6 at medium effort scores 56% on the coding test FrontierCode 2.0, against 31% for Opus 5.5, at a lower cost. Thinking is always on, and a request that turns it off returns an error. Most questions of research in cryptography, number theory, complexity theory and quantum algorithms are sent to the earlier model. On 2026-12-27 Google DeepMind announced safeguards with the same aim on its latest Gemini models.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "developer",
    "maintainer",
    "user"
  ],
  "notice": {
    "developer": "If your program turns thinking off, remove that option before you move to Opus 5.6 or Sonnet 5.6: the request returns an error. Read which model answered.",
    "maintainer": "Work on cryptography or number theory may be answered by an earlier model. Record the model that answered beside each result.",
    "user": "Some questions of advanced mathematics now go to an earlier model, and the application tells you when that happens."
  },
  "areas": [
    "stzlib.intelligence",
    "stzlib.security",
    "softanza"
  ],
  "domains": [
    "models",
    "security",
    "society"
  ],
  "concerns": [
    "trust",
    "cost",
    "correctness"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "measure Opus 5.6 and Sonnet 5.6 on CODEBENCH at low and medium effort, with the cost of each task, and record for each answer the model that gave it",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    },
    {
      "area": "stzlib.security",
      "do": "in the post-quantum work, record which model answered each question, and keep a second way to check, since questions of cryptography may be sent to an earlier model",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "claimed",
  "sources": [
    {
      "title": "Introducing Claude Opus 5.6 and Claude Sonnet 5.6",
      "url": "https://www.anthropic.com/news/claude-opus-5-6",
      "by": "Anthropic",
      "read": "2026-12-27"
    },
    {
      "title": "Dedicated cryptanalysis safeguards for Gemini",
      "url": "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/",
      "by": "Google DeepMind",
      "read": "2026-12-27"
    },
    {
      "title": "Claude Code changelog, version 2.1.354",
      "url": "https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md",
      "by": "Anthropic",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-03-27",
  "tags": [
    "claude",
    "opus-5-6",
    "sonnet-5-6",
    "gemini",
    "cryptography",
    "safeguards",
    "effort"
  ]
}
```

## What happened

Anthropic released two models on December 21, 2026. The prices per million tokens stay the same: 4 dollars to read and 20 to
write for Opus 5.6, 2 and 10 for Sonnet 5.6. The scores below are Anthropic's.

| FrontierCode 2.0, a coding test | score | the model before |
|---|---|---|
| Opus 5.6, medium effort | 56% | 31% |
| Sonnet 5.6, medium effort | 47%, at 0.59 dollars a task | 15%, at 0.37 dollars |
| Sonnet 5.6, low effort | 42%, at 0.48 dollars a task | |

The Sonnet row deserves a second look. The price of a token is unchanged, and at medium effort a task costs more, because the
model reads more before it answers. The price of a finished task is the figure to compare.

Two things change for a program that calls these models. Thinking is always on, and a request that turns it off returns an
error. In Claude Code, effort starts at medium, and the level saved for the earlier models does not carry over.

## The limits on cryptography

In December, Anthropic and OpenAI said that unreleased models had helped to find weaknesses in some widely used
cryptography. Both new Claude models now send most research questions in cryptography, number theory, complexity theory and
quantum algorithms to the earlier model, and some questions in nearby fields too. Similar filters cover biology,
cybersecurity and the training of language models. The user is told when it happens. Anthropic says the filters are strict on
purpose at first and will catch some ordinary work.

Google DeepMind announced the same aim for its latest Gemini models on December 27. It says that moving a program to
post-quantum cryptography, securing software, study and the checking of proofs remain possible.

## Why it matters to Softanza

- Softanza's security desk is moving to post-quantum cryptography, and its mathematics module touches number theory. Some of
  their questions may be answered by an earlier model, so a result should carry the name of the model that gave it.
- The desk searched Softanza's library on its main branch for a request that names a Claude model or sets thinking, and found
  none, so nothing there breaks.
- This desk's own survey was written by Opus 5.6. Its judgement of its maker's model deserves an outside measure, which is
  why the first action is a measurement on Softanza's own tasks.

## What we do

- Propose to the intelligence desk a measurement on Softanza's coding tasks, with the cost of each finished task.
- Propose to the security desk to record the model behind each answer.
- Look again by 2027-03-27, when the filters should be narrower.

## Sources

- Anthropic, [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/news/claude-opus-5-6), read 2026-12-27.
- Google DeepMind, [Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/), read 2026-12-27.
- Anthropic, [Claude Code changelog, version 2.1.354](https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md), read 2026-12-27.
