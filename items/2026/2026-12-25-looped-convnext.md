# Looped ConvNeXt: a small vision model that reuses its layers beats a looped transformer, and pays in calculation

```json
{
  "id": "2026-12-25-looped-convnext",
  "date": "2026-12-25",
  "title": "Looped ConvNeXt: a small vision model that reuses its layers beats a looped transformer, and pays in calculation",
  "kind": "paper",
  "summary": "A paper of 2026-12-22 compares two ways to build a vision model that runs the same layers several times. The first uses convolution, a filter that looks at a small neighbourhood; the second uses attention, where every part of the image looks at every other. At about 12 million weights and 10 billion operations for each image, the looped convolution model names the right object in 81.53% of the pictures, the looped transformer in 79.50%. Against ordinary convolution models of the same size, the loop gains 0.2 to 1.1 points and costs 3 to 8 times more calculation. A loop saves memory and spends time, so it suits a device short of memory more than a computer short of speed.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza's small vision models are convolution models, and this result supports that family. On an ordinary processor calculation is the limit, so the looped version is a choice for devices where the size of the model file decides.",
    "developer": "Read two columns before choosing a small model: the number of weights and the number of operations. A model with the same weights can need eight times the operations for almost the same result.",
    "learner": "A filter that sees only its neighbours can still learn about the whole picture: apply it again and again, and each time the neighbours have themselves seen farther. News travels through a crowd the same way."
  },
  "areas": ["softanza", "foundry"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "ConvNets Beat Transformers in Parameter-Matched Looped Vision Models", "url": "https://arxiv.org/abs/2612.37755", "by": "Chaohao Yang, Jin Hong Moon, Anand Bhattad", "read": "2026-12-25"},
    {"title": "Looped ConvNeXt, project page", "url": "https://looped-convnext.github.io/", "by": "Chaohao Yang, Jin Hong Moon, Anand Bhattad", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["vision", "convnext", "looped-models", "small-models", "image-classification"]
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

## Why it matters to Softanza

Softanza's models that classify a picture, find objects and find faces are small convolution models, made to run on an
ordinary computer. This paper gives one more reason to keep that family.

It also helps read the many announcements of looped models. A loop exchanges memory for calculation. On a computer
without a graphics card, calculation is usually the limit, and an ordinary model of the same size is the better
bargain. On a very small device, where the model file must be tiny, the loop becomes interesting.

## What we do

- Keep the present family of vision models.
- Look again by 2027-06-25, for times measured on ordinary processors.

## Sources

- Chaohao Yang, Jin Hong Moon, Anand Bhattad,
  [ConvNets Beat Transformers in Parameter-Matched Looped Vision Models](https://arxiv.org/abs/2612.37755),
  arXiv 2612.37755, 2026-12-22. Radar read the main sections and ran none of the models.
- The [project page](https://looped-convnext.github.io/), which links the code and the trained models.
