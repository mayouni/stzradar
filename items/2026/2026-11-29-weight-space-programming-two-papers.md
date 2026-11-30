# Weight-space programming, two papers on: programs that install a capability into a trained network and carry over to retrained ones, and a 0.8B model that edits its own weights where random search often does as well

```json
{
  "id": "2026-11-29-weight-space-programming-two-papers",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Weight-space programming, two papers on: programs that install a capability into a trained network and carry over to retrained ones, and a 0.8B model that edits its own weights where random search often does as well",
  "kind": "paper",
  "summary": "Two papers of November 2026 extend weight-space programming, in which a language model writes programs that read and change a network's weights. WeightCode (arXiv 2611.25476) has a frozen language model write weight programs that install new computations with no gradient training: unseen command compositions go from 0% to 99.8% exact match, four programs add 8.84 to 17.62 points on ImageNet robustness while clean accuracy holds, and ten programs rerun on five independently trained Vision Transformers keep 83 to 110% of their gains, where copying the fixed edits gives almost nothing. Self-WSP (arXiv 2611.28833) lets Qwen3.5-0.8B edit its own weights: GSM8K rises from 11.8% to 62.2%, sometimes by changing 16 parameters, and the authors report that random search sometimes performs comparably.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "learner": "A program that computes an edit from a network's own weights carries to another network. A list of changed numbers belongs to the one network it was made for.",
    "maintainer": "Softanza's weight-space governance note puts every edit before a court. Self-WSP supplies the floor that court needs: an edit found by reasoning is kept when it beats an edit found by random search at the same budget."
  },
  "areas": ["aicha"],
  "domains": ["models"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "add to the weight-space court a random-search floor at equal budget, and judge a weight edit by rerunning its program on a second trained network of the same shape", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming", "url": "https://arxiv.org/abs/2611.25476", "by": "Bo Li and ten co-authors", "read": "2026-11-29"},
    {"title": "Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?", "url": "https://arxiv.org/abs/2611.28833", "by": "Guoming Ling, Shanshan Zhong, Kaixuan Zhang, Zhongzhan Huang", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["weight-space-programming", "model-editing", "small-models", "self-improvement", "robustness"]
}
```

## What happened

Weight-space programming treats a trained network's weights as something a program can read, build and change. Two
papers published within days of each other take it in two directions.

**WeightCode** uses a frozen language model to write executable weight programs. A program reads the existing
weights and task knowledge, then installs a new computation, with no gradient training; once installed, the
capability runs without the language model. The authors report:

- from a grammar or eight demonstrations, command compositions the network had never produced go from 0% to 99.8%
  exact match, and a new pickup action from 0% to 98.4% success, with the original capabilities kept;
- on ImageNet, four weight programs gain 8.84 to 17.62 points net while clean accuracy holds, ahead of the best of
  eight fine-tuning methods under matched examples and checks;
- **the program carries over, the edit stays home**: rerun on five independently trained Vision Transformers with
  no further language-model call, ten programs keep 83 to 110% of their gains on average, while copying their
  fixed weight edits gives negligible gains;
- programs stack: six written for an already edited network add 5.23 to 14.50 points of contrast robustness and
  keep the gain installed before.

**Self-WSP** applies the idea to the editor itself. Qwen3.5-0.8B reads its own weights, proposes an edit, and
continues with the edited weights as both solver and editor. Self-edits raise GSM8K from 11.8% to 62.2% and MATH500
from 7.0% to 32.2%, sometimes by changing 16 parameters. The authors then test their own result: on GSM8K, random
search at the same budget matches self-editing (32.8% against 31.9% in the compared setting), while on MATH500
self-editing reaches 17.3% where random search at that budget finds nothing. Their conclusion is that the model
shows little understanding of the edits it makes.

## Why it matters to Softanza

Softanza wrote a design note on weight-space governance on November 5, after the first paper of this line: a
weight is a number, a layer is a matrix, and the library's pattern family names shapes in both, so a change to a
model can be named and put before a court. That note is on the library's main branch and was read again on
November 29 for this entry.

The two papers give that court two concrete rules. From Self-WSP: a reasoned edit earns its place by beating
random search at equal budget, since search alone already finds large gains in a small model. From WeightCode: the
unit to judge is the program, and the test of a program is a second network. A program that computes its edit from
the weights it finds is a reusable tool; a table of changed weights is tied to one file.

## What we do

- Propose to the intelligence side the random-search floor and the second-network test for its weight-space court.
- Look again by 2027-02-28.

## Sources

- Bo Li and ten co-authors,
  [WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476),
  arXiv 2611.25476, read 2026-11-29 at its abstract and introduction.
- Guoming Ling, Shanshan Zhong, Kaixuan Zhang and Zhongzhan Huang,
  [Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833),
  arXiv 2611.28833, read 2026-11-29 at its abstract and its comparison with random search. The figures in both are
  the authors' own.
