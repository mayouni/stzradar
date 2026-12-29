# Medical AI from Tunisia: twenty researchers, and a study that shows how to read a small test

```json
{
  "id": "2026-12-29-tunisia-medical-ai-index",
  "date": "2026-12-29",
  "title": "Medical AI from Tunisia: twenty researchers, and a study that shows how to read a small test",
  "kind": "practice",
  "summary": "Dr Riadh Chaker published a list of twenty researchers, in Tunisia and abroad, who work on AI for medicine. The list sorts their studies by the origin of the data: Tunisian patients, or public international collections. Radar read one of the studies made with Tunisian data. It reads 560 pathology reports, written in French, from the Military Hospital of Tunis, and finds the matching codes in three international medical vocabularies. Its best system answers 79.2% of the cases correctly against 75.5% for the simpler one. The test holds 53 cases, so the difference is two cases, and the authors say themselves that chance could explain it. The lesson serves everyone who compares two models: count the cases before reading the percentages.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer", "user"],
  "notice": {
    "developer": "When you compare two models on the same questions, look only at the questions where they disagree. If one wins all of them, it takes at least five to pass the usual limit of 5%. With fewer, collect more questions.",
    "learner": "Turn a percentage back into a count. A rise from 75.5% to 79.2% sounds like progress; on 53 questions, it is 42 right answers in place of 40.",
    "maintainer": "Softanza chooses a model only when its wins are unlikely to be luck. It can also tell the reader when a set of questions is too small to decide.",
    "user": "Before you trust a medical AI, ask two questions: on whose patients was it tested, and on how many?"
  },
  "areas": ["softanza", "aicha", "zindara"],
  "domains": ["models", "data", "society", "learning"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "In the model comparison, separate two answers that share one word today: a challenger that lost, and a set of questions too small to decide; say how many more disagreements would be needed.",
      "state": "routed",
      "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Tunisia Medical AI Index: 20 Researchers to Know (December 2026 Snapshot)", "url": "https://www.linkedin.com/pulse/tunisia-medical-ai-index-20-researchers-know-december-dr-riadh-chaker-7kjgf/", "by": "Dr Riadh Chaker", "read": "2026-12-29"},
    {"title": "Accurate Clinical Entity Recognition and Code Mapping of Anatomopathological Reports Using BioClinicalBERT Enhanced by Retrieval-Augmented Generation", "url": "https://www.mdpi.com/2306-5354/13/1/30", "by": "Hanene Boussi Rahmouni and colleagues, Bioengineering 13(1), 30", "read": "2026-12-29"},
    {"title": "Anatomical prognosis after idiopathic macular hole surgery: machine learning based prediction", "url": "https://pubmed.ncbi.nlm.nih.gov/35180831/", "by": "Zgolli, El Zarrug, Meddeb, Mabrouk, Khlifa", "read": "2026-12-29"},
    {"title": "Artificial Intelligence for Cardiac Diseases Diagnosis and Prediction Using ECG Images on Embedded Systems", "url": "https://pubmed.ncbi.nlm.nih.gov/36009560/", "by": "Mhamdi, Dammak, Cottin, Dhaou", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["tunisia", "medical-ai", "model-comparison", "small-tests", "french"]
}
```

## What happened

On December 29, 2026, Dr Riadh Chaker published a list of twenty researchers who work on AI for medicine, in Tunisian
universities and hospitals and abroad. The author says plainly that it is a selection and carries no rank.

Two choices make the list useful:

- **It sorts studies by the origin of their data.** Some used Tunisian patients: eye surgery in Tunis, infections in
  intensive care in Sfax, epilepsy in Sfax, pathology reports in Tunis. Others, written in Tunisia, used public
  international collections of images. Both are good research. Only the first group tells how a tool behaves on
  patients in Tunisia.
- **It says what its numbers count.** Each person has a number of citations, the times other papers mention their
  work. That number covers all their subjects, so it measures a whole career, well beyond medical AI.

## A study worth reading closely

A pathology report describes what a specialist saw in a sample of tissue. Computers in different hospitals can
compare such reports only if each finding carries a code from a shared vocabulary.

A team collected 560 reports in French from the Military Hospital of Tunis, made them anonymous, and had pathologists
mark by hand the sample, the test and the finding. The first program finds these three things in the text, with a score of 0.963 out of 1.
The second gives them codes. The team compared a trained classifier alone with the same classifier helped by a search
in the vocabulary:

| vocabulary | classifier alone | with the search | difference on 53 cases |
|---|---|---|---|
| SNOMED CT, for clinical terms | 75.5% | 79.2% | 2 cases |
| LOINC, for laboratory tests | 94.3% | 98.1% | 2 cases |
| ICD-11, for diseases | 79.2% | 84.9% | 3 cases |

The last column is Radar's calculation from the published percentages. The paper tests its own result and reports that
the gain could be due to chance; it estimates that 200 to 250 cases would settle the question. That sentence deserves as much respect as the best score.

## The rule behind it

Two models answer the same questions. The questions where both are right, or both wrong, say nothing about which is
better. Only the disagreements count, and each is like the toss of a coin. If the new model wins all of them:

| disagreements, all won | probability of the same result by luck |
|---|---|
| 2 | 25% |
| 3 | 12.5% |
| 4 | 6.25% |
| 5 | 3.1% |

At the usual limit of 5%, five wins without a loss are the minimum. Two wins cannot decide, however good the model is.

## Why it matters to Softanza

Softanza already applies this rule. When two models can do the same task, it compares them on the same questions, keeps
only the disagreements, and changes the model in place only when luck is an unlikely explanation.

The study suggests a finer answer. "The new model lost" and "there are too few questions to know" call for different
actions: drop the model, or write more questions. Radar proposed that the comparison says which of the two it is.

## What it prepares for later

Dr Chaker announces a platform and a common method to test medical AI in Tunisia. Such a method needs questions
prepared by local specialists, a record of where the data came from, a comparison that resists luck, and patient data
that stays in the hospital. Softanza works on each of these four parts for its own models, in programs that run on an
ordinary computer without sending data away.

For a reader in Zindara, this study is also a good lesson in statistics, with a real question and a small table.

## What we do

- RADAR-COURTSIZE-01, to the intelligence desk: tell "lost" from "too few to decide", with the number still needed.
- Look again by 2027-06-29, for the announced platform.

## Sources

- Dr Riadh Chaker, [Tunisia Medical AI Index](https://www.linkedin.com/pulse/tunisia-medical-ai-index-20-researchers-know-december-dr-riadh-chaker-7kjgf/),
  2026-12-29. Radar read the article, the study of pathology reports, and the summaries of two others.
- Hanene Boussi Rahmouni and colleagues, [the study of 560 pathology reports](https://www.mdpi.com/2306-5354/13/1/30), Bioengineering, volume 13, 2026.
- [The study of eye surgery in Tunis](https://pubmed.ncbi.nlm.nih.gov/35180831/), 114 patients, summary read.
- [The study of heart recordings on a small computer](https://pubmed.ncbi.nlm.nih.gov/36009560/), public images, summary read.
