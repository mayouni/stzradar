# ModelOS starts a GPU machine directly into serving AI models: a kernel written in Rust, without processes or a file system, that manages model weights, KV caches and experts; on one RTX 5090 it processes a batch 2.4 times as fast as llama.cpp, gives a first token 4.95 s after start and leaves 31.44 of 32 GB to models

```json
{
  "id": "2026-11-29-modelos-bare-metal-model-os",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "ModelOS starts a GPU machine directly into serving AI models: a kernel written in Rust, without processes or a file system, that manages model weights, KV caches and experts; on one RTX 5090 it processes a batch 2.4 times as fast as llama.cpp, gives a first token 4.95 s after start and leaves 31.44 of 32 GB to models",
  "kind": "release",
  "summary": "ModelOS (yunwei37/modelos on GitHub, MIT licence with GPL and third-party exceptions, opened 2026-10-31) is an operating system written in Rust whose one job is to run AI models and answer requests to them. Its kernel, the core of the operating system, runs at the processor's most privileged level (ring 0), drives the graphics card (GPU) itself, and answers requests over HTTP and SSE, the web's request and streaming formats. In place of the usual memory pages, processes, scheduler and files it has Objects (weights, KV caches, the expert parts of a model, recurrent state, GPU programs), placed across the card's memory (VRAM), the main memory (RAM) and disk, with one ledger, an account of what is stored, for each; Images, which a model activates by DMA, a transfer between devices that the processor does not copy; and Steps, fenced rounds of GPU work over a model's ready requests. The network card, TCP, HTTP, splitting text into tokens, scheduling and GPU launch run on one processor core. It takes its GPU routines unchanged from cuBLAS, Strata and SGLang. Measured in a virtual machine (KVM) that owns one RTX 5090 directly (VFIO): 128 requests at once to Qwen3-0.6B finish a round in 2.39 s against 5.79 s for llama.cpp, whose first token comes sooner (0.57 s against 1.15 s); a first token 4.95 s after the virtual machine starts against 54.6 s for SGLang and 24.5 s for a restore from a saved snapshot (CRIU); a parked model ready again in 1.19 s; 31.44 GiB free for models after start against at most 28.85 for vLLM; six models on one card completing 1,346 of 1,800 requests against 1,169 in fixed shares. On a single Qwen3-8B request llama.cpp is 1.13 times faster. Training is in development. The figures are the author's own, with job ids in the repository.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "When a machine's only job is serving models, the general features of an operating system cost memory and time: ModelOS leaves 31.44 of 32 GB to models and starts answering in 5 seconds by making weights, KV caches (work saved from text already read) and experts the objects its kernel manages. Read its published measures: it is faster on batches and on starting, and slower than llama.cpp on a single request.",
    "maintainer": "Harobanda, Softanza's operating system, declares the machine an application runs on, and Softanza places its models across devices and memory. ModelOS makes the model the unit its kernel manages: weights, caches and experts as objects in one budget across VRAM, RAM and disk, idle models moved to RAM, and models woken in the order of the deadlines of waiting requests. Each claim comes with a job id, the form Softanza's own measures use.",
    "learner": "An operating system usually manages programs and files. ModelOS manages AI models instead: the computer starts, and the first thing it does is serve a model, with almost all of the graphics card's memory left for it."
  },
  "areas": ["harobanda", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost", "sovereignty"],
  "actions": [
    {"area": "harobanda", "do": "take ModelOS's mapping as a design reference for a Harobanda machine whose job is serving models: weights, KV caches and experts as kernel objects with one ledger for each level of memory, models activated as images by DMA, rounds of GPU work as the unit of scheduling; and measure, for Harobanda's model image on this machine's GPU, the memory left to models after start and the time from start to the first token, beside ModelOS's published figures", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}},
    {"area": "stzlib.intelligence", "do": "compare the open steps of the model placement plane, the part of Softanza's library that decides where each model is held, with ModelOS's one budget for all models on a machine: an equal minimum of VRAM and RAM per model, the rest lent by demand, idle models moved to RAM, and models woken in the order of the deadlines of waiting requests; record which of these the placement plane already measures", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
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

The developer publishing as yunwei37, of the eunomia-bpf group, opened ModelOS on GitHub on October 31, 2026, under the
MIT licence with GPL and third-party exceptions; it was updated on November 29. It is an operating system written in
the language Rust for one job: start a machine that has a graphics card (GPU) and serve AI models, that is, run them
and answer the requests sent to them.

A usual operating system, such as Linux or Windows, runs many programs (processes), gives each its own memory in pages,
shares the processor between them with a scheduler, and keeps data in files. ModelOS replaces each of these:

- **No processes, no user space, no file system.** One kernel, the core of the operating system, runs at the
  processor's most privileged level (ring 0), drives the GPU itself, and answers requests over HTTP and SSE, the web's
  formats for requests and for streamed answers. Receiving from the network card, the network protocol TCP, reading
  HTTP requests, splitting text into tokens (pieces of words), scheduling and starting GPU work all run on one
  processor core.
- **Each abstraction of an operating system replaced by one for models.** Pages become Objects (weights, KV caches,
  experts, recurrent state, GPU programs), placed across the card's memory (VRAM), the main memory (RAM) and disk, with
  one ledger, an account of what is stored, for each. Weights are the numbers a model learned; a KV cache holds work
  saved from text already read; experts are the parts of some models of which only a few are used for each token.
  Processes become Images, activated by DMA (direct memory access, a transfer between devices that the processor does
  not copy), and Instances, parked, that is, set aside, between uses. The scheduler becomes Steps: one fenced round of
  GPU work, finished before the next starts, over a model's ready requests. Files and the page cache become objects
  moved by DMA from disk to RAM to VRAM.
- **One budget for the machine.** Each model holds an equal minimum of VRAM and RAM, the rest is lent by demand, idle
  models are moved to RAM, and models are woken in the order of the deadlines of the requests waiting for them.
- **GPU routines taken as they are** from cuBLAS, Strata and SGLang, existing libraries of routines for graphics cards;
  the NOTICE file records that the vendors' compiled files keep their own terms.
- **Models.** Qwen3-0.6B and 8B in BF16 (16-bit numbers), Qwen3Guard 0.6B and 8B, Qwen3.8-27B in NVFP4 (4-bit
  numbers) with a draft head, a small part that guesses next tokens ahead for the model to confirm, and
  Qwen3.8-Flash-Next with its experts in RAM.

The author's measures, on one RTX 5090 card (32 GB) in a KVM virtual machine that owns the card directly through VFIO,
each with a job id in the repository's results index, `results/index.jsonl`. llama.cpp, SGLang and vLLM are common
programs for serving models; CRIU restores a program from a saved snapshot. A first token is the first piece of the
answer; a parked model is one set aside in RAM.

| measure | ModelOS | compared with |
|---|---|---|
| a round of 128 Qwen3-0.6B requests | 2.39 s | llama.cpp 5.79 s |
| first token of that round | 1.15 s | llama.cpp 0.57 s |
| first token after the virtual machine starts, Qwen3-0.6B | 4.95 s | SGLang 54.6 s, CRIU restore 24.5 s |
| first token after the virtual machine starts, Qwen3.8-27B | 8.0 s | llama.cpp 31.5 s |
| a parked model ready again | 1.19 s | vLLM sleep mode 1.55 to 1.69 s |
| memory free for models after start | 31.44 GiB | vLLM at most 28.85 GiB |
| six models at 0.5 requests per second each | 1,346 of 1,800 done | 1,169 in fixed equal shares |
| one Qwen3-8B request | 87.0 tokens per second | llama.cpp 98.5 |

A 27B model serves a request of 48,064 tokens on the one card, its first token at 22.7 s and 15.7 ms per token after;
SGLang on the same card accepts up to 15,760 tokens. For training, the objects are in place, and its forward and
backward steps (computing an answer, then the corrections to the weights) are in development.

## Why it matters to Softanza

Harobanda, Softanza's operating system, declares the machine an application runs on, and Softanza places its models
across devices and levels of memory. ModelOS carries that idea into the kernel: the model, its caches and its experts
are what the operating system manages, under one budget for the machine. It gives Harobanda a worked mapping from each
usual abstraction of an operating system to one for models, and it gives the placement plane, the part of Softanza's
library that decides where each model is held, a policy to compare with its own: a minimum per model, lending by
demand, moving idle models to RAM, waking by deadline. Its measures carry job ids, and its single-request figure, where
it is slower, is printed beside the figures where it is faster.

## What we do

- Send to Harobanda: ModelOS's mapping as a design reference for a machine that serves models, and two measures for
  Harobanda's own model image: memory left to models after start, and the time from start to the first token.
- Send to the intelligence part of the library: compare the open steps of the placement plane with ModelOS's one
  budget for all models.
- Look again by 2027-02-28.

## Sources

- yunwei37, [ModelOS](https://github.com/yunwei37/modelos): its README, NOTICE, file list and recent commits, read
  2026-11-29 through GitHub's API. All figures are the author's own.
