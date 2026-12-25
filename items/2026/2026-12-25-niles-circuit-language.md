# NILES: a circuit written as a line of text, so that a model can read it and choose its parts

```json
{
  "id": "2026-12-25-niles-circuit-language",
  "date": "2026-12-25",
  "title": "NILES: a circuit written as a line of text, so that a model can read it and choose its parts",
  "kind": "paper",
  "summary": "Three authors, for work done at Synopsys, published NILES on 2026-12-22: a way to write an electronic circuit as a sequence of signs, as SMILES writes a molecule. Brackets mark a branch and paired signs close a loop, so a graph becomes a line that a language model can read. Models trained on one 7-nanometre block predict signal arrival times with a median error of 0.29 picosecond on parts of that block kept out of training. When limits were tightened by 10%, their choices repaired 67 to 71% of the cases, as confirmed by a commercial tool. A simple search does as well when it is allowed many tries; with few tries, the paper's second method finds the best choice in 97.7% of the cases and the simple search in 70.8%.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Two ideas travel beyond chips: one short grammar that writes a graph with its branches and loops as text, and values kept in tracks aligned with that text. Both are worth knowing for anyone giving a Softanza graph to a language model.",
    "developer": "The model proposes and an exact tool decides. Keep that order when a fast learned predictor stands in for a slow calculation, and compare the learned search with a simple one that has the same number of tries.",
    "learner": "A graph is points joined by lines. To write it as one line of text you walk through it, open a bracket at each branch, and put the same mark at the two ends of a loop. Chemists have written molecules this way since the 1980s."
  },
  "areas": ["softanza", "foundry"],
  "domains": ["models", "devices"],
  "concerns": ["correctness", "speed"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "NILES: A Circuit Language for Foundation Models in Generative Physical Design", "url": "https://arxiv.org/abs/2612.36133", "by": "Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["circuits", "graph", "representation", "chip-design", "diffusion"]
}
```

## What happened

A chip is made of millions of small ready-made circuits, called **cells**. Each cell exists in several versions: a
stronger one is faster, and it takes more power and space. Choosing the version of every cell, so that signals arrive
in time at the least cost, is called **sizing**. Exact tools calculate the effect of each choice, and they are slow.

Arash Hassibi, Pouria Mistani and Soheil Nazar Shahsavani published a paper on 2026-12-22, for work done at Synopsys,
a maker of chip design software. It brings two things:

1. **NILES, a way to write a circuit as text.** The writer walks through the circuit from one point to the next. A
   bracket opens at each branch, and a pair of `#` signs closes a loop. Beside each sign, aligned tracks carry its
   links and its physical values. The same grammar describes the inside of a cell, a wire, and a group of cells.
2. **NILESformer, three models that read this text.** Together they predict time, power and area, and propose the
   version of each cell.

| what was measured | result |
|---|---|
| error on the arrival time of a signal, median | 0.29 picosecond, about 1% of the delay |
| best choice found, by the models' own measure | about 98% of the cases small enough to try every choice |
| speed | 666 choices a second on four A100 graphics cards |
| limits tightened by 10%, then checked by the commercial tool | 67 to 71% of the cases repaired |

**How far these figures reach.** All the data come from one 7-nanometre block and one library of cells, and the tests
use parts of that block kept out of training. "Best choice" means best by the models' own prediction; the last row is
the one an outside tool confirmed.

**Where the learned method earns its place.** The authors also tried a plain search that changes one cell at a time and
keeps each improvement. The number of tries decides the comparison:

| tries for each case | learned method | plain search |
|---|---|---|
| about 77 | 99.2% | 99.2% |
| about 34 | 97.7% | 70.8% |

With many tries the plain search is as good. With few, the learned method is far ahead, and its advantage in time
grows with the number of cells.

## Why it matters to Softanza

Softanza works with graphs in many places, and language models read text. This paper gives a tested example of the
bridge between them: one grammar for branches and loops, and the values in tracks beside the signs.

It also follows a rule Softanza holds: the model proposes, and an exact calculation decides. In the paper's test with
limits on the first cell alone, the models expected 77.7% of the cases to succeed, and the exact tool confirmed 70.9%.
That difference is why the last word belongs to the tool.

## What we do

- Keep the grammar as a reference for writing a graph as text.
- Look again by 2027-06-25, for results on other designs.

## Sources

- Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani,
  [NILES: A Circuit Language for Foundation Models in Generative Physical Design](https://arxiv.org/abs/2612.36133),
  arXiv 2612.36133, 2026-12-22. Radar read the main sections of the paper.
