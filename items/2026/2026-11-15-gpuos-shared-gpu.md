# GPUOS runs background work on one GPU beside a model that must answer quickly, by making the background work pause at set points; Softanza learns the pause rule for its own GPU jobs

```json
{
  "id": "2026-11-15-gpuos-shared-gpu",
  "date": "2026-11-15",
  "updated": "2026-11-30",
  "title": "GPUOS runs background work on one GPU beside a model that must answer quickly, by making the background work pause at set points; Softanza learns the pause rule for its own GPU jobs",
  "kind": "paper",
  "summary": "GPUOS is a research prototype under the MIT licence from the Multi-V-VM group, described as a way to share a graphics card (GPU) without MIG or MPS, NVIDIA's two ways of sharing one. Its code keeps one GPU program (a persistent kernel) running with a queue of tasks, replaces operations while it runs through a table that points to them, and merges many tiny operations into one compiled batch. Its draft paper, pushed on November 12, 2026, builds on OpenInfer's 'The GPU Needs an Operating System' and describes tasks that can be restarted, admitted under leases (permissions to use part of the GPU) that can be taken back. On one RTX 5090, background work that yields, that is gives the card back, every 4 tiles (small blocks of work) slows a streaming foreground job by 0.62% in its slowest 1% of steps, against 23.68% when it never yields. The authors state that the measurements support selected mechanisms.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Background work on a GPU can run beside a job that must answer quickly when it is cut into short slices and checks, between slices, whether the foreground job wants the card. The size of the slice sets the cost: GPUOS measured 0.62% of extra time for the foreground with a short slice and 23.68% with no slicing.",
    "maintainer": "Softanza's engine gives the GPU one owner at a time across processes. Inside that owner, the same rule applies one level down: a background job sends its work in short slices and gives way to a foreground job between them, and the foreground's 99th-percentile time, the time that 99 of 100 steps stay under, is measured both ways."
  },
  "areas": ["softanza"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost"],
  "actions": [
    { "area": "stzlib.gpu", "do": "inside the process that holds the GPU, let a background job send its work in short slices and give way to a foreground job between them; measure the foreground's median and 99th-percentile step time alone, beside a background job that never gives way and beside one that does, with the background's own rate in each case; and measure the engine's fixed cost for each piece of work it sends to the card, which says when merging small operations into one piece pays", "state": "done", "dates": { "proposed": "2026-11-15", "routed": "2026-11-15", "done": "2026-11-16" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "GPUOS (repository at commit 9eb66b9)", "url": "https://github.com/Multi-V-VM/GPUOS", "by": "Multi-V-VM", "read": "2026-11-15" },
    { "title": "GPUOS: An Operating-System Architecture for Shared GPU Execution (working draft, source in the repository)", "url": "https://github.com/Multi-V-VM/GPUOS/tree/main/paper/osdi", "by": "Multi-V-VM", "read": "2026-11-15" }
  ],
  "review_by": "2027-02-15",
  "tags": ["gpu", "scheduling", "persistent-kernel", "cuda", "inference", "research-prototype"]
}
```

## What happened

The Multi-V-VM group publishes GPUOS on GitHub under the MIT licence, which allows almost any use, with the line
"Share your GPU without MIG or MPS". MIG and MPS are NVIDIA's two ways to share one graphics card (GPU) between
programs. The repository began in October 2025 and received a draft paper on November 11 and 12, 2026.

A kernel is a program that runs on the GPU. Normally a program on the main processor launches one kernel for each
operation, and each launch costs time. The code of GPUOS shows three mechanisms:

- **A persistent kernel.** One kernel stays running on the GPU and takes tasks from a queue. A small operation then
  costs one entry in the queue and saves a kernel launch.
- **Operations added while running.** Operations are compiled while the program runs and placed in a table of
  addresses on the GPU, so the running kernel can take on a new operation without stopping.
- **Tiny operations merged.** An extension for PyTorch, a widely used library for machine learning, collects many
  tiny operations that each work on single numbers and runs them as one compiled batch.

The draft paper, "GPUOS: An Operating-System Architecture for Shared GPU Execution", builds on OpenInfer's paper of
the same week and names it as its source. It describes work as tasks that can be restarted, admitted under leases,
permissions to use part of the GPU that the system can take back. The design has six layers, from safe points chosen
when the code is compiled to admission that looks at how much spare time the urgent work has. The paper separates
what is described from what is built.

In what follows, the foreground job is the urgent one, and the 99th percentile is the time that 99 of 100 of its steps
stay under, so it describes the slow steps. A tile is one small block of the background job's work; to yield is to
give the card back. The evidence is from one RTX 5090 card:

- A background job beside a streaming foreground job slows the foreground by 23.68% at the 99th percentile when it
  never yields, and by 0.62% when it yields every 4 tiles; the yielding job then runs at 6.5% of its speed alone. A
  yield every 64 tiles costs 2.50% and runs at 10.2%.
- Beside a replay of Qwen3-0.6B writing text, every policy stays within the 6% budget, and background work that
  yields gets under 1% of its speed alone.
- A merged path for complete requests is 17.7% and 18.2% faster than the usual cached execution at two sizes, and a
  comparison built from standard CUDA features (NVIDIA's GPU programming system) is faster again.

The authors state the bounds themselves. This is a software pool for compatible requests that trust each other, and
MIG's isolation is a separate guarantee. A full ResNet-18 case (an image model) runs slower with GPUOS, and an early
benchmark in the repository shows its scheduled attention, a central step of language models, at 0.21 times the speed
of plain PyTorch. The README at this commit points to experiment folders that the public repository omits. All
figures are the authors' own.

## Why it matters to Softanza

Softanza's engine opens the GPU under a lease: one process owns the card at a time, and a second process waits or
runs its work on the main processor. That settles sharing between processes. GPUOS studies the level below, inside
one owner: a job that answers a person and a job that can wait, on the same card at the same moment.

Its measurement gives the rule a size. A background job can share the card when it runs in short slices and checks,
between slices, for a foreground request. The length of the slice sets how much the foreground pays and how much the
background gets done.

The persistent kernel also names a cost worth knowing for any way of programming a GPU: the fixed price of sending
one piece of work to the card. When that price is known, the engine can say at which size several small operations
belong in one piece.

## What we do

- Send to the GPU desk, the team working on Softanza's graphics-card support: a rule that makes background jobs give
  way inside the process that holds the card, measured on the foreground's 99th-percentile time, and a measurement of
  the engine's fixed cost for each piece of work sent to the card.
- Look again by 2027-02-15.

## Sources

- Multi-V-VM, [GPUOS](https://github.com/Multi-V-VM/GPUOS), commit 9eb66b9 of November 12, 2026, read 2026-11-15: the
  README and, from the draft paper, its abstract, evidence section, claim map and generated tables. Figures are the
  authors' own.

## Corrections

- 2026-11-16: measured in Softanza's engine on an RTX 3050 card, three runs. A foreground step that takes 1.34 to
  1.69 ms alone has a median of 91.6 to 112.8 ms beside a background job that never gives way, because the card's
  queue runs its work in order. When the job sends slices of 4 matrix products (about 7 ms) and waits for each, the median
  is 4.48 to 4.80 ms and the job keeps about 96% of its speed. Slices of 1 give 2.02 to 2.92 ms at 87%; slices of 16
  give 13.9 to 16.1 ms at 98%. The rule is written down: a background job sends slices of 5 to 10 ms and waits for
  each. Sending one piece of work costs about 9 microseconds.
