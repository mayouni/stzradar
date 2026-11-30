# NVIDIA Snapshot saves a GPU model server once it is fully started and restores it in seconds; Softanza saves the part that costs it time, a prompt the model has already read

```json
{
  "id": "2026-11-11-nvidia-snapshot",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA Snapshot saves a GPU model server once it is fully started and restores it in seconds; Softanza saves the part that costs it time, a prompt the model has already read",
  "kind": "release",
  "summary": "On November 8, 2026 NVIDIA released Snapshot v0.3.0, open-source software (Apache 2.0 licence) for Kubernetes, a system that runs programs across many servers. Snapshot saves a fully started GPU inference pod, a group of programs that serves a model, with its CPU and GPU memory together, and restores it on another server instead of starting it again. It combines CRIU, a tool that saves a running Linux process, with NVIDIA's cuda-checkpoint, which saves the state of the GPU. It works with vLLM, SGLang and TensorRT-LLM, programs that serve models. On NVIDIA's own tests with B200 GPUs, restoring was 8.1 to 35.9 times faster than a cold start, a start from nothing, across 22 configurations: for example 4.7 seconds against 104 seconds for Qwen3-0.6B on vLLM.",
  "stance": "correct",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Restoring a ready process is faster than building it again. For a small model on the user's own computer, the ready state worth keeping is the prompt the model has already read, which can be saved and reloaded.",
    "maintainer": "Softanza loads a small model in 0.2 to 1.3 seconds, so its cost is reading long fixed prompts. It measures saving the KV cache, the work the model keeps from a prompt it has read, and restoring it, against reading the prompt again."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "agents"],
  "concerns": ["speed", "cost"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "save to disk the KV cache of a fixed prompt the model has read (system instructions, examples, a document), keyed by the model's sha256 fingerprint and the prompt's tokens, and restore it instead of reading the prompt again; measure the restore time against the recorded CPU reading speed of 38.5 tokens per second, and check that the probabilities of the next token are identical", "state": "done", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11", "done": "2026-11-11" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "ai-dynamo/snapshot (README)", "url": "https://github.com/ai-dynamo/snapshot", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "Snapshot v0.3.0 release notes", "url": "https://github.com/ai-dynamo/snapshot/releases", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "Snapshot performance", "url": "https://github.com/ai-dynamo/snapshot/blob/main/docs/overview/performance.md", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "NVIDIA Dynamo Snapshot: Fast Startup for Inference Workloads on Kubernetes", "url": "https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/", "by": "NVIDIA", "read": "2026-11-11" }
  ],
  "review_by": "2027-01-11",
  "tags": ["nvidia", "snapshot", "cold-start", "checkpoint", "kv-cache", "inference"]
}
```

## What happened

NVIDIA published Snapshot as a project of its own, `ai-dynamo/snapshot`, under Apache 2.0. Version 0.3.0 is dated
November 8, 2026, and NVIDIA's product team announced it publicly on November 10. Snapshot works on Kubernetes, a
system that runs programs across many servers, where a pod is a group of programs run together. It saves a GPU pod
once the pod is fully started: the model's weights are in GPU memory, CUDA (NVIDIA's system for programming its GPUs)
is set up, the kernels (small GPU routines) are compiled and tuned, and the graphs (recorded sequences of GPU work) are
captured. It restores that state on any server with the same GPU and driver, so the process resumes where it was
paused. CRIU saves the tree of processes, NVIDIA's cuda-checkpoint saves the GPU state, and a Kubernetes operator, a
program that manages others, drives both through a helper with high privileges on each server (node). Snapshots are
kept on shared storage or, since v0.3.0, in a storage service compatible with Amazon's S3.

A program makes itself ready for Snapshot by a small agreement: it releases its KV cache (the work it keeps from text
already read), signals that it is safe to save, and waits for the restore to finish before it reconnects to the
network and its clients. vLLM has added that agreement as its own save and restore endpoints, and TensorRT-LLM has
added the memory management it relies on. NVIDIA tested 22 configurations of vLLM, SGLang and TensorRT-LLM on one to
eight B200 GPUs: restoring was 8.1 to 35.9 times faster than a cold start, from 4.7 seconds against 104 for
Qwen3-0.6B on vLLM to about 29 seconds against 394 for GLM-5.3 on eight GPUs. The figures are NVIDIA's own, on its
hardware and storage. The project lists Linux on x86_64 or arm64, NVIDIA GPUs and one server per workload.

## Why it matters to Softanza

Snapshot answers a cost that Softanza's design avoids. Most of the 104 seconds a GPU model server spends starting
Qwen3-0.6B goes to compiling kernels, tuning them and capturing graphs. Softanza runs its small models through its own
decoder, the part of its engine that runs a model, on a CPU build of ggml, a library for the arithmetic of AI models,
without a compilation step; switching from one model to another takes 0.2 to 1.3 seconds as measured. Snapshot itself
is a tool for Kubernetes and data centres, and Softanza applications run on the user's own machine.

The idea still applies: keep the ready state that took time to build, and restore it instead of building it again.
For Softanza, the ready state that costs time is a prompt the model has read. On the laptop Softanza is built on,
Qwen2.5-Coder-1.5B reads a prompt (prefills) at 38.5 tokens per second on the CPU. A fixed instruction of 1,000 tokens
therefore costs about 26 seconds every time a flow starts, while its KV cache is tens of megabytes that a disk returns
in a fraction of a second. The engine already keeps the KV cache between the turns of one conversation. Saving it to
disk for a fixed prompt beginning, keyed by the model and the exact tokens, carries the same saving across runs,
agents and restarts. It pairs with the shared reading of one input proposed from LFM3's decision models: read once,
answer many times.

The stance is to correct, which here means to adapt: take Snapshot's principle at Softanza's size, where the ready
state is a prompt and not a process, and measure it.

## What we do

- Propose to the intelligence part of Softanza's library, the part that runs AI models, a prompt KV cache saved and
  restored, measured against reading the prompt again, with identical next-token probabilities as the check.
- Look again by 2027-01-11.

## Sources

- NVIDIA, [ai-dynamo/snapshot](https://github.com/ai-dynamo/snapshot), its
  [v0.3.0 release notes](https://github.com/ai-dynamo/snapshot/releases) and its
  [performance page](https://github.com/ai-dynamo/snapshot/blob/main/docs/overview/performance.md), read 2026-11-11.
- NVIDIA, [NVIDIA Dynamo Snapshot: Fast Startup for Inference Workloads on Kubernetes](https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/),
  May 27, 2026, read 2026-11-11.

## Corrections

- 2026-11-12: the proposals are sent to the parts of Softanza that build them; the facts are unchanged.
- 2026-11-12: the proposal was built and measured on 2026-11-11. Softanza keeps a prompt the model has read in memory
  and on disk, with logits (the scores for each possible next token) equal to the bit. Six tickets behind a 113-token
  system turn, the fixed instructions given before the conversation, were answered in 4.0 s instead of 29.9 s on
  Nemotron 3.5 Bolt E4B, and the turn restored from disk in 113 ms instead of about 4.3 s of reading.
