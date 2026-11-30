# Loop transformers reach Z.ai's largest model: GLM-5.4 runs 28 shared layers twice, and a paper turns trained small models into loops; Softanza measures a looped model when its weights are published

```json
{
  "id": "2026-11-29-loop-transformers-glm-5-4",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Loop transformers reach Z.ai's largest model: GLM-5.4 runs 28 shared layers twice, and a paper turns trained small models into loops; Softanza measures a looped model when its weights are published",
  "kind": "release",
  "summary": "On November 23, 2026 Z.ai released GLM-5.4, its first leading model built as a Loop Transformer, a model that runs one group of its layers more than once for each token: 28 layers of its base model of 750 billion parameters run twice with the same weights, added to the already trained base by further training. Z.ai states that on a 30-billion-parameter model the looped version scores better at the same size for about 10% more training computation, that answers on most benchmarks (standard test sets) come out 10 to 14% shorter, and that its service gives 70 to 80 tokens a second at peak load; Z.ai announces that it will publish the weights later. The same week a paper (arXiv 2611.31094) presents LoopRes, which lets each looped layer read the outputs of a window of earlier loops, and reports a 29.1% improvement over plain further training for Qwen3-1.7B-Base at twice the computation, across six trained models from three families.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "learner": "A looped model runs the same group of layers several times for each token. It computes more with the same number of weights, and pays for it in time per token.",
    "maintainer": "A looped model has the file size of a small model and the step time of a deeper one, so the two columns of the model court, Softanza's bench that tests models side by side, memory and time, move apart. Softanza's engine runs each layer once per pass today; the measurement is due when a looped model is published with its weights."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models"],
  "concerns": ["speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "when a looped model is published with its weights in a format the engine loads, measure it on the model court against a model of the same file size without loops: answers kept, time per token, and memory for the cache of each pass", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
  ],
  "status": "analysed",
  "confidence": "claimed",
  "sources": [
    {"title": "GLM-5.4: Toward Generalized Coding with Our First Loop Transformer", "url": "https://z.ai/blog/glm-5.4", "by": "Z.ai", "read": "2026-11-29"},
    {"title": "Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals", "url": "https://arxiv.org/abs/2611.31094", "by": "Xuanlei Zhao and ten co-authors", "read": "2026-11-29"},
    {"title": "GLM-5.4: Toward Generalized Coding with Our First Loop Transformer (note)", "url": "https://simonwillison.net/2026/Nov/23/glm-54/", "by": "Simon Willison", "read": "2026-11-29"}
  ],
  "review_by": "2027-01-31",
  "tags": ["loop-transformer", "glm", "z-ai", "architecture", "small-models", "inference"]
}
```

## What happened

**GLM-5.4.** Z.ai, an AI company, released on November 23, 2026 its first leading model built as a Loop
Transformer. A transformer is the usual design of today's language models: a stack of layers, each a step of
computation with its own weights (the numbers learned in training). In a standard transformer each layer runs once
for each token, a piece of a word. In a loop transformer, a group of layers that share the same weights runs several
times, and each pass refines the result the previous pass left. Z.ai's account gives the construction:

- GLM-5.4 loops 28 layers of its base model, which has 750 billion parameters (weights), for two passes. The loop was
  added to a base model that was already trained, by training it further.
- A gate for each token and each pass decides how much of that pass is written back into the result. After training, the first pass writes
  back cautiously and the second writes back in full.
- The second pass reuses the first pass's key-value cache, the record a model keeps of the tokens it has read, and
  adds a sliding window of its own, a record of only the latest tokens; so an extra pass costs one window of cache.
- The second pass reuses the choice the first pass made of which earlier tokens to look at (its sparse-attention
  indices).

Z.ai's own figures: the method was checked on models of 1, 4, 30 and 750 billion parameters; on the 30-billion model,
clear gains at the same number of parameters for about 10% more total training computation; answers 10 to 14% shorter
on most benchmarks, mostly because the model writes out shorter reasoning before it answers; up to 200 tokens a second
outside peak hours and 70 to 80 at peak. Z.ai also says the model tends toward very long reasoning. The model is
offered through Z.ai's coding plan and its chat service; Z.ai announces that it will publish the weights after
further safety work. Simon Willison, a programmer who writes about language models, confirmed access through the
coding plan's programming interface on the day of release, and noted a second looped model announced the same week by
another AI company.

**LoopRes.** A paper from the National University of Singapore and co-authors addresses the same step: turning a model
that is already trained into a looped one by fine-tuning, that is, by training it further on chosen examples. Each
looped layer reads directly the outputs of earlier loops, with a trainable marker that tells the loops apart and a
window limited to the latest loops. Across six trained models from three families and nine benchmarks, the authors
report that at twice the computation LoopRes improves Qwen3-1.7B-Base by 29.1% over plain supervised fine-tuning, with
gains holding for models up to 30 billion parameters.

## Why it matters to Softanza

Softanza runs small models on the user's own machine and chooses among them on the model court, its bench that tests
models side by side and weighs their answers against the memory and time they use. A looped model changes the
relation between those columns: the file and the memory it occupies stay those of the small model, and the time for
each token grows with the number of passes. For a machine with little memory and a task that can wait, that trade is
attractive. For a task that needs a first word in 55 ms, the subject of another Radar entry of this week, it goes the
other way. The court is where such a model gets its place.

What was checked in Softanza's library on November 29, by reading its main branch: the engine's code that produces
text runs each layer of a loaded model once per pass. A looped model in an open format is therefore first a question
of loading it, then a measurement.

## What we do

- Propose to the intelligence part of the library the measurement above, timed to the first looped model published
  with its weights.
- Look again by 2027-01-31.

## Sources

- Z.ai, [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://z.ai/blog/glm-5.4),
  November 23, 2026, read 2026-11-29 in a browser. Its figures are the vendor's own.
- Xuanlei Zhao and ten co-authors,
  [Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals](https://arxiv.org/abs/2611.31094),
  arXiv 2611.31094, read 2026-11-29 at its abstract and introduction. Its figures are the authors' own.
- Simon Willison, [his note on GLM-5.4](https://simonwillison.net/2026/Nov/23/glm-54/), November 23, 2026, read
  2026-11-29.
