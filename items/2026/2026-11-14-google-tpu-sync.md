# Google's TPU Sync moves what a model has already read between the chip, the host's memory, disk and network; Softanza manages its small models and their saved readings within one memory budget

```json
{
  "id": "2026-11-14-google-tpu-sync",
  "date": "2026-11-14",
  "updated": "2026-11-30",
  "title": "Google's TPU Sync moves what a model has already read between the chip, the host's memory, disk and network; Softanza manages its small models and their saved readings within one memory budget",
  "kind": "release",
  "summary": "On November 9, 2026 Google Cloud announced TPU Sync, an open-source C++ library, usable from the PyTorch and JAX libraries, for Google's TPU chips, which run AI models. It treats four kinds of storage as one ladder from fast to slow: the chip's own memory, the host computer's pinned memory (memory reserved for direct transfers), shared storage and the data-centre network. It moves through them a model's key-value cache, what the model keeps of the text it has already read, and the model's weights. Data keeps the chip's own layout at every level and moves by direct memory access while the chip computes. In Google's lab test of July 2026 on TPU v7x, serving Qwen3 235B with the reading of the prompt (prefill) and the writing of the answer (decode) on separate machines, the median transfer of the cache fell from several seconds to about 230 ms, and the time to the first word of the answer fell by 60% on average. With prefix caching, the reuse of a prompt's shared beginning, on contexts of 64K tokens it reports up to 90% lower time to first token.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "What a model has already read has value. Stored in the layout the engine computes on, it can leave fast memory and come back without conversion. Keep it by a hash of the text it stands for (a short fingerprint of that text), and remove first the entry used longest ago.",
    "maintainer": "Softanza's decoder, the part of its engine that writes a model's text, already keeps a prompt it has read in memory and on disk, under a hash of the model's file. With several small models on one machine it adds one more level: one memory budget for the models' weights and their saved prompts, with a measured time to bring each back."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "measure, for each model of the support-desk set, the time from disk to first token with a cold file (read from disk), a file already in the system's cache and a restored prefix cache (a saved reading of a prompt's beginning), and the memory each holds when ready; then give the engine one memory budget across loaded models and their prefix caches, moving the one used longest ago back to disk, and report how many models stay ready within the budget", "state": "done", "dates": { "proposed": "2026-11-14", "routed": "2026-11-14", "done": "2026-11-14" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "Introducing TPU Sync: Fast KV cache and weight transfer for inference and RL on TPU", "url": "https://cloud.google.com/blog/topics/ai-infrastructure/introducing-tpu-sync-fast-kv-cache-and-weight-transfer-on-tpu", "by": "Fenghui Zhang, Weiren Yu (Google Cloud)", "read": "2026-11-14" }
  ],
  "review_by": "2027-02-14",
  "tags": ["google", "tpu", "kv-cache", "prefix-cache", "memory-hierarchy", "inference"]
}
```

## What happened

Google Cloud announced TPU Sync on November 9, 2026. TPUs are Google's own chips for running AI models. TPU Sync is a
C++ library, published as open source with Python packages for PyTorch and JAX, two common libraries for building and
running models. It moves a model's working data on TPUs. That data is of two kinds. The first is the key-value cache,
what a model keeps of the text it has already read, so that it does not read it again. The second is the model's
weights, the numbers learned in training, which change during reinforcement learning, a way of training a model by
scoring its attempts. The library connects to vLLM and SGLang, two programs that serve models to many users, through
their TPU versions, and to llm-d on Google's Kubernetes service, a system that runs programs across many machines.

Its idea is one ladder of storage with four levels: the chip's own memory, the host computer's pinned memory (memory
set aside for direct transfers), shared storage, and the network between host computers. Data keeps the chip's own
physical layout at every level. So it arrives ready to compute on, with no serialisation (rewriting into a format for
storage) and no conversion. Transfers go by direct memory access, in which the hardware copies data without the
processor's help, while the chip keeps computing. They are paced so that the chip's own work finishes on time, at up
to 223 GB per second per host. A global store finds the saved blocks of a prompt's beginning (its prefix) by a hash of
that text, a short fingerprint of it. It removes the blocks used longest ago first, and moves blocks down from one
level to the next. The storage level and the reinforcement-learning part are marked experimental.

The figures come from Google's lab test of July 2026 on TPU v7x. Serving Qwen3 235B, a model of 235 billion weights,
the reading of the prompt and the writing of the answer ran on separate machines. The median transfer of the cache
went from several seconds to about 230 ms. Time to first token, the wait before the first piece of the answer
appears, fell by 60% on average. Throughput, the work done per second, rose by 30 to 70% under sudden rises in
traffic. With a 480-billion-parameter model the fall in time to first token was 90%. With prefix caching, reusing
the saved reading of a shared prompt beginning, on contexts of 64K tokens, it reports up to 90% lower time to first
token and over 50% more throughput. All figures are Google's.

## Why it matters to Softanza

Softanza's decoder, the part of its engine that writes a model's text, keeps the same kind of data on a single
machine. It keeps the prompt a model has read, and reuses the part a new prompt shares with it. It also saves that
reading to disk under the hash of the model's file. On its support-desk set this turned six answers from 29.9 seconds
into 4.0, and brought a system prompt, the fixed instruction given before every question, back from disk in 113 ms.

TPU Sync deals with the next question, beyond a single cache. When several models and many saved prompts share one
memory, the question becomes which of them stays ready, which waits on disk, and how long each takes to come back.
Google's answer has three parts: a store keyed by hash, removal of what was used longest ago, and moving data down
between levels. Softanza runs several small models on one machine, each chosen for its task. The same three parts
decide how many of them can be ready at once. A model's weights are a file the system can map into memory; a saved
prompt is a file the decoder can restore; and one budget over both makes the choice explicit and measurable.

## What we do

- Send to the intelligence part of Softanza's library a measurement of the time and memory each model needs to be
  ready, and one memory budget across loaded models and their saved prompts.
- Look again by 2027-02-14.

## Sources

- Fenghui Zhang and Weiren Yu, Google Cloud,
  [Introducing TPU Sync: Fast KV cache and weight transfer for inference and RL on TPU](https://cloud.google.com/blog/topics/ai-infrastructure/introducing-tpu-sync-fast-kv-cache-and-weight-transfer-on-tpu),
  November 9, 2026, read 2026-11-14. Figures are Google's own, from a lab test.

## Corrections

- 2026-11-14: both parts are built and measured in Softanza's engine. Twelve model files of the support-desk set were
  measured from disk to first token. Ready memory is the file's size plus 5 to 92 MB, peak memory 1.2 to 2.1 times
  that, and a saved prefix is read back in 12 to 600 ms. The engine now holds up to 32 models in named places (slots)
  under one budget in bytes, and moves the one used longest ago back to its file. A request for a model already held
  selects it in 0 ms, with a first token in about 75 ms; a model read back from its file takes 1.1 to 2.7 s. When some
  models were requested much more often than others, 22 of 29 requests found their model in memory with a 4 GB budget,
  and 22 of 30 with 8 GB. A strict rotation over a set of models larger than the budget found none in memory.
