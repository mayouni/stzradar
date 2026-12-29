# Netflix cut a machine learning job from nine hours to one by measuring the waiting first

```json
{
  "id": "2026-12-29-netflix-nine-hours-to-one",
  "date": "2026-12-29",
  "title": "Netflix cut a machine learning job from nine hours to one by measuring the waiting first",
  "kind": "practice",
  "summary": "For each episode, Netflix runs several models to choose pictures for its artwork. An episode of 45 to 60 minutes took about nine hours in the usual case and almost 25 hours in the slowest cases. Before changing any model, the team measured where the time went: the calculation was 39% of it. The rest was bringing the video in, waiting for one job to end before the next could start, and finding a free machine. The new system keeps the same models. It lets the video flow through reading, preparation and model at the same time, reuses results already computed, and answers every request. The time fell to about one hour, and to 1 hour 18 minutes in the slow cases; a later rewrite brought the usual time to about 20 minutes. The lesson fits any program made of steps: measure the share of real work before buying a faster machine or changing a model.",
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
    {"area": "stzlib.intelligence", "do": "let a flow of models report its total time in three parts, loading, work and waiting, and let it take a list of documents stage by stage, so that each model is loaded once for the whole list; keep results on disk under a key that includes the fingerprint of the model file", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog", "url": "https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4", "by": "Dewang Sultania, Harry Singh, Victor Chiapaikeo, Obi-Ike Nwoke, Benjamin Klein, Netflix", "read": "2026-12-29"},
    {"title": "Ray Data: A dynamic and scalable system for heterogeneous data processing", "url": "https://arxiv.org/abs/2501.12407", "by": "Frank Sifei Luan, Ron Yifeng Wang and others", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["performance", "pipelines", "batch-inference", "gpu", "waiting-time", "video"]
}
```

## What happened

Netflix published this account on December 28, 2026. When an episode arrives, several models look at it and propose the pictures that may become its artwork. A team waits for them: once a designer
has chosen a picture by hand, the proposals of the models come too late to be useful.

| | before | after, same models |
|---|---|---|
| usual time for an episode of 45 to 60 minutes | 9 hours 10 minutes | about 1 hour |
| slow cases (1 episode in 20 takes longer than this) | almost 25 hours | 1 hour 18 minutes |

A later rewrite of the artwork part, which also looks at fewer pictures, brought the usual time to about 20 minutes.

## The step that made the difference

The team began with a question: **of these nine hours, how many are real calculation?** The answer was 3 hours 35 minutes, or 39%. The rest was waiting: each model was a separate job in a long chain, each job waited for a machine,
and work already done was done again. The team's screens showed how long each job ran. None showed how long it had waited.

This figure decided the project. Models twice as fast would have saved less than two hours. In the end, two thirds of the time saved was waiting. The other third came from calculation about four times faster, with the
same models used better.

## The ideas that removed the waiting

1. **The video flows in pieces.** While one piece is in the model, the next is being read. The first version filled the memory at about 50,000 pictures, because prepared pictures piled up in front of the model.
   The repair: prepare the picture inside the model's own step, and drop it before passing the result on.
2. **The fastest step is the one that never runs.** Each result is kept under a key made of three parts: the algorithm, the version of the video, and the version of the code, which covers the model and its instructions.
   When one changes, the old result stops matching by itself. A cheap machine looks for the result before a graphics card is requested.
3. **One run at work, one waiting.** Episodes of a season arrive one by one, and each arrival asks again for the whole season. A new request replaces the waiting one only if it covers everything in it and more. The run at work is
   left to finish.
4. **Every request receives exactly one ending**: succeeded, failed or cancelled. A caller can act on a failure. Silence only makes it wait.
5. **Every proposed change gets its own copy of the whole system.** The authors call this perhaps the most important of all: with a safe place to try, the team dared to make the other changes.

The research paper behind **Ray Data**, the open tool that moves the pieces, measured the first idea on 64,535 videos. When each step waited for the whole previous step, the first result came after 31 minutes and the last after 61.
Flowing, and sharing the machines out while running, reached 91% of the best time the graphics cards allow.

## Why it matters to Softanza

Softanza met the same fact in its own workshop. A test that uses the library took 85 seconds, of which about one second was the test and the rest was preparing the library. Preparing it once and sharing it brought a sweep of 2,334 files
from about 20 hours to 21 minutes. The tests themselves had stayed the same.

The place to apply it next is the **flow**, Softanza's way to connect several models:

- **The share of real work.** A flow already records how long each model worked, and the engine records how long each model took to load. One report can join them.
- **The order.** Take 36 documents and two models that share one place in memory. Document by document, the models are loaded up to 72 times. Model by model, they are loaded twice.
- **The key of a kept result.** Softanza already keeps results while a program runs, under a key made of the task, the model's declared version, the input and the settings. To keep them from one day to the next, the fingerprint of the model
  file belongs in the key too.

## What it prepares for later

- **Several cameras or long recordings on one box.** Reading, preparing and recognising can run at the same time, with a small and fixed number of pieces waiting between them.
- **A promise on the slow cases.** Netflix gives two figures, the usual time and the slow time. A person who waits remembers the second.

## What we do

- Propose to Softanza's work on models a report in three parts, loading, work and waiting; a flow that takes a list of documents model by model; and results kept on disk under a key that holds the model's fingerprint.
- Look again by 2027-06-29.

## Sources

- Dewang Sultania, Harry Singh, Victor Chiapaikeo, Obi-Ike Nwoke and Benjamin Klein, [From Nine Hours to One](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4), Netflix Technology Blog, December 28, 2026.
  Read in full on 2026-12-29 in the copy that the site Noise republishes. The figures are Netflix's own.
- [Ray Data](https://arxiv.org/abs/2501.12407), version 6, October 21, 2026: the abstract, the introduction and section 5.1.2 were read. Its figures are the authors' own.
