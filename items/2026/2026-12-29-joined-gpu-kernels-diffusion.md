# Joining small GPU programs: a diffusion sampler written three times, and the honest 7%

```json
{
  "id": "2026-12-29-joined-gpu-kernels-diffusion",
  "date": "2026-12-29",
  "title": "Joining small GPU programs: a diffusion sampler written three times, and the honest 7%",
  "kind": "practice",
  "summary": "The engineer Abhishek Singh wrote the same image generator three times: in plain PyTorch, in PyTorch with shorter numbers, and in C++ with hand-written GPU programs. One step falls from 12.8 to 4.65 milliseconds, 2.8 times faster. The author then gave PyTorch's automatic compiler the same improvements, and it reached 4.96: the hand-written version keeps a lead of 7%. Two lessons remain. Measure where the time goes before writing anything: the first hand-written program saved 1%, because it replaced a part that took almost no time. Then join small programs that follow each other, so that the data crosses the memory once. Radar tried this on Softanza's GPU tools: four small steps joined into one ran 3.8 times faster on 4 million numbers, with exactly the same results.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "Before writing a GPU program by hand, measure the share of each part, then give the automatic compiler the same data layout and the same number format. What remains between the two is the true value of your work.",
    "learner": "On a GPU, simple arithmetic is cheap and moving the data is expensive. Four passes over the same numbers cost almost four times one pass, even when each pass does very little.",
    "maintainer": "Softanza already sends several GPU programs in one launch. Joining those that treat each number alone is the next gain, and its checker can prove that the joined program gives the same answer."
  },
  "areas": ["gpu", "softanza", "zindara"],
  "domains": ["code", "models", "learning"],
  "concerns": ["speed", "correctness"],
  "actions": [
    {
      "area": "stzlib.gpu",
      "do": "Offer a way to join a chain of kernels that treat each element alone into one kernel, and prove it equal to the chain with the existing checker.",
      "state": "routed",
      "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Stable-diffusion-from-scratch: the code, the measurements and the notes of each phase", "url": "https://github.com/01AbhiSingh/Stable-diffusion-from-scratch", "by": "Abhishek Singh", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["gpu", "kernels", "kernel-fusion", "diffusion", "measurement", "torch-compile"]
}
```

## What happened

A diffusion model makes an image by starting from noise and cleaning it a little, many times: here 1,000 steps for small
handwritten digits, 16 at a time. A **kernel** is a small program that the graphics processor runs on thousands of points at once.

Abhishek Singh wrote the generator three times and measured one step on the same laptop, with an RTX 4050:

| version | one step |
|---|---|
| plain PyTorch, 32-bit numbers | 12.8 ms |
| PyTorch, 16-bit numbers | 9.1 ms |
| PyTorch's automatic compiler, given the same improvements | 4.96 ms |
| hand-written kernels in C++ and CUDA | 4.65 ms |

The picture that circulates shows the first, second and last lines: 2.8 times faster. The third line, which the author
gives in the text, completes the story: most of the gain comes from ideas that the compiler can use too, and the
hand-written kernels add 7%.

## Three things done well

- **Every change is measured alone.** The first kernel replaced the final formula of each step. The whole became 1% faster, since that formula takes a few
  microseconds and the network takes milliseconds. The author publishes this result with the others.
- **The opponent is given its best chance.** An earlier version of the kernels lost to the compiler, 5.57 ms against 5.13. The notes say so, and explain what was
  done next.
- **The first measurement is repeated at the end.** A laptop slows when it is hot. The two runs differ by 1.2%, so a smaller
  gap would count as noise.

## The main idea: cross the memory once

Between the large operations of the network, called convolutions, there were many small ones: add a constant, add two images, join two images,
normalise. Each was a kernel of its own: read all the data, do one small sum, write all the data.

The new version lets a step return a promise: here are the pieces, still to be added. The next kernel must read the
data anyway, so it does the additions on its way. All the small work went down to 0.80 ms, against 1.11 for the compiler.

The convolutions now take 83% of the time. More work on small kernels would bring little, and the author stops there: the
next step is to need fewer of the 1,000 steps.

## Radar tried it with Softanza's GPU tools

In Softanza, a kernel is described in one line and the engine writes the GPU code. Radar took four small steps: multiply and
add, square, keep at least 1, invert. The same work ran three ways on a laptop with an RTX 3050:

| numbers treated | four launches | four kernels in one launch | one joined kernel |
|---|---|---|---|
| 65,536 | 144 µs | 64 µs | 39 µs |
| 1,048,576 | 398 µs | 340 µs | 103 µs |
| 4,194,304 | 1,293 µs | 1,234 µs | 328 µs |

Each figure is the median of seven series of 100 runs. On the 65,536 numbers, the four kernels and the joined one gave exactly the same results.

The table shows two different costs:

- **starting a kernel**, which matters for small data. Sending the four together, as Softanza already does, removes most of it;
- **crossing the memory**, which matters for large data. Only the joined kernel removes it, and it is 3.8 times faster than the four in one launch.

## Why it matters to Softanza

Softanza's GPU module measures before it promises: small operations alone stay on the ordinary processor, because sending the data
costs more than the work. A chain of small operations is the case where the GPU becomes worth using, and joining them makes the chain better still.

Softanza also has the tool that makes this safe. Its checker compares a new kernel with a reference, on the data shown and on other data kept hidden. The chain
can be the reference, and the joined kernel the candidate.

## What it prepares for later

A program could describe its steps one by one, in clear words, and the engine would join them before running. The reader keeps
a simple text; the machine crosses the memory once.

It is also a good exercise for Zindara's GPU puzzles: give four kernels that work, and ask for one that gives the same answer faster.

## What we do

- RADAR-JOINKERNEL-01, to the GPU desk: join a chain of kernels that treat each number alone, and prove the result with the checker.
- Take the ideas and the figures only: the repository states no licence for its code.
- Look again by 2027-06-29.

## Sources

- Abhishek Singh, [Stable-diffusion-from-scratch](https://github.com/01AbhiSingh/Stable-diffusion-from-scratch), notes and
  results of phases 3, 4 and 5, 2026-12-27. Radar read them and ran its own test on Haro 0.97.2; the author's code was left aside.
