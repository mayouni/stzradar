# OpenInfer measures a GPU's arithmetic units busy 6 to 11% of the time while it runs a model, and proposes to give the rest to other work; Softanza gives its one GPU a single owner at a time

```json
{
  "id": "2026-11-14-openinfer-gpu-os",
  "date": "2026-11-14",
  "updated": "2026-11-30",
  "title": "OpenInfer measures a GPU's arithmetic units busy 6 to 11% of the time while it runs a model, and proposes to give the rest to other work; Softanza gives its one GPU a single owner at a time",
  "kind": "paper",
  "summary": "In 'The GPU Needs an Operating System' (arXiv 2611.08720, November 5, 2026), Reza Nourai and Behnam Bastani of OpenInfer measure two large open models run by an unmodified vLLM, a program that runs models, on NVIDIA RTX PRO 6000 Blackwell graphics cards (GPUs). The tensor units, the parts of the chip that do the model's arithmetic, are active 6 to 11% of the time, while GPU programs (kernels) occupy the card about 94% of it, because each step that writes a token waits for its numbers to arrive from memory. They propose a scheduler, a part of the system that decides which work runs when, that lends idle parts of the chip to background work in pieces of 20 microseconds or less. With NVIDIA's fixed partitions of the chip, work written to share adds about a quarter of a GPU and makes each step 5% slower; their research kernel, running Llama-3.1-8B, adds the same at 0.3 to 1.6%.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A GPU that reports itself busy can have most of its arithmetic idle: when a model writes text, its speed is limited by how fast memory delivers the model's weights, the numbers it learned. Read tokens per second and memory bandwidth (bytes delivered per second), and read the utilisation percentage as the share of time a program occupied the card.",
    "maintainer": "Softanza's GPU faculty, the part of its engine that runs work on the graphics card, already reports each kernel against the measured arithmetic peak and the memory bandwidth of the card. The paper adds the question of who may use the GPU at a given moment, and Softanza answers it for one machine: one owner at a time."
  },
  "areas": ["softanza", "harobanda"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost", "correctness"],
  "actions": [
    { "area": "stzlib.gpu", "do": "give the GPU one owner at a time across processes: a named lease, a lock with an owner's name, that the engine takes before it opens the card, so that a second process waits its turn or runs its job on the processor; and report, for one step that writes a token with a model of the model court (Softanza's bench that tests models side by side on the same questions), the share of the card's measured peak and of its memory bandwidth", "state": "done", "dates": { "proposed": "2026-11-14", "routed": "2026-11-14", "done": "2026-11-15" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "The GPU Needs an Operating System (arXiv 2611.08720v1)", "url": "https://arxiv.org/html/2611.08720v1", "by": "Reza Nourai, Behnam Bastani (OpenInfer)", "read": "2026-11-14" },
    { "title": "Busy isn't efficient: why the GPU needs an operating system", "url": "https://openinfer.io/news/2026-11-09-busy-isnt-efficient-why-the-gpu-needs-an-operating-system/", "by": "OpenInfer", "read": "2026-11-14" }
  ],
  "review_by": "2027-02-14",
  "tags": ["openinfer", "gpu", "scheduling", "inference", "roofline", "memory-bandwidth"]
}
```

## What happened

OpenInfer, a company in San Mateo, published a paper on November 5, 2026 and an article four days later. Its authors
ran two large open models with an unmodified vLLM, a program that runs models and answers requests, on NVIDIA RTX
PRO 6000 Blackwell graphics cards (GPUs). They read the card's hardware counters ten thousand times a second.

The tensor units are the parts of the chip that do a model's arithmetic. On a model with 397 billion parameters (the
numbers the model learned) spread across four cards, they were active about 7% of the time. On Kimi K2 across eight
cards, they were active 6.1 to 10.7% of the time. In the same runs, a kernel (a program running on the GPU) occupied
the card about 94% of the time. That 94% is the figure a utilisation gauge shows.

The paper explains the gap with one ratio. A chip can do a certain number of operations for each byte its memory
delivers: between 240 and 560 on current cards. To write one token (a piece of a word), a model reads every weight
once and does only a few operations on each. So the arithmetic finishes early and waits for the next bytes. Some
models send each token to a few "experts" (small parts of the model) out of hundreds; these widen the gap further.

The proposal is to share the chip the way an operating system shares a processor among programs. New work is
admitted every few milliseconds, and parts of the chip are given and taken back every few microseconds, on the GPU
itself. The measurements:

- Background work cut into pieces of 20 microseconds or less let the urgent work finish on time. Pieces of 50
  microseconds made it miss every deadline.
- NVIDIA provides fixed partitions that split one card into parts. With them, artificial test work written to share added
  about a quarter of a GPU while each token step slowed by 5%. A real matrix-multiply job added 0.09 of a GPU at 4.7%.
- A research kernel that holds all of Llama-3.1-8B in one program that keeps running added 0.22 to 0.24 of a GPU at
  0.3 to 1.6%.

The authors built parts of three of their six layers, measured them on one card, and ask chip makers for three
features: fast pausing of work, priorities for memory, and partitions the hardware enforces. All figures are theirs.

## Why it matters to Softanza

Softanza runs models on the user's own machine, where the GPU is one small card shared by everything the person
does. Its GPU faculty, the part of its engine that runs work on the graphics card, already uses the paper's terms.
It measures each card's arithmetic peak and its memory bandwidth (bytes delivered per second), and its checks print
every kernel as a share of both. The paper's ratio of operations per byte is the line between those two limits. It
says in advance which of the two a given model step will reach first.

The paper's larger subject is who uses the GPU at a given moment, and Softanza met that question on its own hardware:
two processes computing on the same card at once ended in a driver reset that stopped both. A data centre answers
with a scheduler that switches work every few microseconds. One machine with one person needs the simple form of the
same idea: one owner at a time, a queue for the next, and the processor for a job that prefers to start now.
Softanza's engine already sends each operation to the processor or the GPU, so the lease, a lock that names its
owner, is a small addition to a decision it makes anyway.

Harobanda, Softanza's operating system, declares a whole machine in one file. For it, the paper describes the
direction operating systems are taking: the graphics card becomes a resource the system schedules, beside the
processor and the memory.

## What we do

- Send to the GPU desk, the team working on Softanza's graphics-card support: a lease that gives the card one owner
  at a time across processes, and a reading of one token step against the card's measured peak and bandwidth.
- Look again by 2027-02-14.

## Sources

- Reza Nourai and Behnam Bastani, OpenInfer,
  [The GPU Needs an Operating System](https://arxiv.org/html/2611.08720v1), version 1, read 2026-11-14 in part: the
  main text and the first appendix. Figures are the paper's own.
- OpenInfer, [Busy isn't efficient: why the GPU needs an operating system](https://openinfer.io/news/2026-11-09-busy-isnt-efficient-why-the-gpu-needs-an-operating-system/),
  read 2026-11-14.

## Corrections

- 2026-11-14: the lease is built in Softanza's engine. A process takes a lease for the card before it opens it. A
  second process waits, by default up to 30 seconds, then runs without the card and can name the process that holds
  it. Measured with real processes: a refusal after 2,000 ms that names the holder, and a lease taken after a
  12.4-second wait when the holder closed. The reading of one token step against the card's peak is planned with
  the desk's next measurement.
- 2026-11-23: the reading of one token step is recorded. Softanza's decoder, the part that writes tokens, runs on the
  processor. A 676 MB model stored at 8 bits per number takes 24.8 to 25.4 ms a token and reads about 27 GB of
  weights a second. The engine's GPU router, which decides what runs on the card, took 0 of the operations in the model's
  computation over 33 tokens.
