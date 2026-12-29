# Netflix cut a machine learning job from nine hours to one by measuring the waiting first

```json
{
  "id": "2026-12-29-netflix-nine-hours-to-one",
  "date": "2026-12-29",
  "title": "Netflix cut a machine learning job from nine hours to one by measuring the waiting first",
  "kind": "practice",
  "summary": "For each episode, Netflix runs several models to choose pictures for its artwork. An episode of 45 to 60 minutes took about nine hours in the usual case and almost 25 hours in the slowest cases. Before changing any model, the team measured where the time went: the calculation was 39% of it. The rest was bringing the video in, waiting for one job to end before the next could start, and finding a free machine. The new system lets pieces of video flow through reading, preparation and model at the same time, and keeps small tasks away from the graphics cards. The time fell to about one hour, and to 1 hour 18 minutes in the slow cases. The lesson fits any program made of steps: measure the share of real work before buying a faster machine or changing a model.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "Write two times for each step: how long it worked, and how long passed from its request to its answer. If work is 39% of the total, even a model that answers instantly leaves 61% of the time.",
    "learner": "In a kitchen, the cook may work for ten minutes on a meal that takes an hour to arrive. To serve faster, look first at where the plate waits.",
    "maintainer": "When several models follow one another over many documents, compare two orders: every model for each document, or every document for each model. The second loads each model once."
  },
  "areas": ["softanza", "foundry", "testoor"],
  "domains": ["models", "data", "learning"],
  "concerns": ["speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "let a flow of models report its total time in three parts, loading, work and waiting, and let it take a list of documents stage by stage, so that each model is loaded once for the whole list", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog", "url": "https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4", "by": "Netflix Technology Blog", "read": "2026-12-29"},
    {"title": "Ray Data: A dynamic and scalable system for heterogeneous data processing", "url": "https://arxiv.org/abs/2501.12407", "by": "Frank Sifei Luan, Ron Yifeng Wang and others", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["performance", "pipelines", "batch-inference", "gpu", "waiting-time", "video"]
}
```

## What happened

Netflix published this account on December 28, 2026. When an episode arrives, several models look at it and propose the pictures that may become its artwork. The system had been built for search,
and a launch has a date.

| | before | after |
|---|---|---|
| usual time for an episode of 45 to 60 minutes | about 9 hours | about 1 hour |
| slow cases (1 episode in 20 takes longer than this) | almost 25 hours | 1 hour 18 minutes |

## The step that made the difference

The team began with a question: **of these nine hours, how many are real calculation?** The answer was 39%, about three and a half hours. The other five and a half went to three kinds of waiting:

- bringing the delivered video into the system;
- waiting for one model's job to end before the next one could start;
- finding a machine for each job.

This figure decides everything after it. A model that answers instantly would still leave five and a half hours. And removing every wait, with the same calculation, would leave three and a half. Reaching one hour therefore means, by Radar's calculation, that the team did both:
removed the waits, and did more of the work at the same time.

## How the new system works

- **Small tasks stay on an ordinary machine**: finding the files, looking for an answer already computed, joining the results. The graphics cards, which are expensive, only run models.
- **The video flows in pieces.** While one piece is in the model, the next is being prepared and a third is being read. This uses an open tool named **Ray Data**.

The research paper behind Ray Data measured the same idea on 64,535 videos. When each step waits for the whole previous step, the first result came after 31 minutes and the last after 61. When the pieces flow, results come almost at once.
Letting the program share its machines out while running reached 91% of the best time the graphics cards allow. The paper also names the danger: keep too many pieces ready and memory fills up; keep too few and the
graphics card waits.

## Why it matters to Softanza

Softanza met the same fact in its own workshop. A test that uses the library took 85 seconds, of which about one second was the test and the rest was preparing the library. Preparing it once and sharing it brought a sweep of 2,334 files
from about 20 hours to 21 minutes. The tests themselves had stayed the same.

The place to apply it next is the **flow**, Softanza's way to connect several models. A flow already records how long each model worked, and the engine records how long each model took to load. Put side by side in one report,
they would give the share of real work.

The order matters too. Take 36 documents and two models that share one place in memory. Document by document, the models are loaded up to 72 times. Model by model, they are loaded twice.

## What it prepares for later

- **Several cameras or long recordings on one box.** Reading, preparing and recognising can run at the same time, with a small and fixed number of pieces waiting between them.
- **A promise on the slow cases.** Netflix gives two figures, the usual time and the slow time. A person who waits remembers the second.

## What we do

- Propose to Softanza's work on models a report in three parts, loading, work and waiting, and a flow that takes a list of documents model by model.
- Look again by 2027-06-29.

## Sources

- Netflix Technology Blog, [From Nine Hours to One](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4), December 28, 2026. The page was read through the extracts that a search engine gives, on 2026-12-29;
  the figures are Netflix's own. The hours computed from the 39% are Radar's.
- [Ray Data](https://arxiv.org/abs/2501.12407), version 6, October 21, 2026: the abstract, the introduction and section 5.1.2 were read. Its figures are the authors' own.
