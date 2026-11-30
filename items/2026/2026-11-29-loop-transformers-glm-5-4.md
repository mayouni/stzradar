# Loop transformers reach a flagship: GLM-5.4 runs 28 shared layers twice, and a paper turns pretrained small models into loops; Softanza measures a looped model when its weights open

```json
{
  "id": "2026-11-29-loop-transformers-glm-5-4",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Loop transformers reach a flagship: GLM-5.4 runs 28 shared layers twice, and a paper turns pretrained small models into loops; Softanza measures a looped model when its weights open",
  "kind": "release",
  "summary": "On November 23, 2026 Z.ai released GLM-5.4, its first flagship built as a Loop Transformer: 28 layers of its 750B base model run for two iterations with shared weights, adapted from the pretrained base by continued training. Z.ai states that on a 30B model the looped version gains at equal parameter count for about 10% more training compute, that answers on most benchmarks come out 10 to 14% shorter, and that the service gives 70 to 80 tokens a second at peak load; open weights are announced for a later date. The same week a paper (arXiv 2611.31094) presents LoopRes, which lets each looped layer attend to the outputs of a window of earlier loops, and reports a 29.1% improvement over plain fine-tuning for Qwen3-1.7B-Base at twice the compute, across six pretrained models from three families.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "learner": "A looped model runs the same group of layers several times for each token. It thinks deeper with the same number of weights, and pays for it in time per token.",
    "maintainer": "A looped model has the file size of a small model and the step time of a deeper one, so the model court's two columns, memory and time, move apart. Softanza's engine runs each layer once per pass today; the measurement is due when a looped model ships open weights."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models"],
  "concerns": ["speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "when a looped model is published with open weights in a format the engine loads, measure it on the model court against an unlooped model of the same file size: answers kept, time per token, and memory for the cache of each pass", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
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

**GLM-5.4.** Z.ai released on November 23, 2026 its first flagship model built on a Loop Transformer. In a standard
transformer each layer runs once for each token. Here a group of layers with shared weights runs several times,
each pass refining the state the previous pass left. Z.ai's account gives the construction:

- GLM-5.4 loops 28 layers of its 750B base model for two iterations. The loop was added to an already pretrained
  base by continued training.
- A gate for each token and each pass decides how much of the pass is written back. After training, the first pass
  writes conservatively and the second writes in full.
- The second pass reuses the first pass's key-value cache and adds a sliding window of its own, so an extra loop
  costs one window of cache.
- The second pass reuses the sparse-attention indices the first pass chose.

Z.ai's own figures: validated at 1B, 4B, 30B and 750B; on the 30B model, clear gains at equal parameter count for
about 10% more total training compute; answers 10 to 14% shorter on most benchmarks, mostly from shorter chains of
thought; up to 200 tokens a second off-peak and 70 to 80 at peak. Z.ai also says the model tends toward very long
thinking. The model is served through Z.ai's coding plan and chat; open weights are announced for after safety
hardening. Simon Willison confirmed access through the coding plan's API on the day of release and noted a second
looped model announced the same week by another lab.

**LoopRes.** A paper from the National University of Singapore and co-authors addresses the same step, turning a
pretrained model into a looped one by fine-tuning. Each looped layer attends directly to the outputs of earlier
loops, with a trainable key that tells the loops apart and a window limited to the latest loops. Across six
pretrained models from three families and nine benchmarks, the authors report that at twice the compute LoopRes
improves Qwen3-1.7B-Base by 29.1% over supervised fine-tuning, with gains holding up to 30B.

## Why it matters to Softanza

Softanza runs small models on the user's own machine and chooses among them on a court that weighs answers against
memory and time. A looped model changes the relation between those columns: the file and the resident memory stay
those of the small model, and the time for each token grows with the number of passes. For a machine with little
memory and a patient task, that trade is attractive; for a first word in 55 ms, the week's other entry, it goes the
other way. The court is where such a model gets its place.

What was checked locally on November 29, read-only, on the library's main branch: the engine's generation code runs
each layer of a loaded model once per pass. A looped model in an open format is therefore first a loader question,
then a measurement.

## What we do

- Propose to the intelligence side the measurement above, timed to the first open looped weights.
- Look again by 2027-01-31.

## Sources

- Z.ai, [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://z.ai/blog/glm-5.4),
  November 23, 2026, read 2026-11-29 in a browser. Its figures are the vendor's own.
- Xuanlei Zhao and ten co-authors,
  [Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals](https://arxiv.org/abs/2611.31094),
  arXiv 2611.31094, read 2026-11-29 at its abstract and introduction. Its figures are the authors' own.
- Simon Willison, [his note on GLM-5.4](https://simonwillison.net/2026/Nov/23/glm-54/), November 23, 2026, read
  2026-11-29.
