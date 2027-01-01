# One small table of 8 KB for every layer of a language model

```json
{
  "id": "2027-01-01-one-small-table-for-every-model",
  "date": "2027-01-01",
  "title": "One small table of 8 KB for every layer of a language model",
  "kind": "paper",
  "summary": "A language model is slow on a small machine because its numbers must travel from the memory to the chip for every word. Mubarek Mohammed stores a 3-billion-parameter model in 994 MB, 5.3 times less than its original form, with one table of 8 KB shared by every layer: the memory keeps only short references to the table. Radar tried the idea on a speech model of another family, and it holds. Radar also built the table from random numbers alone, without any model, and it served as well. The announced speed of 72 words a second is the time of the multiplications, run on random numbers; on the 3-billion model, the usual 4-bit form is a little faster in the author's own results.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "learner",
    "maintainer"
  ],
  "notice": {
    "developer": "When a compression method announces a gain over the full 16-bit form, look for the line that compares it with the 4-bit file you would really use.",
    "learner": "To store many numbers in little space, keep a short list of typical groups, and write only the position of the closest group in the list.",
    "maintainer": "A score on 200 questions moves by several points by chance alone. A difference of one point is two questions."
  },
  "areas": [
    "softanza",
    "harobanda-edge",
    "stzlib.intelligence"
  ],
  "domains": [
    "models",
    "devices"
  ],
  "concerns": [
    "speed",
    "cost",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "For small models in a browser page, measure the 4-bit and 5-bit forms that the engine already reads: size of the first visit, time, and the same answers; then weigh a shared table.",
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
      "title": "Universal 8 KB Codebooks for On-the-Fly Edge LLM Weight Synthesis",
      "url": "https://arxiv.org/abs/2612.48589",
      "by": "Mubarek Mohammed",
      "read": "2027-01-01"
    },
    {
      "title": "The code and the results, at 324478dd6",
      "url": "https://github.com/mmubarek/universal-8kb-llm-fpga",
      "by": "Mubarek Mohammed",
      "read": "2027-01-01"
    },
    {
      "title": "QuIP#: Even Better LLM Quantization with Hadamard Incoherence and Lattice Codebooks",
      "url": "https://arxiv.org/abs/2402.04396",
      "by": "Albert Tseng, Jerry Chee, Qingyao Sun, Volodymyr Kuleshov, Christopher De Sa",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-07-01",
  "tags": [
    "quantization",
    "codebook",
    "fpga",
    "edge",
    "model-compression",
    "benchmark"
  ]
}
```

## What happened

A language model is a very long list of numbers, its weights. To write one word, the chip reads all of them from the memory. A model of 3 billion weights in its usual 16-bit form makes 5.55 GB to read **for each word**.
On a small machine, this reading takes most of the time.

On December 21, 2026, Mubarek Mohammed published a way to read much less, with the paper, the code and the design of the circuit, under the free MIT licence.

## How it works

1. **Mix.** Inside each block of 64 weights, a fixed mixing (the Walsh-Hadamard transform) spreads the few very large values over their neighbours. It uses only additions and subtractions, and it can be undone exactly.
2. **Look up.** After mixing, the weights of every layer have the same shape, the well-known bell curve. So one table of 2,048 typical groups of four numbers serves the whole model. It fills 8 KB and stays inside the chip.
3. **Refer.** The memory keeps 12 bits for each group of four weights: its place in the table, and its sign. That makes 3 bits a weight instead of 16.

## What is true in it

- **The size.** Qwen2.5-3B goes from 5.55 GB to 994 MiB for its layers. The table of words of the model is counted apart (311 MB).
- **The model stays usable, with a small loss.** Its measure of surprise before real text (perplexity, lower is better) goes from 8.12 to 9.11.
- **The circuit calculates exactly.** On a small board, 20 pieces of a layer gave the same result as the program, to the last bit.

## What Radar measured

Radar wrote its own version and tried it on another family, a speech model of Cohere: a table learned on 24 of its matrices, then judged on 16 others. The figure is the average error on the weights; lower is better.

| table, at 3 bits a weight | error |
|---|---|
| 2,048 groups of four, learned from the model | 16.5% |
| 2,048 groups of four, **learned from random numbers only** | 16.5% |
| 8 single values, learned from the model | 18.6% |

- **The idea holds on a model the author did not try.**
- **The table owes nothing to the model.** It describes the bell curve itself. It could be made once and written in the chip for every model to come.
- On this speech model the mixing helps little, because its weights were already close to the bell curve. Its value is for the models with very large values, as in the author's own test.
- This error is measured on the weights. The quality of the answers is a separate question, and it needs a real test.

## How to read the announced figures

- **72 words a second on an Apple M4** is the time of the multiplications of all the layers, run on random numbers in place of the model. Attention, conversation memory and choice of the word come on top of it.
- **4.33 times faster** is against the 16-bit form. In the author's own table, the usual 4-bit form takes 5 to 15% less time than the new one on the three sizes of the 3-billion model. The new form wins on the 32-billion model, by 3 to 29%.
- **13 words a second on an Agilex board** is a calculation from the speed of its memory, as the paper says. The board that ran is smaller, and it ran pieces of one layer.
- **One point lost on ARC-Easy** is two questions out of 200. In the same table, two settings with nearly the same perplexity differ by 7 points: the test is too short to separate them.
- **6 circuits out of 15 against 4** compares a compressed model that received extra training with an original that received none. Before training, the compressed model gave 4, then 5.
- **The family is known.** QuIP#, in 2024, already mixed the weights and shared one table of 1 KB over all layers. What is new here is a simpler table, made for one reading at each beat of the circuit.

## Why it matters to Softanza

- **The size of the first visit.** A model inside a web page is downloaded by its visitor. At 3 or 4 bits a weight, the wait is half of what it is at 8 bits.
- **Small boards.** A table of 8 KB fits in the fast memory of a board that costs a few dollars. The slow memory then carries only short references.
- **Honest speed.** Softanza's figures should compare with the file people would use otherwise, and say what was timed.

## What it prepares for later

One table, made once from the bell curve, could live in a small chip or in a page and serve every model that arrives. Changing the model would then mean sending only its references.

## What we do

- RADAR-THREEBITS-01, to the intelligence desk, with a note to the Harobanda Edge desk.
- Look again by 2027-07-01.

## Sources

- Mubarek Mohammed, [Universal 8 KB Codebooks](https://arxiv.org/abs/2612.48589), December 21, 2026, read in full; [the code](https://github.com/mmubarek/universal-8kb-llm-fpga), MIT, where the measuring program of the Apple M4 was read.
- Tseng and others, [QuIP#](https://arxiv.org/abs/2402.04396), 2024. The measurements on the speech model are Radar's.
