# Looped ConvNeXt: a small vision model that reuses its layers beats a looped transformer, and pays in calculation

```json
{
  "id": "2026-12-25-looped-convnext",
  "date": "2026-12-25",
  "updated": "2026-12-29",
  "title": "Looped ConvNeXt: a small vision model that reuses its layers beats a looped transformer, and pays in calculation",
  "kind": "paper",
  "summary": "A paper of 2026-12-22 compares two ways to build a vision model that runs the same layers several times. The first uses convolution, a filter that looks at a small neighbourhood; the second uses attention, where every part of the image looks at every other. At about 12 million weights and 10 billion operations for each image, the looped convolution model names the right object in 81.53% of the pictures, the looped transformer in 79.50%. Against ordinary convolution models of the same size, the loop gains 0.2 to 1.1 points and costs 3 to 8 times more calculation. A loop saves memory and spends time, so it suits a device short of memory more than a computer short of speed. An appendix adds a second lesson: with half of the picture hidden, moving the hidden squares by a few pixels takes the transformer from 83% to 61% of its normal accuracy and leaves the convolution model at 89%. Two models with close scores can fail on different pictures.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza's small vision models are convolution models, and this result supports that family. On an ordinary processor calculation is the limit, so the looped version is a choice for devices where the size of the model file decides.",
    "developer": "Read two columns before choosing a small model: the number of weights and the number of operations. A model with the same weights can need eight times the operations for almost the same result. Then test it on your own pictures moved by a few pixels, blurred and partly hidden: one score hides these differences.",
    "learner": "A filter that sees only its neighbours can still learn about the whole picture: apply it again and again, and each time the neighbours have themselves seen farther. News travels through a crowd the same way."
  },
  "areas": ["softanza", "foundry"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Beside the score of a vision model, record how often it keeps its answer when the same test picture is moved, partly hidden or blurred.",
      "state": "routed",
      "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "ConvNets Beat Transformers in Parameter-Matched Looped Vision Models", "url": "https://arxiv.org/abs/2612.37755", "by": "Chaohao Yang, Jin Hong Moon, Anand Bhattad", "read": "2026-12-25"},
    {"title": "Looped ConvNeXt, project page", "url": "https://looped-convnext.github.io/", "by": "Chaohao Yang, Jin Hong Moon, Anand Bhattad", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["vision", "convnext", "looped-models", "small-models", "image-classification", "robustness"]
}
```

## What happened

A vision model is a stack of layers, and each layer normally has its own weights. A **looped** model learns few layers
and runs them several times, so its file is smaller. Until now most of this work used transformers.

Chaohao Yang, Jin Hong Moon and Anand Bhattad asked whether transformers are the right choice for loops. They compared:

- **convolution**: a small filter that looks only at the neighbours of each point;
- **attention**, the heart of a transformer: every part of the image looks at all the others at once.

Attention sees far in one step. A repeated filter sees farther at each pass, because its neighbours have already
seen theirs. After several passes, it reaches the whole image too.

The test names the main object in a photograph, on the ImageNet collection:

| looped model | weights | operations for one image | right answers |
|---|---|---|---|
| convolution, 4 passes | 11.87 million | 9.75 billion | 81.53% |
| transformer, 6 passes | 11.40 million | 10.11 billion | 79.50% |

The convolution model was also ahead when both learned from images without labels, and when both generated images.

**The comparison with ordinary models.** The paper also sets its looped models beside ordinary convolution models of
about the same size:

| size | ordinary model | looped model | operations |
|---|---|---|---|
| about 3.6 million weights | 76.2% | 76.37% | 8 times more |
| about 5.4 million | 78.0% | 79.14% | 5.6 times more |
| about 9.3 million | 79.7% | 79.89% | 3.3 times more |
| about 15.5 million | 81.2% | 82.17% | 3.8 times more |

So the loop wins clearly against a looped transformer, and by little against an ordinary convolution model. The paper
counts operations; the time on a real machine depends on the hardware.

**Two practical results.** An existing model can be made to run some of its stages twice, then trained further: one
small model gained 0.64 points for twice the calculation. And one looped model, stopped a pass early, lost 0.04 points
while saving about 11% of the operations.

## When the picture is damaged

*Added on December 29, 2026, after a post that asked whether attention is really better than convolution.*

A transformer first cuts the picture into small squares, always at the same places. The authors hid half of the
picture under grey squares, in two ways: squares that match the model's own cuts, then the same squares moved so that
they fall across the cuts. The table gives the share of its normal accuracy that each model keeps:

| damage | convolution | transformer |
|---|---|---|
| half hidden, squares on the cuts | 88% | 83% |
| half hidden, squares moved | 89% | 61% |
| blurred | 41% | 55% |
| made of large pixels | 59% | 70% |
| noise added | 77% | 81% |

The post shows 48.4% and 72.4% of right answers for the moved squares. These numbers follow from the paper: 61% of
79.4%, and 89% of 81.3%. The other rows complete the picture: the transformer resists blur, large pixels and noise
better. Each family has its own weak side.

**Why the move matters.** When the squares match the cuts, half of the transformer's pieces are intact. When they are
moved, almost every piece is partly grey. A convolution slides its small filter over the whole picture, so a move changes little for it.
The post offers this explanation as a possibility, and Radar finds it reasonable; the paper reports the measurement alone.

## Radar tried it on Softanza's own models

Softanza runs both families on an ordinary computer: MobileNetV3, a convolution model that names objects, and SigLIP2,
a transformer that turns a picture into numbers for search and free labels. Radar took 60 photographs, hid half of each under
squares of 16 pixels, then moved the squares by 8 pixels.

| 60 photographs | squares on the cuts | squares moved |
|---|---|---|
| MobileNetV3 still finds its first answer among its five best | 23 | 24 |
| SigLIP2 keeps its answer, among 20 labels | 44 | 37 |
| SigLIP2, average closeness to the numbers of the whole photograph (1 is identical) | 0.860 | 0.787 |

The two rows of answers use different questions, so they compare each model with itself only. The last row is the
clearest: the moved squares took SigLIP2 farther from the original in 57 photographs of 60. The effect in the paper
appears in models that Softanza uses every day, and a program of 70 lines was enough to see it.

## Why it matters to Softanza

Softanza's models that classify a picture, find objects and find faces are small convolution models, made to run on an
ordinary computer. This paper gives one more reason to keep that family.

It also helps read the many announcements of looped models. A loop exchanges memory for calculation. On a computer
without a graphics card, calculation is usually the limit, and an ordinary model of the same size is the better
bargain. On a very small device, where the model file must be tiny, the loop becomes interesting.

The mask test adds a habit: one score on clean pictures says little about a photograph taken by hand, badly framed or partly
covered. The same test pictures, moved, hidden and blurred by the program itself, give this information at no cost
in new photographs or new labels.

## What it prepares for later

A camera on a robot, or a page scanned slightly to one side, sends exactly such pictures. A model chosen for these uses
can then carry two figures: how often it is right, and how often it keeps its answer when the picture moves. Two models with
different weak sides can also check each other.

## What we do

- RADAR-MOVEDPICTURE-01, to the intelligence desk: record this second figure beside the first.

- Keep the present family of vision models.
- Look again by 2027-06-25, for times measured on ordinary processors.

## Sources

- Chaohao Yang, Jin Hong Moon, Anand Bhattad,
  [ConvNets Beat Transformers in Parameter-Matched Looped Vision Models](https://arxiv.org/abs/2612.37755),
  arXiv 2612.37755, 2026-12-22. Radar read the main sections and Appendix D, and measured Softanza's own models, on Haro 0.97.2; the paper's models were left aside.
- The [project page](https://looped-convnext.github.io/), which links the code and the trained models.
