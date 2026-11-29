# ModelOS boots a GPU machine straight into serving models: a Rust kernel with no processes or file system, whose objects are weights, KV caches and experts, measured on one RTX 5090 at 2.4 times llama.cpp's batch throughput, a first token 4.95 s after boot and 31.44 of 32 GB left to models

```json
{
  "id": "2026-11-29-modelos-bare-metal-model-os",
  "date": "2026-11-29",
  "title": "ModelOS boots a GPU machine straight into serving models: a Rust kernel with no processes or file system, whose objects are weights, KV caches and experts, measured on one RTX 5090 at 2.4 times llama.cpp's batch throughput, a first token 4.95 s after boot and 31.44 of 32 GB left to models",
  "kind": "release",
  "summary": "ModelOS (yunwei37/modelos, MIT with GPL and third-party exceptions, opened 2026-10-31) is an operating system in Rust that runs one kernel in ring 0, drives the GPU itself, and serves models over HTTP and SSE. In place of pages, processes, a scheduler and files it has Objects (weights, KV, experts, recurrent state, GPU programs) placed across VRAM, RAM and disk in one ledger per tier, Images that a model activates by DMA, and Steps, fenced rounds of GPU work over a model's ready requests; the NIC, TCP, HTTP, tokenizer, scheduling and GPU launch run on one core. It takes its GPU kernels unchanged from cuBLAS, Strata and SGLang. Measured in a KVM guest that owns one RTX 5090 through VFIO: 128 concurrent Qwen3-0.6B requests finish a round in 2.39 s against 5.79 s for llama.cpp, whose first token comes sooner (0.57 s against 1.15 s); a first token 4.95 s after the guest starts against 54.6 s for SGLang and 24.5 s for a CRIU restore; a parked model ready again in 1.19 s; 31.44 GiB free for models after boot against at most 28.85 for vLLM; six models on one card completing 1,346 of 1,800 requests against 1,169 in fixed shares. On a single Qwen3-8B request llama.cpp is 1.13 times faster. Training is in development. The figures are the author's own, with job ids in the repository.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "When a machine's only job is serving models, the operating system's own abstractions cost memory and time: ModelOS leaves 31.44 of 32 GB to models and starts answering in 5 seconds by making weights, KV caches and experts the objects the kernel manages. Read its receipts: it wins on batches and cold starts, and loses to llama.cpp on a single request.",
    "maintainer": "Harobanda is an operating system that declares the machine an application runs on, and Softanza places its models across devices and memory. ModelOS makes the model the kernel's unit: weights, caches and experts as objects in one budget across VRAM, RAM and disk, idle models parked to RAM, wakes ordered by the deadlines of waiting requests. Each claim comes with a job id, the form Softanza's own measures use.",
    "learner": "An operating system usually manages programs and files. ModelOS manages AI models instead: the computer starts, and the first thing it does is serve a model, with almost all of the graphics card's memory left for it."
  },
  "areas": ["harobanda", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost", "sovereignty"],
  "actions": [
    {"area": "harobanda", "do": "take ModelOS's mapping as a design reference for a Harobanda machine whose job is serving models: weights, KV caches and experts as kernel objects in one ledger per memory tier, models activated as images by DMA, rounds of GPU work as the scheduling unit; and measure, for Harobanda's model image on this machine's GPU, the memory left to models after boot and the time from boot to the first token, beside ModelOS's published figures", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}},
    {"area": "stzlib.intelligence", "do": "compare the model placement plane's open rungs with ModelOS's one budget for all models on a machine: an equal floor of VRAM and RAM per model, the rest lent by demand, idle models parked to RAM, and wakes ordered by the deadlines of waiting requests; record which of these the placement plane already measures", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "yunwei37/modelos", "url": "https://github.com/yunwei37/modelos", "by": "yunwei37 (eunomia-bpf)", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["operating-systems", "bare-metal", "gpu", "inference", "rust", "kv-cache", "cold-start", "multi-model"]
}
```

## What happened

The developer publishing as yunwei37, of eunomia-bpf, opened ModelOS on GitHub on October 31, 2026, under the MIT
licence with GPL and third-party exceptions; it was updated on November 29. It is an operating system written in Rust
for one job: boot a GPU machine and serve models.

- **No processes, no user space, no file system.** One kernel in ring 0 drives the GPU itself and answers HTTP and
  SSE requests. The network card, TCP, HTTP parsing, tokenization, scheduling and the GPU launch run on one core.
- **Each OS abstraction replaced by one for models.** Pages become Objects (weights, KV caches, experts, recurrent
  state, GPU programs) in one ledger per tier, placed across VRAM, RAM and disk. Processes become Images, activated by
  DMA, and Instances, parked between uses. The scheduler becomes Steps: one fenced round of GPU work over a model's
  ready requests. Files and the page cache become objects moved by DMA from disk to RAM to VRAM.
- **One budget for the machine.** Each model holds an equal floor of VRAM and RAM, the rest is lent by demand, idle
  models park to RAM, and wakes follow the deadlines of the requests waiting for them.
- **GPU kernels taken as they are** from cuBLAS, Strata and SGLang; the NOTICE file records that vendor binaries keep
  their own terms.
- **Models.** Qwen3-0.6B and 8B in BF16, Qwen3Guard 0.6B and 8B, Qwen3.8-27B in NVFP4 with a draft head, and
  Qwen3.8-Flash-Next with its experts in RAM.

The author's measures, on one RTX 5090 (32 GB) in a KVM guest that owns the card through VFIO, each with a job id in
`results/index.jsonl`:

| measure | ModelOS | compared with |
|---|---|---|
| a round of 128 Qwen3-0.6B requests | 2.39 s | llama.cpp 5.79 s |
| first token of that round | 1.15 s | llama.cpp 0.57 s |
| first token after the guest starts, Qwen3-0.6B | 4.95 s | SGLang 54.6 s, CRIU restore 24.5 s |
| first token after the guest starts, Qwen3.8-27B | 8.0 s | llama.cpp 31.5 s |
| a parked model ready again | 1.19 s | vLLM sleep mode 1.55 to 1.69 s |
| memory free for models after boot | 31.44 GiB | vLLM at most 28.85 GiB |
| six models at 0.5 requests per second each | 1,346 of 1,800 done | 1,169 in fixed equal shares |
| one Qwen3-8B request | 87.0 tokens per second | llama.cpp 98.5 |

A 27B model serves a 48,064-token request on the one card, its first token at 22.7 s and 15.7 ms per token after;
SGLang on the same card accepts up to 15,760 tokens. Training has its objects in place, and its forward and backward
steps are in development.

## Why it matters to Softanza

Harobanda is an operating system that declares the machine an application runs on, and Softanza places its models
across devices and tiers of memory. ModelOS carries that idea to the kernel: the model, its caches and its experts are
what the operating system manages, under one budget for the machine. It gives Harobanda a worked mapping from each
classic abstraction to a model one, and gives the placement plane a policy to compare with its own: floors per model,
lending by demand, parking to RAM, wakes by deadline. Its receipts carry job ids, and its single-request figure is
printed beside its wins.

## What we do

- Route to Harobanda: ModelOS's mapping as a design reference for a model-serving machine, and two measures for
  Harobanda's own model image: memory left to models after boot, and boot to first token.
- Route to the intelligence plane: compare the placement plane's open rungs with ModelOS's one budget for all models.
- Look again by 2027-02-28.

## Sources

- yunwei37, [ModelOS](https://github.com/yunwei37/modelos): its README, NOTICE, file list and recent commits, read
  2026-11-29 through GitHub's API. All figures are the author's own.
