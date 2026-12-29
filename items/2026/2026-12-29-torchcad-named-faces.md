# TorchCAD: a drawing tool that can say how far a part must move

```json
{
  "id": "2026-12-29-torchcad-named-faces",
  "date": "2026-12-29",
  "title": "TorchCAD: a drawing tool that can say how far a part must move",
  "kind": "release",
  "summary": "Three researchers at ETH Zurich published TorchCAD 0.1.0, open software for describing mechanical parts as text. It brings two ideas together. Every face keeps the name it had in the description, even when a dimension changes, so a rule such as 'the bottom of the cap touches the top of the plate' stays true to its subject. And each check gives a direction as well as an answer: how much is wrong, and which way to move to repair it. Radar tried the second idea with Softanza's own function tool: a part that had to move away from its neighbour found its place in one step, where trying and checking took fifteen. This is a first version, described in a paper that awaits review by other researchers.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When a check fails, return how much it failed and in which direction, beside yes or no. A person, a program or an agent can then repair it without guessing.",
    "learner": "A gradient is the answer to a simple question: if I move this a little, does the error grow or shrink, and how fast? With it, a computer can walk toward a solution.",
    "maintainer": "Tie a rule to the name a thing has in its description, never to its number in a list. The number changes when the design changes."
  },
  "areas": ["softanza", "agents", "zindara"],
  "domains": ["code", "devices", "learning"],
  "concerns": ["correctness", "clarity"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "TorchCAD: A Differentiable Implicit Geometry Kernel", "url": "https://arxiv.org/abs/2612.37246", "by": "Tim Aebersold, Gerhard Bräunlich, Mark Fuge", "read": "2026-12-29"},
    {"title": "TorchCAD, the repository", "url": "https://github.com/IDEALLab/TorchCAD", "by": "IDEALLab, ETH Zurich", "read": "2026-12-29"},
    {"title": "TorchCAD, the documentation", "url": "https://torchcad.ideal.ethz.ch/", "by": "IDEALLab, ETH Zurich", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["cad", "geometry", "gradient", "named-faces", "declarative", "agents"]
}
```

## What happened

A **CAD** program is what engineers use to draw parts. Its heart, the **geometry kernel**, calculates the shapes: joining, cutting, measuring.

Most kernels store a part as a list of faces and edges. That is exact, and it has an old weakness: change one dimension, and the list may be numbered again. A rule attached to "face 7" may then speak of another
face, without a warning. Engineers call it the persistent naming problem.

TorchCAD stores the part as a formula instead. For any point in space, the formula says whether the point is inside the part or outside, and roughly how far from its surface.
The part is written as a short text: a plate, a cylinder, and "join them".

## The two ideas

**A face is known by where it comes from.** In `plate/top`, the name says which piece of the description made the face. The dimension may change, a hole may cut the face, the name remains.

**A check gives a direction.** An ordinary check says "these two parts collide". This one says by how much, and how that amount changes when each dimension moves. This is a **gradient**, and it
allows a program to correct the design step by step.

The authors show it on three cases: choosing the loosest manufacturing tolerances that still work, shaping cooling channels, and designing a hatch through which a robot can insert a battery and other pieces.

## What to know before using it

- It is version 0.1.0, and the paper is a preprint. The authors announce fuller measurements, including a comparison of speed with ordinary kernels, for a later version.
- Rounded and bevelled edges, common on real parts, are for later too. The authors call this a major limitation.
- The call that evaluates the rules returns the errors. Solving them is the work of an optimiser, which the user adds in a few lines.
- Very thin details can be lost when the calculation grid is coarse; the program gives a warning.
- The licence is LGPL, version 3 or later: a program may use the library, and changes to the library itself stay open.

## Radar tried the idea

Softanza can already give the exact gradient of a formula, with `GradientAt`. Radar wrote one formula: how much space is lacking between a round post and a rectangular part, when 1 mm must remain free.

| start of the post | space lacking | after one step |
|---|---|---|
| beside the part | 3 mm | 0: moved 3 mm to the side |
| near a corner | 2.39 mm | 0: moved diagonally, away from the corner |
| inside the part | 11 mm | 0: moved out by the nearest side |

Trying and checking, halving the distance each time, took 15 checks for the first line, and stopped within half a thousandth of a millimetre.

The test also showed why the choice of formula matters. If you measure the shared width of two bars, the answer when one lies fully inside the other is "10, and moving changes nothing". The collision is
real and there is no direction to follow. TorchCAD's authors met the same trap, and they add the depth of the deepest point to their measure.

## Why it matters to Softanza

Softanza favours descriptions: say what a thing is, and let the engine calculate. TorchCAD shows two habits that make a description strong, in any field:

- **attach a rule to a name**, so that it survives a change;
- **let a failed check say how much and which way**, so that the next step is known.

The second one is valuable for agents. An agent that hears only "refused" tries again at random. An agent that hears "3 mm too close on the left" repairs it at once. The same holds for a budget exceeded or a text too long for its box.

## What it prepares for later

A box, a part or a page could be described in a few lines, with rules between named pieces, and the engine could propose the smallest change that satisfies them all.

For learners, a post to move away from a wall is a fine first picture of what a gradient is.

## What we do

- Keep the two habits for the checks Softanza writes.
- Look again by 2027-06-29, for rounded edges and for the announced measurements of speed.

## Sources

- Tim Aebersold, Gerhard Bräunlich and Mark Fuge, [TorchCAD: A Differentiable Implicit Geometry Kernel](https://arxiv.org/abs/2612.37246), 22 December 2026.
- [The repository](https://github.com/IDEALLab/TorchCAD) and [the documentation](https://torchcad.ideal.ethz.ch/). Radar read them; the test above is Radar's own, on Haro 0.97.2.
