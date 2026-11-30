# Code repaired by a model after an API change can pass its checks and still be wrong

```json
{
  "id": "2026-11-08-llm-repairs-pass-wrong",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "Code repaired by a model after an API change can pass its checks and still be wrong",
  "kind": "paper",
  "summary": "An API is the set of functions and commands one program offers to others. A study submitted on November 5, 2026 looks at code that AI models repair after documented changes in the APIs of CPython, Node.js and SQLite. Repairs that run without errors can still give wrong answers: a set of checks built on typical inputs let 41% of the wrong repairs through, and adding one input written from the release note, the text that lists what changed, cut that to 6.5%. The expected outputs came from the old program on the old version of the software it runs on.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When an agent repairs code for a changed API, test the repair with one input that uses the change, and take the expected answer from the old version.",
    "learner": "A program that runs without errors can still be wrong: test it with the case that changed, not only with the usual ones.",
    "maintainer": "Before you accept code that a model ported or repaired, test it on edge inputs, inputs chosen to hit the exact case that changed, with expected outputs taken from the old version. Do not rely only on the tests the model wrote for itself."
  },
  "areas": ["stzlib", "haro"],
  "domains": ["code", "models"],
  "concerns": ["correctness"],
  "actions": [
    { "area": "stzlib", "do": "for code moved to Haro by an agent, accept each change only after it passes at least one input that uses the documented difference, with the expected output taken from the old runtime", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations", "url": "https://arxiv.org/abs/2611.08269", "by": "Xiaobo Chen et al.", "read": "2026-11-08" },
    { "title": "Accepted but Wrong, full text (HTML)", "url": "https://arxiv.org/html/2611.08269v1", "by": "Xiaobo Chen et al.", "read": "2026-11-08" }
  ],
  "review_by": "2027-05-08",
  "tags": ["code-repair", "testing", "migration", "paper"]
}
```

## What happened

When a new version of a language or a tool changes how a function behaves, code written for the old version may need
a repair. The authors built 73 such repair tasks over 60 documented changes, in three pieces of software: CPython
(the usual program that runs Python code) from 3.9 to 3.12, Node.js (a program that runs JavaScript code) from 20 to
24, and the SQLite shell (the command-line tool of a small database) from 3.51 to 3.54. The software that a program
runs on is called its runtime.

Four AI models chose the repairs: one frontier model, one of the large models that AI companies offer as a service,
and three open-weight models, whose trained files are published, run on the authors' own machines. Each repair went
through a release gate: the checks a team would run before it ships a change. The expected outputs came from the old
program on the old runtime. The authors wrote down their design in files carrying the date and time before they
called any model, so that the design was fixed before any result was known.

The finding is in the title. With assertions (checks that a result equals what is expected) over typical inputs, the
gate let 0.410 of the wrong repairs through, that is 41%. One extra input, written by hand from the release note so
that it uses the change, cut that to 0.065. The cut held in all three families of open-weight models. Inputs written
by a model that was not shown the old outputs did about as well (0.070). A model that was allowed to decide which old
outputs still applied did worse, because it removed exactly the inputs that showed the change. The tests the models
wrote for their own repairs did not reach statistical significance: their effect could not be told apart from
chance. All are the
authors' reported results. The models chose among a list of candidate repairs rather than writing code freely, and
the authors name this as a bound on their results.

## Why it matters to Softanza

Softanza is doing this work now. Its library is being moved to Haro, Softanza's programming language, largely by
agents (AI programs that write and change code), and the old and new runtimes differ in documented ways. Softanza's
own working rules already say that a test and the code it checks must be written by different authors. This study
measures why, and gives the cheapest remedy: one input for each documented difference, with the expected answer
taken from the old runtime, catches most of the wrong repairs.

## What we do

- Propose to stzlib, Softanza's library, through Central (the session that coordinates Softanza's work across its
  repositories), the check above for changes that agents make while moving code to Haro.

## Sources

- Xiaobo Chen et al., [Accepted but Wrong](https://arxiv.org/abs/2611.08269), arXiv 2611.08269, submitted
  November 5, 2026, and its [HTML full text](https://arxiv.org/html/2611.08269v1), read 2026-11-08. arXiv is a public
  site where researchers post papers. The first part of the full text was read word for word; the rest was read
  through a summary, and nothing here rests on that summary alone.

## Corrections

- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
- 2026-11-09: the port is named by where it goes, Haro; the action and this section say so. Decided by the author.
