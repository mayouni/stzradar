# Magnitude: an open inference engine that streams a sparse model's experts from SSD to RAM to GPU, so models larger than memory run locally

```json
{
  "id": "2026-12-03-magnitude-expert-streaming",
  "date": "2026-12-03",
  "title": "Magnitude: an open inference engine that streams a sparse model's experts from SSD to RAM to GPU, so models larger than memory run locally",
  "kind": "release",
  "summary": "Magnitude is an open-source inference engine, in Rust under Apache 2.0, that runs mixture-of-experts models larger than a machine's memory. Only a few experts work on each token, so it keeps the shared layers and the most used experts in GPU memory, the next tier in system RAM and the rest on the SSD, predicts which experts the next tokens need and fetches them ahead, reads the disk directly instead of through the operating system's swap, and tunes its kernels per model on the user's own chip. Its benchmarks (v0.3.7) run Qwen 3.8 Flash Next, 180 billion parameters with 6 billion active per token, quantized to 2 bits (66 GB), at 56 tokens per second on a 48 GB Mac mini M5 Pro and 17 on an RTX 3060 with 12 GB and 32 GB of RAM. It runs on Apple Silicon, NVIDIA, AMD, Intel or a processor alone, and serves coding agents through an OpenAI-compatible interface.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza's engine loads a model file whole into memory and runs dense small models on the laptop's GPU and processor. Magnitude shows the other road for sparse models: tiered residency of experts across GPU, RAM and SSD, with prediction and prefetch, so a model several times larger than memory runs at usable speed. Its RTX 3060 figures, the hardware closest to Softanza's laptop, give a first expectation.",
    "learner": "A mixture-of-experts model is split into many small parts called experts, and each token uses only a few of them. The rest can wait on the disk until they are needed, if the engine predicts which ones come next and loads them in time."
  },
  "areas": ["softanza"],
  "domains": ["models", "devices"],
  "concerns": ["sovereignty", "cost", "speed"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh tiered residency for sparse models in the engine: experts ranked by reuse, the hot ones in GPU memory, the next in RAM, the rest read from the SSD with prediction and prefetch; measure first what share of a mixture-of-experts model's experts a day of Softanza's own tasks touches, on a small sparse model the engine can load", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Magnitude: run powerful open models on the hardware you already own", "url": "https://github.com/magnitudedev/magnitude", "by": "Magnitude", "read": "2026-12-03"},
    {"title": "Magnitude benchmarks", "url": "https://magnitude.dev/benchmarks", "by": "Magnitude", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["inference", "mixture-of-experts", "local-ai", "ssd-streaming", "quantization"]
}
```

## What happened

Magnitude is an open-source inference engine, written in Rust under the Apache 2.0 licence, for running open models
larger than a machine's memory on ordinary computers. A LinkedIn post shared it as a 180-billion-parameter model
running at 56 tokens per second on a 48 GB Mac mini.

**How it works.** Most large open models are now sparse mixtures of experts: they are split into hundreds of small
parts called experts, and only about 5% of them work on any one token. Magnitude places the model in three tiers:

| tier | what it holds |
|---|---|
| GPU memory | the shared layers and the experts used most |
| system RAM | the next most used experts |
| SSD | everything else |

On each token it predicts which experts come next and fetches them up the tiers before the GPU asks; it ranks experts
by reuse, reads the SSD directly instead of through the operating system's swap, reads each cold expert once per layer
during the prompt, and tunes its kernels for each model on the user's own chip. It pairs each model with a draft model
that proposes tokens ahead.

**What the benchmark page shows** for the model in the post, Qwen 3.8 Flash Next: 180 billion parameters, 6 billion
active per token, quantized to 2 bits, 66 GB on disk.

| hardware | output speed |
|---|---|
| Mac mini M5 Pro, 48 GB | 56 tokens per second |
| RTX 3090, 24 GB, with 64 GB RAM | 54 tokens per second |
| RTX 3060, 12 GB, with 32 GB RAM | 17 tokens per second |
| Mac mini M2 Pro, 32 GB | 13 tokens per second |

It runs on Apple Silicon, NVIDIA, AMD, Intel or a processor alone, and connects to coding agents through an
OpenAI-compatible interface.

## Why it matters to Softanza

Softanza runs its models locally, on the user's own machine, and its engine loads each model file whole into memory.
That suits the small dense models it runs today. Magnitude shows how a sparse model several times larger than memory
runs at usable speed: experts kept by how often they are used, the rest read from the SSD, and the next ones fetched
before they are needed. Its RTX 3060 figures, the closest hardware to Softanza's laptop, give a first expectation.

The first measurement is Softanza's own: how many of a sparse model's experts a day of Softanza's tasks actually
touches. If the working set is small, tiered residency lets a much larger model run on the same machine.

## What we do

- Send to the intelligence part of Softanza's library: weigh tiered residency of experts across GPU, RAM and SSD, and
  first measure the share of experts Softanza's own tasks touch, on a small sparse model the engine loads.
- Look again by 2027-03-01.

## Sources

- Magnitude, [repository and README](https://github.com/magnitudedev/magnitude), Apache 2.0, read on 2026-12-03.
- Magnitude, [benchmarks](https://magnitude.dev/benchmarks), v0.3.7 and v0.3.12 figures.
