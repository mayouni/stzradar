# Samsung's LittleBit stores each of a model's weights in less than one bit; Softanza weighs memory against quality on its small models

```json
{
  "id": "2026-11-12-samsung-littlebit",
  "date": "2026-11-12",
  "updated": "2026-11-30",
  "title": "Samsung's LittleBit stores each of a model's weights in less than one bit; Softanza weighs memory against quality on its small models",
  "kind": "paper",
  "summary": "LittleBit, from Samsung Research (NeurIPS 2025, a research conference; fifth version February 5, 2026), compresses a language model's weights, the numbers learned in training, to between 0.1 and 1 bit per weight. It writes each table of weights (a weight matrix) as the product of two thin tables whose entries are only signs, with three columns of scales, plus a second path of the same shape; both are then trained to imitate the original model. The paper reports Llama2-13B in under 0.9 GB at 0.1 bits per weight, about 31 times smaller than the usual 16-bit format, and a speedup of up to 11.6 times on one layer with its own GPU routine. Its code, with the follow-up LittleBit-2 (ICML 2026), is published under the CC BY-NC 4.0 licence, which allows only non-commercial use.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Below one bit per weight, a model of 13 billion weights fits in under a gigabyte, at a measurable cost in quality. Softanza's own question is how small its small models' files can be and still win in its model court, the bench that tests models side by side on the same questions."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models"],
  "concerns": ["cost", "correctness"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "measure Nemotron 3.5 Bolt E4B in the GGUF formats with the fewest bits per weight that the engine's ggml reads, against its Q4_K_M file (about 4 bits per weight) on the support-desk golden sets, the question sets with known answers: memory, CPU speed and court score at each format, to find the smallest file that keeps its win at extracting the facts of support requests (triage extraction)", "state": "done", "dates": { "proposed": "2026-11-12", "routed": "2026-11-12", "done": "2026-11-13" } }
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    { "title": "LittleBit: Ultra Low-Bit Quantization via Latent Factorization (arXiv 2506.13771v5)", "url": "https://arxiv.org/html/2506.13771v5", "by": "Banseok Lee, Dongkyu Kim, Youngcheon You, Youngmin Kim (Samsung Research)", "read": "2026-11-12" },
    { "title": "SamsungLabs/LittleBit (README and licence)", "url": "https://github.com/SamsungLabs/LittleBit", "by": "Samsung Research", "read": "2026-11-12" }
  ],
  "review_by": "2027-02-12",
  "tags": ["samsung", "littlebit", "quantization", "sub-1-bit", "compression", "slm"]
}
```

## What happened

Samsung Research published LittleBit, accepted at NeurIPS 2025, a research conference on machine learning. Its fifth
version on arXiv, a public site for research papers, is dated February 5, 2026. Its repository also carries the
follow-up LittleBit-2, accepted at ICML 2026, another such conference.

A language model is mostly made of weights, numbers learned in training, stored in tables called matrices. Usually
each weight takes 16 bits. Quantization stores weights with fewer bits, which makes the model file smaller. LittleBit
goes below one bit per weight. It writes each weight matrix as the product of two thin matrices whose entries are only
signs, +1 or -1, with three vectors (columns) of 16-bit scales: one for each output row, one for each input column and
one for each unit of the rank. The rank is the width of the thin matrices. A second path of the same shape learns what
the first one misses. Both start from a singular value decomposition, a standard way to split a matrix into simpler
parts. They are then trained to imitate the original model, which serves as teacher, on two collections of text,
WikiText-2 and part of C4. The rank sets the size, from 1 bit per weight down to 0.1.

Perplexity measures how surprised a model is by real text; lower is better. On WikiText-2, Llama2-7B goes from a
perplexity of 5.47 at 16 bits to 9.08 at 1 bit and 15.92 at 0.1 bit. The earlier sub-1-bit method STBLLM reaches 19.52
already at 0.7 bit. At 1 bit, the earlier 1-bit methods OneBit and BinaryMoS score better (8.36 and 7.74). The smallest
model in the paper, OPT-1.3B, goes from 14.62 to 20.33 at 1 bit and 53.76 at 0.1 bit. The paper reports Llama2-13B at
0.84 GB against 26 GB. It also reports its own GPU routine (a kernel) running one large layer 11.6 times faster than
16-bit. The repository holds training and evaluation code for OPT, Llama, Phi-4, Qwen2.5, Qwen3 and Gemma 2 and 3,
under CC BY-NC 4.0, a licence that allows only non-commercial use.

## Why it matters to Softanza

Softanza runs small models on the user's machine from GGUF files, the file format of the ggml library. Memory decides
what a machine can hold. Nemotron 3.5 Bolt E4B won triage extraction, pulling the facts out of support requests, in
Softanza's model court, the bench that tests models side by side on the same questions. It is a 4 GB file offered as an
optional pack, an extra download, for machines with 16 GB. LittleBit shows how far size can fall, and its figures show
the price: quality drops fastest on the smallest model it measures, and a model must be retrained with a teacher on
GPUs to get there. Its code is licensed for non-commercial use only, so Softanza takes the lesson and leaves the code.

The lesson applies with the formats Softanza already reads. The ggml library under its decoder, the part of its engine
that writes a model's text, defines GGUF formats from 8 bits per weight down to below 2. The court can already say
whether a smaller file still wins. Measuring Bolt E4B across those formats gives the smallest pack that keeps its win.
That figure decides how many machines can install it.

## What we do

- Send to the intelligence part of Softanza's library a measurement of Bolt E4B in GGUF formats with fewer bits per
  weight: memory, speed and court score.
- Look again by 2027-02-12, with LittleBit-2's results.

## Sources

- Banseok Lee, Dongkyu Kim, Youngcheon You and Youngmin Kim, Samsung Research,
  [LittleBit: Ultra Low-Bit Quantization via Latent Factorization](https://arxiv.org/html/2506.13771v5), version 5,
  read 2026-11-12. Figures are the paper's own.
- Samsung Research, [SamsungLabs/LittleBit](https://github.com/SamsungLabs/LittleBit), read 2026-11-12.

## Corrections

- 2026-11-13: the proposal is measured. Every Bolt E4B file with fewer bits per weight that was tested keeps its
  triage-extraction win in the court on the English, French and Arabic sets. The smallest, UD-IQ2_M at 3.53 GB against
  6.18 GB, uses 2.5 GB less resident memory (memory in use while the model is loaded) and peaks at 4.9 GB against 7.5
  GB, at about half the speed on CPU; UD-Q3_K_XL at 4.22 GB keeps two thirds of the speed. The Q4_K_M file measures
  6.18 GB; this entry first gave it as 4 GB.
