# Weight-space programming, two new papers: programs that add a capability to a trained network and work again on networks trained separately, and a model of 0.8 billion weights that edits its own weights, where random search often does as well

```json
{
  "id": "2026-11-29-weight-space-programming-two-papers",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Weight-space programming, two new papers: programs that add a capability to a trained network and work again on networks trained separately, and a model of 0.8 billion weights that edits its own weights, where random search often does as well",
  "kind": "paper",
  "summary": "Two papers of November 2026 extend weight-space programming, in which a language model writes programs that read and change a network's weights, the numbers it learned in training. WeightCode (arXiv 2611.25476) has a language model that is itself left unchanged write weight programs that add new computations to another network with no training: combinations of commands the network had never produced go from 0% to 99.8% exactly right, four programs add 8.84 to 17.62 points of robustness on ImageNet, a standard set of images, while accuracy on the original images holds, and ten programs run again on five Vision Transformers (image networks) trained separately keep 83 to 110% of their gains, where copying the fixed changes gives almost nothing. Self-WSP (arXiv 2611.28833) lets the model Qwen3.5-0.8B edit its own weights: its score on GSM8K, a test of school arithmetic problems, rises from 11.8% to 62.2%, sometimes by changing 16 parameters, and the authors report that random search, trying random changes and keeping those that score better, sometimes does comparably well.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "learner": "A program that computes an edit from a network's own weights carries over to another network. A list of changed numbers belongs to the one network it was made for.",
    "maintainer": "Softanza's design note on weight-space governance puts every edit of a model's weights before a court, a bench that tests each change. Self-WSP supplies the minimum that court needs: an edit found by reasoning is kept when it does better than an edit found by random search with the same amount of trying."
  },
  "areas": ["aicha"],
  "domains": ["models"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "add to the weight-space court a minimum set by random search with the same amount of trying, and judge a weight edit by running its program again on a second trained network of the same shape", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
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

A trained neural network is a large set of numbers, its weights (also called parameters), learned during training;
they decide what the network computes. Weight-space programming treats those weights as something a program can read,
build and change directly, without training. Two papers published within days of each other take it in two
directions.

**WeightCode** uses a language model, itself left unchanged, to write weight programs that can be run. A program reads
the existing weights and what is known of the task, then adds a new computation to the network, with no gradient
training (the usual method, which adjusts the weights a little at a time from examples). Once added, the capability
runs without the language model. The authors report:

- from a grammar or eight examples, combinations of commands the network had never produced go from 0% to 99.8%
  exactly right, and a new action of picking up an object from 0% to 98.4% success, with the original capabilities
  kept;
- on ImageNet, a standard set of images for testing image networks, four weight programs gain 8.84 to 17.62 points of
  robustness (accuracy on altered images) while accuracy on the original images holds. This is ahead of the best of
  eight fine-tuning methods (methods that train an existing network further) given the same examples and checks;
- **the program works again on other networks, the copied change does not**: run again on five Vision Transformers, a
  common design of image network, trained separately and with no further call to the language model, ten programs
  keep 83 to 110% of their gains on average, while copying their fixed changes to the weights gives negligible gains;
- programs can be added one after another: six written for a network already edited add 5.23 to 14.50 points of
  robustness to changes of contrast, and keep the gain added before.

**Self-WSP** applies the idea to the model that writes the edits. Qwen3.5-0.8B, a language model of 0.8 billion
weights, reads its own weights, proposes an edit, and continues with the edited weights both to solve problems and to
edit again. Self-edits raise its score on GSM8K, a test of school arithmetic problems, from 11.8% to 62.2%, and on
MATH500, a test of harder mathematics problems, from 7.0% to 32.2%, sometimes by changing 16 parameters. The authors
then test their own result against random search, which tries random changes and keeps those that score better. On
GSM8K, random search with the same amount of trying matches self-editing (32.8% against 31.9% in the compared setting),
while on MATH500 self-editing reaches 17.3% where random search with that amount finds nothing. Their conclusion is that
the model shows little understanding of the edits it makes.

## Why it matters to Softanza

Softanza wrote a design note on weight-space governance on November 5, after the first paper of this line of research.
The note's reasoning: a weight is a number, a layer of a network is a table of numbers (a matrix), and the library's
pattern family, its tools for naming shapes in data, names shapes in both; so a change to a model can be named and put
before a court, a bench that tests each change before it is kept. That note is on the library's main branch and was
read again on November 29 for this entry.

The two papers give that court two concrete rules. From Self-WSP: an edit found by reasoning is kept only when it does
better than random search with the same amount of trying, since search alone already finds large gains in a small
model. From WeightCode: the thing to judge is the program, and the test of a program is a second network. A program
that computes its edit from the weights it finds is a tool that can be used again; a table of changed weights belongs
to one file.

## What we do

- Propose to the intelligence part of the library the random-search minimum and the second-network test for its
  weight-space court.
- Look again by 2027-02-28.

## Sources

- Bo Li and ten co-authors,
  [WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476),
  arXiv 2611.25476, read 2026-11-29 at its abstract and introduction.
- Guoming Ling, Shanshan Zhong, Kaixuan Zhang and Zhongzhan Huang,
  [Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833),
  arXiv 2611.28833, read 2026-11-29 at its abstract and its comparison with random search. The figures in both are
  the authors' own.
