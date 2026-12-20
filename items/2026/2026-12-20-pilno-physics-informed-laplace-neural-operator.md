# PILNO: a neural operator that learns a differential equation from 27 examples by also being graded on the equation itself

```json
{
  "id": "2026-12-20-pilno-physics-informed-laplace-neural-operator",
  "date": "2026-12-20",
  "title": "PILNO: a neural operator that learns a differential equation from 27 examples by also being graded on the equation itself",
  "kind": "paper",
  "summary": "Kim, Cao, Shin, Lee, Karniadakis and Choi published the Physics-Informed Laplace Neural Operator (PILNO) in the Journal of Computational Physics, volume 566 (December 2026), first posted on arXiv on 2026-02-13. A neural operator is a network that maps one function to another, used as a fast stand-in for a solver of partial differential equations (PDEs). PILNO trains it on two signals: the solved examples, and how far its answers break the equation, its boundary conditions and its initial conditions (the residuals). It adds unlabelled 'virtual inputs' over a wide range of frequencies, which need no solved answer, and weights early times more for equations that change in time. On Burgers' equation, Darcy flow, a reaction-diffusion system and a forced KdV equation, it is more accurate than purely data-trained models with 27 or fewer solved examples, varies less from run to run, and holds better on inputs unlike its training data.",
  "stance": "learn",
  "relevance": "low",
  "level": "info",
  "audiences": ["learner", "maintainer"],
  "notice": {
    "learner": "A solution of an equation can be checked by putting it back into the equation: what is left over, the residual, should be zero. PILNO trains on that residual, so the equation supervises where no solved example exists.",
    "maintainer": "Softanza's mathematics plane compares its numerical results with reference answers. The residual is a second, independent check that needs no reference: put the answer back into the equation and measure what is left."
  },
  "areas": ["softanza"],
  "domains": ["models", "code"],
  "concerns": ["correctness"],
  "actions": [
    { "area": "stzlib.math", "do": "give each differential-equation solver the mathematics plane builds (RK45 first) a residual check beside its reference comparison: put the computed solution back into the equation and report the largest residual, an independent measure that needs no reference answer", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-20" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Physics-Informed Laplace Neural Operator for Solving Partial Differential Equations (arXiv 2602.12706)", "url": "https://arxiv.org/abs/2602.12706", "by": "Heechang Kim, Qianying Cao, Hyomin Shin, Seungchul Lee, George Em Karniadakis, Minseok Choi", "read": "2026-12-20" },
    { "title": "Journal of Computational Physics 566 (2026) 115291", "url": "https://doi.org/10.1016/j.jcp.2026.115291", "by": "Elsevier", "read": "2026-12-20" }
  ],
  "review_by": "2027-06-20",
  "tags": ["neural-operator", "physics-informed", "pde", "scientific-ml", "residual"]
}
```

## What happened

A neural operator is a neural network that maps one function to another, for example the starting state of a fluid
to its state a second later. Trained on solved examples, it answers in milliseconds where a numerical solver of
partial differential equations (PDEs) takes much longer. Trained on examples alone, it needs many of them and does
poorly on inputs unlike its training data.

The paper, published in the Journal of Computational Physics in December 2026 by a group that includes George Em
Karniadakis, one of the originators of physics-informed neural networks, builds on the Laplace Neural Operator (LNO)
and adds three things:

- **Physics in the loss.** Besides the error on solved examples, training measures how far the network's answer
  breaks the equation, its boundary conditions and its initial conditions. These left-over amounts are the residuals.
- **Virtual inputs.** A large set of input functions over a wide range of frequencies, with no solved answer. The
  residuals alone grade the network on them, which targets inputs outside the training data.
- **Causal weighting.** For equations that change in time, early times weigh more, so errors do not build up from a
  wrong start.

It also changes the LNO's structure (an "Advanced LNO" whose steady part uses Fourier multipliers, as in the Fourier
Neural Operator). On four benchmarks, Burgers' equation, Darcy flow, a reaction-diffusion system and a forced KdV
equation, PILNO is more accurate with 27 or fewer solved examples, varies less between random seeds, and generalises
better to unfamiliar inputs than models trained on data alone.

## Why it matters to Softanza

Softanza does not train neural operators. The idea underneath is the useful part: an equation checks its own
solutions. Softanza's mathematics plane tests its numerical code against reference answers (NumPy and exact rational
arithmetic). For differential equations, the residual gives a second check that needs no reference: put the computed
solution back into the equation and measure what is left. Two independent measurements of one truth are what
Softanza's guards ask for.

## What we do

- Propose to the mathematics desk a residual check for each differential-equation solver it builds, RK45 first.
- Look again by 2027-06-20.

## Sources

- Kim, Cao, Shin, Lee, Karniadakis and Choi,
  [Physics-Informed Laplace Neural Operator for Solving Partial Differential Equations](https://arxiv.org/abs/2602.12706),
  arXiv 2602.12706 (v2, 2026-08-13), abstract read 2026-12-20; published as
  [Journal of Computational Physics 566 (2026) 115291](https://doi.org/10.1016/j.jcp.2026.115291).
- First seen in a LinkedIn post by Bora Duman, 2026-12-20.
