# Small open AI models asked to quote the page that proves each answer reach 84.5% on company reports, and 16 to 167 wrong answers in 1,000 pass every automatic check; Softanza counts the same on its own questions

```json
{
  "id": "2026-11-23-small-models-checkable-evidence",
  "date": "2026-11-23",
  "updated": "2026-11-30",
  "title": "Small open AI models asked to quote the page that proves each answer reach 84.5% on company reports, and 16 to 167 wrong answers in 1,000 pass every automatic check; Softanza counts the same on its own questions",
  "kind": "paper",
  "summary": "In 'Show Your Work' (arXiv 2611.24990, November 18, 2026) Krishna Nandula publishes Filing-Evidence, a test of 1,000 questions over 90 annual and quarterly filings, the financial reports that 45 United States companies must publish. The correct answers are taken from tags the filings carry for computers to read. Each answer must give a page and a quote copied word for word, and a program checks both. Ten open models, whose trained numbers anyone can download, of 7 to 21 billion parameters (the numbers a model learns) ran on one RTX 4090 graphics card. Correct answers with checked evidence ranged from 17.1% to 82.7% in the plain setup, and the best result was 84.5%, by Qwen3.5-9B. Between 16 and 167 answers in 1,000 were wrong and still passed every automatic check; 57% of those were errors of scale or unit, such as thousands read as single units. Retrying after a failed check added up to 3.9 points. Code and data are public. The abstract was read; the figures are the author's.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Ask a model for the quote and the place that prove its answer, and check both with a program. Then count the answers that pass the check and are wrong: that number is the true limit of the check. Here most of them were a figure stated in thousands or millions and read as a plain number.",
    "maintainer": "Softanza's model court, its bench that tests models side by side on the same questions, judges small models on a golden set, a fixed set of questions with known correct answers. The paper adds a measure the court can take on its tasks that pull facts out of a document: answers whose quote a program verified, and among them the wrong answers the check let through, sorted by kind."
  },
  "areas": ["aicha"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "for each answer of the support-desk question set that pulls a fact out of a document, ask for a quote copied word for word and its place in the source, verify both with a program, and report for each model the answers that pass the check and are wrong, sorted by kind of error", "state": "routed", "dates": {"proposed": "2026-11-23", "routed": "2026-11-23"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Show Your Work: Can Small Open Models Read SEC Filings with Evidence a Machine Can Check?", "url": "https://arxiv.org/abs/2611.24990", "by": "Krishna Nandula", "read": "2026-11-23"}
  ],
  "review_by": "2027-02-23",
  "tags": ["small-models", "evaluation", "evidence", "extraction", "benchmark"]
}
```

## What happened

Krishna Nandula's paper of November 18, 2026 asks whether a small open AI model can read a company's financial report
and prove its answer. An open model is one whose trained numbers anyone can download and run. The reports are filings:
the annual and quarterly reports that United States companies publish with the SEC, the government body that oversees
the stock market.

The test, called Filing-Evidence, has 1,000 questions over 90 filings of 45 companies. The filings carry tags written
for computers to read, and the correct answers come from those tags, so no person had to write them. Every answer must
name a page and give a quote, copied word for word, and a program checks that the quote is on that page and contains
the answer.

Ten open models ran on one RTX 4090, a graphics card sold for personal computers. Their size was 7 to 21 billion
parameters, the numbers a model learns in training. Each ran in three setups: plain; with a second try after a failed
check; and with the model's reasoning mode, in which it writes out steps before it answers. The author's figures, from
the abstract:

- Correct answers with checked evidence ranged from 17.1% to 82.7% in the plain setup. The best overall was 84.5%, by
  Qwen3.5-9B.
- Between 16 and 167 answers in 1,000 were wrong and still passed every automatic check. In the plain setup, 57% of
  them were errors of scale or unit: for example, a figure stated in thousands read as a figure in single units.
- Reasoning lowered such errors for 4 of the 5 models that offer it. A second try after a failed check added up to
  3.9 points.

The code and the data are public.

## Why it matters to Softanza

Softanza chooses its small models in its model court, a bench that tests models side by side, by their measured
results on a golden set: a fixed set of questions with known correct answers. Several of its tasks pull one fact out
of a document: a figure, a date, a sentence that states a problem.

The paper's method fits that work for a model of any size. An answer with a quote and a place is an answer a program
can verify, on the user's own machine, with no second model. And its most useful number is one a check cannot give
by itself: how many wrong answers passed. Knowing what kind of errors they were, here units and scale, tells which
second check is worth writing.

## What we do

- Route to Softanza's work on models a count, on its question set of facts taken from documents, of verified answers
  and of wrong answers that pass the check, by kind of error.
- Look again by 2027-02-23.

## Sources

- Krishna Nandula, [Show Your Work: Can Small Open Models Read SEC Filings with Evidence a Machine Can Check?](https://arxiv.org/abs/2611.24990),
  arXiv 2611.24990, November 18, 2026. The abstract was read on 2026-11-23; figures are the author's own.
