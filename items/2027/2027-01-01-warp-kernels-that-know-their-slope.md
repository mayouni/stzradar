# NVIDIA Warp: a GPU program that also knows its slope

```json
{
  "id": "2027-01-01-warp-kernels-that-know-their-slope",
  "date": "2027-01-01",
  "title": "NVIDIA Warp: a GPU program that also knows its slope",
  "kind": "release",
  "summary": "Warp is NVIDIA's free framework for writing programs for the graphics card in Python. A short Python function becomes a program that the card runs for a million elements at once. Warp can also write the second half by itself: the derivative of that program, which says how the result changes when each input changes a little. A computer can then adjust a simulation until it matches what was measured.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "developer",
    "learner",
    "maintainer"
  ],
  "notice": {
    "developer": "If you write a derivative by hand, compare it with one obtained another way before you trust it. Warp offers a ready function for this, gradcheck.",
    "learner": "A derivative answers a simple question: if I move this input a little, how much does the result move? That is what lets a machine correct itself step by step.",
    "maintainer": "Ask whether two runs of the same GPU program give exactly the same number. In Warp, this is a setting to turn on."
  },
  "areas": [
    "gpu",
    "softanza",
    "zindara"
  ],
  "domains": [
    "code",
    "learning",
    "devices"
  ],
  "concerns": [
    "correctness",
    "speed",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.gpu",
      "do": "Study a kernel description that gives its own derivative, checked against the exact derivative of the engine.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-01",
        "routed": "2027-01-01"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Warp, source code and presentation",
      "url": "https://github.com/NVIDIA/warp",
      "by": "NVIDIA",
      "read": "2027-01-01"
    },
    {
      "title": "Warp 1.20.0, release notes",
      "url": "https://github.com/NVIDIA/warp/releases/tag/v1.20.0",
      "by": "NVIDIA",
      "read": "2027-01-01"
    },
    {
      "title": "Warp documentation, Differentiability",
      "url": "https://github.com/NVIDIA/warp/blob/main/docs/user_guide/differentiability.rst",
      "by": "NVIDIA",
      "read": "2027-01-01"
    },
    {
      "title": "Warp documentation, Deterministic Execution",
      "url": "https://github.com/NVIDIA/warp/blob/main/docs/user_guide/execution_and_performance/deterministic_execution.rst",
      "by": "NVIDIA",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-07-01",
  "tags": [
    "warp",
    "nvidia",
    "gpu",
    "derivative",
    "simulation",
    "robotics",
    "kernels"
  ]
}
```

## What happened

**Warp** is a free framework from NVIDIA, public since March 2022 under the Apache 2.0 licence. Its version 1.20.1 came out on December 12, 2026. It serves people who simulate physical things: falling grains, water, cloth, robots.

A **kernel** is a small program that the graphics card runs for thousands or millions of elements at the same time. In Warp, a person writes the kernel as a short Python function. Warp translates it, then runs it on the processor or on an NVIDIA card. The first example of its presentation moves one million particles with about twenty lines.

## The idea that matters: the slope

Imagine a simulation of a ball thrown in the air. You know where the ball really landed, and you look for the speed it had at the start. You could try a thousand speeds. There is a better way: ask how much the landing point moves when the speed changes a little. That number is the **derivative**, or the slope. It tells you in which direction to correct, and about how much.

For each kernel, Warp can write a second kernel that computes these slopes. The person writes the simulation once, and the machine can adjust it to real measurements. This is how a robot's model is tuned, or how the shape of a part is improved step by step.

Version 1.20 adds another way, marked experimental. One single pass gives the value, its slopes, and also how the slopes themselves change. It suits small calculations with few inputs.

## What the documentation teaches

**A slope can be wrong in silence.** If a program writes over an intermediate result that the slope still needs, the slope is false and the program continues. Warp has a setting that watches for this and prints a warning. It also has a function, `gradcheck`, which compares each slope with a second estimate, made by moving the inputs a little.

**The same program can give two slightly different results.** When many elements add numbers into one place, the card may add them in any order, and the order changes the rounding. Warp has a setting that makes the result the same at each run. A stronger one aims at the same result on different cards.

**The graphics card must be NVIDIA's.** On other machines, Warp runs on the processor. On a Mac, for example, it uses the processor and leaves the graphics part aside.

## Radar's small test

Softanza also lets a person describe a kernel in one line of text. Its engine has another tool, which gives the exact slope of a formula. We joined the two, on 20,000 points of a well-known test formula, with an RTX 3050 card.

| The slope written by hand | Largest relative gap with the exact slope |
|---|---|
| Correct, on the processor | 0.00008 |
| Correct, on the graphics card | 0.00006 |
| With one factor 2 forgotten | 1.43 |

The mistake is the kind that anyone makes on paper. The exact slope shows it at once.

## Why it matters to Softanza

Softanza already holds the two halves. A kernel is a readable text, which runs on any card that the WebGPU standard reaches, and in a browser. The engine knows the exact slope of a formula. Today's test shows that one can check the other.

The next step is natural: from the text of a kernel, produce the text of its slope. The person would read it, as they read the first. Each element is computed alone, so the card can do all the slopes at once.

## What it prepares for later

- **A simulation that adjusts itself to a measurement.** A learner throws a ball in Zindara, enters where it landed, and watches the program find the starting speed.
- **A model of a machine tuned on real readings**, such as a motor or a heating system, on a small computer on site.
- **A puzzle about slopes**: here is a kernel, write its derivative. The engine checks the answer exactly.

## What we do

Proposal `RADAR-SLOPEKERNEL-01` goes to the GPU desk: let a kernel description give its own derivative, and check it with the exact one. Warp itself is kept as a reference to compare with.

## Sources

- [Warp, source code and presentation](https://github.com/NVIDIA/warp), NVIDIA, read on 2027-01-01.
- [Warp 1.20.0, release notes](https://github.com/NVIDIA/warp/releases/tag/v1.20.0), NVIDIA, read on 2027-01-01.
- [Warp documentation, Differentiability](https://github.com/NVIDIA/warp/blob/main/docs/user_guide/differentiability.rst), NVIDIA, read on 2027-01-01.
- [Warp documentation, Deterministic Execution](https://github.com/NVIDIA/warp/blob/main/docs/user_guide/execution_and_performance/deterministic_execution.rst), NVIDIA, read on 2027-01-01.
