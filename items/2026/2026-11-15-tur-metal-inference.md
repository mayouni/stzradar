# Tur serves eight requests from one small model at six times the speed of one by reading the model's weights once per step; Softanza measures the same rule on its own decoder

```json
{
  "id": "2026-11-15-tur-metal-inference",
  "date": "2026-11-15",
  "updated": "2026-11-30",
  "title": "Tur serves eight requests from one small model at six times the speed of one by reading the model's weights once per step; Softanza measures the same rule on its own decoder",
  "kind": "release",
  "summary": "Tur, by Danylo Kravchenko, is an inference engine, a program that runs trained models, written in Rust for Macs with Apple's own chips, under the Apache-2.0 licence. One program generates text, answers requests in the form OpenAI's service uses, transcribes speech with the Whisper model and quantizes models (stores their numbers with fewer bits). It runs on the Mac's graphics chip through Metal, Apple's way of programming it, and on the Candle framework. Its continuous batching puts every waiting request's next token (piece of a word) into one pass through the model, so the weights, the numbers the model learned, are read once for all of them: on an M3 Pro, Qwen3.5-0.8B at 8 bits writes 123 tokens per second for one text and 729 for eight, against llama.cpp's 113 and 456. It plans all memory before it loads a weight, keeps most experts (parts) of a mixture-of-experts model on the SSD behind a fixed cache, reuses the shared beginnings of prompts, and drafts tokens from the prompt's own text. Figures are the author's.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "For a small model, the time of one step that writes a token is mostly the time to read the model's weights from memory. Several texts written in the same step share that read, so the total speed grows with the number of texts while each one slows a little: Tur reports a gap between tokens of 17.4 ms for one text and 25.9 ms with eight.",
    "maintainer": "Softanza's decoder, the part of its engine that writes text with a model, holds several models in slots under one memory budget and writes one text at a time. Writing several independent texts with one model in one step is the next measure: total tokens per second at 1, 2, 4 and 8 texts on the processor, with each text identical to the one it gives when written alone."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "write several independent texts with one model in one step and measure the total tokens per second and the gap between tokens at 1, 2, 4 and 8 texts on the processor, each text identical to the one written alone; and measure drafting from the prompt's own text, which needs no second model, on a task that copies from its prompt", "state": "done", "dates": { "proposed": "2026-11-15", "routed": "2026-11-15", "done": "2026-11-23" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "Tur: local inference with a little muscle", "url": "https://danylokravchenko.github.io/tur/", "by": "Danylo Kravchenko", "read": "2026-11-15" },
    { "title": "Tur benchmarks", "url": "https://danylokravchenko.github.io/tur/benchmarks/", "by": "Danylo Kravchenko", "read": "2026-11-15" },
    { "title": "Tur design: scope", "url": "https://danylokravchenko.github.io/tur/docs/design/scope/", "by": "Danylo Kravchenko", "read": "2026-11-15" },
    { "title": "tur (repository)", "url": "https://github.com/danylokravchenko/tur", "by": "Danylo Kravchenko", "read": "2026-11-15" }
  ],
  "review_by": "2027-02-15",
  "tags": ["inference", "continuous-batching", "apple-silicon", "metal", "rust", "speculative-decoding", "prefix-cache"]
}
```

## What happened

Danylo Kravchenko publishes Tur, an inference engine (a program that runs trained models) for Macs with Apple's own
chips. It is written in the Rust programming language and published under the Apache-2.0 licence, which allows almost
any use. One program does four things: it generates text, answers requests in the same form as OpenAI's service, turns
speech into text with the Whisper model, and quantizes models, which means it stores their numbers with fewer bits so
they take less memory.

Tur runs on the Mac's graphics chip through Metal, Apple's system for programming it, on top of the Candle framework.
It adds a routine of its own (a kernel) only where the author measured it faster than Candle's. It runs the Qwen3.5,
3.6 and 3.8 families of models, Gemma 4 and gpt-oss.

A model writes text one token (a piece of a word) at a time. Each step reads the model's weights, the numbers it
learned. Tur's mechanisms, each with the author's own figure:

- **Continuous batching.** The next token of every waiting request, and pieces of new prompts, go through the model in
  one pass, without filler, so the weights are read once for all of them. On an M3 Pro with 36 GB, Qwen3.5-0.8B
  stored at 8 bits writes 123, 240, 420 and 729 tokens per second for 1, 2, 4 and 8 texts; llama.cpp, another
  inference engine, gives 113, 172, 320 and 456 on the same machine. On a 16 GB M1 serving eight clients, the median
  gap between tokens is 25.9 ms, against 17.4 ms for one.
- **Memory planned before loading.** A setup too large for the machine fails at startup, before a weight is read.
- **A cache for experts.** A mixture-of-experts model is split into many parts, called experts, and uses only a few
  for each token. Tur keeps most experts on the SSD (the computer's storage drive) and moves one into a fixed cache in
  memory when it is needed: 12.8 GiB of weights served on a 16 GB Mac, at 3.3 tokens per second for one request.
- **Reuse of shared prompt beginnings.** Eight users sharing a 1,500-token prompt get their first token in 0.56 s,
  against 9.46 s without reuse.
- **Drafting from the prompt.** Tur guesses the next tokens by copying from the prompt's own text, and the model
  checks each guess, so the output stays the same: 161.8 tokens per second against 52.8 on repetitive text.
- **Quantization quality, measured.** On prose the model was not trained on, the 8-bit version picks the same top
  token as the full-precision model 98.4% of the time, and plain 4-bit rounding 79.7%.

The author also publishes the cases where Tur is slower: two cases of reading a prompt 1 to 3% behind llama.cpp, a
case with sixteen clients on the 35B model at 25.7 tokens per second against llama.cpp's 81.4, and a lead over oMLX,
another engine for Macs, that ends at two texts. Tur serves one chat model per process, on Apple's chips only. The
repository shows 73 commits (recorded changes); the pages read name v0.3.0 in an install example.

## Why it matters to Softanza

Softanza's decoder, the part of its engine that writes text with a model, runs small models on the main processor. It
restores a prompt already read from disk, and it holds several models in named slots under one memory budget,
making room from a file's size before it reads the file. Its measured finding matches Tur's starting point: for a
small model, one step that writes a token is limited by reading the weights from memory.

Tur shows what follows. When reading the weights is the cost, several texts written in one step share it, and one
model serves several callers at close to the price of one. Softanza builds systems from many small models, each
serving several agents (programs in which a model acts through tools). For such a system, this decides whether the
agents wait in a queue or are served in one shared pass.

Softanza measured drafting with a second, smaller model and found it slower on the processor. Drafting from the
prompt's own text needs no second model, and it is worth its own measurement on tasks that copy from their prompt,
such as pulling facts out of a document.

## What we do

- Send to the part of Softanza that runs models: a measurement of several texts written in one step, and of drafting
  from the prompt's own text.
- Look again by 2027-02-15.

## Sources

- Danylo Kravchenko, [Tur](https://danylokravchenko.github.io/tur/), its
  [benchmarks](https://danylokravchenko.github.io/tur/benchmarks/), its
  [scope](https://danylokravchenko.github.io/tur/docs/design/scope/) and its
  [repository](https://github.com/danylokravchenko/tur), read 2026-11-15: these four pages. All figures are the
  author's own.

## Corrections

- 2026-11-23: measured and built in Softanza's engine. On the processor, a pass with several rows (one row per text)
  costs a small 8-bit model little more than a pass with one: for Qwen3 0.6B, 1.13 times at 2 rows, 1.47 at 4 and
  2.08 at 8, which gives about 3.8 times the tokens a second for eight texts. For the 4 GB Bolt model the pass is
  limited by arithmetic, about 1.4 times for eight. Drafting from the prompt's own text is built as an option: on 36
  held-out tickets (test texts kept apart from tuning) the texts are identical 36 of 36, and it runs 1.31 to 1.37
  times faster on Qwen3 0.6B and 1.13 times faster on Bolt.
