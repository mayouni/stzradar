# nanoGPU: an engineer built a tiny graphics processor to understand how it hides the wait for memory

```json
{
  "id": "2026-12-29-nanogpu-learning-by-building",
  "date": "2026-12-29",
  "title": "nanoGPU: an engineer built a tiny graphics processor to understand how it hides the wait for memory",
  "kind": "practice",
  "summary": "Okezie Okoye, a systems integration engineer, designed a very small graphics processor (GPU), which runs in a simulator, to understand one sentence: a GPU hides the wait for memory by switching between groups of threads. Two versions of the same calculation, softmax, run on it. One reads the data three times, the other twice, and the second finishes in 388 cycles where the first needs 452. Radar rebuilt the scheduling rule as a short Haro program: it lands within 5 per cent of these figures, and shows how the two savings compare when memory is slower. The switching between groups saves far more than the removed reading.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["learner", "developer", "maintainer"],
  "notice": {
    "learner": "To understand a machine, build a tiny one. The article is long and clear, and it starts from the question of a beginner.",
    "developer": "On a graphics card, count how many times you read the data before you count the operations. One reading fewer often wins.",
    "maintainer": "Softanza's course on GPU programming has a softmax puzzle. The version with two readings, and a small picture of the waiting groups, would follow it well."
  },
  "areas": ["zindara", "gpu", "haro"],
  "domains": ["learning", "devices", "models"],
  "concerns": ["clarity", "speed"],
  "actions": [
    {"area": "zindara", "do": "weigh two additions to the GPU puzzles: softmax in two readings, and a small model, run by the learner, of thread groups that wait for memory", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Building a GPU from Scratch to Understand Memory Latency", "url": "https://medium.com/@okezieowen/building-a-gpu-from-scratch-to-understand-memory-latency-791d3b22d7bf", "by": "Okezie Okoye", "read": "2026-12-29"},
    {"title": "nanoGPU, the design and its test program", "url": "https://github.com/okezieowen/nanoGPU", "by": "Okezie Okoye", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["gpu", "latency", "softmax", "flash-attention", "scheduling", "simulation", "learning"]
}
```

## What happened

A graphics processor, or **GPU**, runs most of today's AI. It calculates very fast, but its numbers are kept in a memory that
is far away and slow to answer. The usual explanation says that a GPU "hides" this wait by switching between groups of threads.
A thread is one small worker that follows the program.

Okezie Okoye wanted to understand this sentence, and built a GPU to do it. It is called **nanoGPU**. It is written in
SystemVerilog, a language that describes electronic circuits, and it runs in a simulator on an ordinary computer. It holds four
groups of four threads, and one calculating unit that the groups share.

## The experiment

**Softmax** turns a list of scores into shares that add up to 1. Language models use it all the time. There are two ways:

- **three readings:** find the largest score, then add up, then divide;
- **two readings:** find the largest and add up in the same reading, and correct the sum each time a larger score appears.

| On nanoGPU | Three readings | Two readings |
|---|---:|---:|
| Loads from memory | 24 | 16 |
| Cycles | 452 | 388 |

The second way is one third lighter in loads, and 14 per cent shorter in time. It is one of the ideas behind Flash Attention, a
method that made large models faster.

## What Radar added

The article compares two programs on the same machine. We wanted to see the other side: how much does the switching itself
save? We wrote the scheduling rule as a short Haro program. With the published settings, it gives 428 and 372 cycles, about 5
per cent below the real simulation. Then we made the memory slower, giving each of the four groups its own part of the memory.

| Cycles that memory takes to answer | One group at a time | Switching between four groups | Switching, and two readings |
|---:|---:|---:|---:|
| 6 | 572 | 404 | 350 |
| 20 | 1,020 | 516 | 434 |
| 100 | 3,580 | 1,156 | 914 |
| 400 | 13,180 | 3,556 | 2,714 |

And with a slow memory of 400 cycles, more groups help again: 3,295 cycles for each group when it is alone, 889 with four,
288 with sixteen, 137 with sixty-four.

Three things become visible:

1. **Switching is the great saving.** While one group waits, another works.
2. **Reading less is a second saving**, and it grows with the slowness of the memory: 13 per cent, then 24.
3. **This is why a GPU wants thousands of threads.** With few of them, it mostly waits.

This is a simplified model, for understanding. A real card has several levels of memory and many calculating units.

We also tried the calculation with nanoGPU's own numbers, which move in steps of 1/256. On 8 scores the two ways agree. On 256
scores in rising order, each correction rounds the sum a little, and the way with two readings ends 0.7 per cent below the
other. In ordinary precision they agree to the last digits.

## Why it matters to Softanza

**It is our way of teaching.** Zindara already teaches GPU programming with 24 puzzles. Puzzle 11 is softmax, and Puzzle 12
asks how fast a program can be. The step proposed here joins them: the same answer with one reading fewer, and a small model
where the learner changes the number of groups and watches the waiting disappear.

**Haro is a good language for small models of machines.** The program that produced the table is about one hundred lines, and
runs in well under a second.

## What it prepares for later

- **A habit for our own GPU programs:** count the readings of the data, and write that number beside the time.
- **Small number formats** save memory and energy on small devices. The rounding shown above is a reminder to test them on long
  and difficult lists.
- **A series of tiny machines** that learners build themselves: a processor, a memory, a network. Each answers one question.

## What we do

The two additions go to the education desk. The repository shows its code openly and states no licence, so we take the ideas
and leave the code to its author.

## Sources

- [Building a GPU from Scratch to Understand Memory Latency](https://medium.com/@okezieowen/building-a-gpu-from-scratch-to-understand-memory-latency-791d3b22d7bf),
  Okezie Okoye, December 2026
- [nanoGPU](https://github.com/okezieowen/nanoGPU), Okezie Okoye
