# PixRenderer: a scene of grey blocks becomes a finished video, while the blocks still move

```json
{
  "id": "2026-12-27-pixrenderer-grey-shapes-to-video",
  "date": "2026-12-27",
  "title": "PixRenderer: a scene of grey blocks becomes a finished video, while the blocks still move",
  "kind": "release",
  "summary": "PixRenderer, by Guian Fang, Mike Zheng Shou and colleagues, turns a simple moving scene (grey blocks, a line drawing, a stick figure) into a realistic video, in the look that a sentence or a first picture asks for. The code and the model were released on 25 December 2026 under Apache 2.0. The figure in the news, 25.65 pictures a second, belongs to two graphics cards and an engine that the authors will release later. On one card the paper reports 5.83 pictures a second and 21 GiB of memory. The lasting idea is the division of work: a program decides where everything is, and the model decides how it looks.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["learner", "developer", "maintainer"],
  "notice": {
    "learner": "You place the shapes and their movement; the model paints them. Knowing how to build a clear, simple scene becomes a useful skill.",
    "developer": "Read a speed together with the machine behind it. Here, 25.65 pictures a second asks for two cards; one card gives 5.83, and a wait of 1.71 seconds for each group of 12.",
    "maintainer": "Softanza draws exact 3D scenes. Such a scene is the kind of structure this model takes as its input, so the two can meet through a sequence of pictures."
  },
  "areas": ["softanza", "atelier"],
  "domains": ["models", "interfaces"],
  "concerns": ["speed", "cost", "trust"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "PixRenderer: VAE-Free Streaming Generative Reference Rendering", "url": "https://arxiv.org/abs/2612.41443", "by": "Guian Fang, Dongyue Lu, Shengju Qian and colleagues", "read": "2026-12-27"},
    {"title": "PixRenderer, code", "url": "https://github.com/Enderfga/PixRenderer", "by": "Guian Fang and colleagues", "read": "2026-12-27"},
    {"title": "PixRenderer, model card", "url": "https://huggingface.co/Enderfga/PixRenderer", "by": "Guian Fang and colleagues", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["video", "generation", "3d", "rendering", "streaming", "open-weights"]
}
```

## What happened

To make a realistic film from a 3D scene, one usually models every surface, every light and every shadow. PixRenderer takes
another way. You give it a **structure**, a simple moving picture of the scene: grey blocks for the houses, a stick figure
for the person. You add a sentence, and a first picture if you wish. The model paints the video over the structure.

It works by groups of 12 pictures, while the scene is still being produced, so a game or a simulator can feed it as it
runs. Its memory stays the same size however long the video lasts.

## What is new inside

Most video models work on a compressed form of the picture, and a large network turns that form into pixels at the end. Once
the other steps were made fast, this conversion became the slowest part. PixRenderer replaces it, at both ends, with two
small networks. At its end, the paper measures a conversion 25.7 times faster.

A second gain is less visible. The input network was trained on scenes whose colours were changed at random, so it learned to
follow the shapes and leave the colours to the sentence.

## Which speed for which machine

| | pictures a second | what it asks for |
|---|---|---|
| in the paper, on two cards | 25.65 | an engine with 8-bit weights, to be released later |
| in the paper, on one card | 5.83 | 21 GiB of graphics memory |
| the released program | one group of 12 at a time | a card with 24 GB, and about 21 GB to download |

A film shows 24 pictures a second. So one card prepares a video in about four times its length, and two cards follow it live.

## Before using it in a product

The code and the model are under Apache 2.0. The model card adds that about half of the training clips are public, and that
the others come from sources whose terms limit use to research or forbid passing them on. A company reads both lines.

The details are imagined, too. In a game this is the aim. In the picture of a building offered to a client, a window or a
tree may appear that the plan does not hold, so the exact drawing travels with the video.

## Why it matters to Softanza

Softanza draws 3D scenes in which every position is exact and declared. This is the part that such a model needs from
others. The two roles fit together: the program holds the truth of the scene, and the model gives it an appearance.

The cards it asks for are larger than those of an ordinary computer, which is where Softanza works. Smaller models of this
family are the event to wait for.

## What we do

- Follow the release of the faster engine and the arrival of smaller models.
- Look again by 2027-06-27.

## Sources

- Guian Fang and colleagues, [the paper](https://arxiv.org/abs/2612.41443), arXiv 2612.41443.
- [The code](https://github.com/Enderfga/PixRenderer) and [the model card](https://huggingface.co/Enderfga/PixRenderer),
  read 2026-12-27.
- First seen in a LinkedIn post by Javier Medel, 2026-12-26.
