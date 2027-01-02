# When the graphics card is full: overflow into the memory of the computer, with a limit

```json
{
  "id": "2027-01-02-when-the-card-is-full",
  "date": "2027-01-02",
  "title": "When the graphics card is full: overflow into the memory of the computer, with a limit",
  "kind": "idea",
  "summary": "Ishan Gambhir and colleagues ask PyTorch, the most used library for training models, to accept a new option: when the graphics card is full, the next pieces of memory are taken from the computer itself, up to a limit the user sets, and the card reads them from a distance. On one NVIDIA H200 their prototype trains with batches about twice as large, and runs up to 5.25 times faster than the automatic method of the driver. Radar divided the published times by the number of examples: a larger batch then costs more per example, 51 percent more at the top. So the option saves work that would otherwise stop, and smaller batches remain the faster way when they fit.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner"
  ],
  "notice": {
    "developer": "Before you enlarge a batch beyond the card, compute the time per example. If it rises, two smaller batches whose corrections are added give the same learning sooner.",
    "maintainer": "A fallback needs a limit and a visible sign. This proposal sets one, and past it the program stops with the usual message.",
    "learner": "Divide the time by the work done. 20.65 seconds for 120 examples is slower per example than 5.47 seconds for 48."
  },
  "areas": [
    "gpu",
    "foundry"
  ],
  "domains": [
    "models",
    "code"
  ],
  "concerns": [
    "speed",
    "cost",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.gpu",
      "do": "When the memory budget of the card is reached, offer to keep a copy of a computed result in the memory of the computer, up to a stated limit, before its place on the card is given away.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Enable Host-Backed Memory Overflow in CUDA Expandable Segments (PyTorch issue 212418)",
      "url": "https://github.com/pytorch/pytorch/issues/212418",
      "by": "CO18326",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of the request",
      "url": "https://lnkd.in/p/dpjphDJS",
      "by": "Ishan Gambhir",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "gpu",
    "memory",
    "pytorch",
    "training",
    "benchmarks"
  ]
}
```

## What happened

Training a model fills the memory of the graphics card. When one more piece does not fit, the program stops with "out of memory".
On January 2, 2027, a request was opened in the PyTorch project for a third way between stopping and rewriting the program.

- **Today, by hand**: some frameworks move parts of the model to the computer's memory. The training program has to be changed.
- **Today, by the driver** (called UVM): pages travel between the computer and the card on demand. Nothing changes in the program, and the speed falls
  sharply once the card is full.
- **The proposal**: a piece that does not fit is placed in the computer's memory and stays there. The card reads and writes it across the
  cable, without moving it. The user sets the limit, in gigabytes, and past it the program stops as before.

The prototype was measured by its authors on one NVIDIA H200, a server card with 141 gigabytes. They announce that the code will follow, with
measures on machines whose cable is slower.

## The figures, and one division

Training of Qwen2.5-14B, time of one step:

| Examples in a batch | Driver's method | Proposal | Proposal, time per example |
|---|---|---|---|
| 32 | 3.91 s | 3.65 s | 114 ms |
| 48 | 28.74 s | 5.47 s | 114 ms |
| 64 | 36.25 s | 8.49 s | 133 ms |
| 80 | 41.72 s | 12.52 s | 156 ms |
| 120 | | 20.65 s | 172 ms |

The ordinary way stops at 64. The last column is Radar's own calculation from the published times.

- **The comparison with the driver is clear**: 5.25 times faster at 48 examples, the best case, and about three times at the larger sizes.
- **A larger batch is not a faster training.** At 120 examples, each one costs 51 percent more than at 48. Three batches of at most 48, whose
  corrections are added before the model is changed, would take about 14 seconds for the same 120 examples. This is an estimate, and the method is a
  common one, called gradient accumulation.
- **The real gain is elsewhere**: a single example too large for the card, such as a very long text, cannot be divided. There, the overflow lets the work finish.

## Two details worth knowing

- This kind of memory is **locked**: the system cannot put it aside for another program. On a personal computer, the limit matters as
  much as the option.
- After the program ended, the authors saw the driver keep the largest amount it had taken, 22 gigabytes in their test, for
  the next program.

## Why it matters to Softanza

- **Our GPU layer already has a budget.** When it is reached, the oldest buffer leaves its place, the event is counted, and a program that asks for this
  buffer receives a clear error with its name. The proposal suggests a softer step before that one: keep a copy in the computer.
- **Three answers to a full card, in order**: make the work smaller, overflow with a limit, stop with a clear message. A library
  can say which one it chose.
- **Time per example** belongs beside every figure on batches.

## What it prepares for later

Softanza aims at modest machines, where the card has 4 to 6 gigabytes. A program could state its plan before it starts: what fits on the card, what
goes to the computer, and what it will cost.

## What we do

- Propose to the GPU desk a copy in the computer's memory before a computed result leaves the card.
- Look again by 2027-07-02, when the code and the measures on slower machines may be public.

Radar read the request and the announcement. The prototype's code is announced and was not available to read.

## Sources

- [The request in the PyTorch project](https://github.com/pytorch/pytorch/issues/212418)
- [The announcement](https://lnkd.in/p/dpjphDJS) by Ishan Gambhir
