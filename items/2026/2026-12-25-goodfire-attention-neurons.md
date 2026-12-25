# Goodfire makes a language model's attention readable: small units with a meaning, inside the model that answers

```json
{
  "id": "2026-12-25-goodfire-attention-neurons",
  "date": "2026-12-25",
  "title": "Goodfire makes a language model's attention readable: small units with a meaning, inside the model that answers",
  "kind": "paper",
  "summary": "Goodfire, a research company that studies how AI models work inside, changed an open language model of 26 billion weights so that its attention, the part that decides which earlier words to look at, is made of small units called neurons. Many of these units have a meaning a person can recognise when they fire strongly: one for closing brackets looks for one for opening brackets. The changed model stays within about 2 points of the original on four of eight tests, and loses 4.8 and 8.6 points on two difficult ones. In a blind test on a smaller model, a reader predicted from a description when a unit fires with a score of 86% on its strongest cases and 65% on typical ones, where chance gives 50%. Goodfire calls its evidence moderate and promising.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "The gain is that the units studied are the ones the model uses to answer, so an explanation is about the real model and not about a copy. For Softanza, a reliable explanation still comes from rules that can be followed step by step; this research is worth following for the models it runs beside them.",
    "developer": "When a tool explains a model, ask two questions: does it describe the model itself or a copy trained to resemble it, and how good is the description on ordinary cases, beyond the best examples shown?",
    "learner": "Attention is how a language model decides which earlier words matter for the next one. In 'the bat had a broken ...', it looks back at the word before 'bat' to choose between a wing and a handle."
  },
  "areas": ["softanza", "foundry", "aicha"],
  "domains": ["models", "learning"],
  "concerns": ["trust", "clarity"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Neuron-Based Attention Might Just Work", "url": "https://www.goodfire.com/research/neuron-based-attention-might-just-work", "by": "Nick Cammarata, Curt Tigges, Mathilde Papillon, Aidan Lim, Luna, Tom McGrath", "read": "2026-12-25"},
    {"title": "Inkling-2-Mini-QK-Neurons", "url": "https://huggingface.co/Goodfire/Inkling-2-Mini-QK-Neurons", "by": "Goodfire", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["interpretability", "attention", "neurons", "language-models", "goodfire"]
}
```

## What happened

A language model works with two kinds of parts. One kind transforms what is known about each word; it is made of
**neurons**, small units that switch on for certain words or ideas. The other kind, **attention**, decides which earlier
words to look at. Attention is a block of numbers with no natural pieces, so it is hard to read.

On 2026-12-23 Goodfire published a way to give attention its own neurons. In each place where the model compares a
question ("what am I looking for?") with a key ("what do I offer?"), the team put 256 units on each side and trained
the model to use few of them at a time. It did this in all 24 layers of Inkling-2 Mini, an open model.

**An example.** In "The White Rabbit (who was already late) hurried past", one part of the model looks from the
closing bracket back to the opening one. The team can say why: a unit for closing brackets pairs with a unit for
opening brackets, and that pair provides 54% of the match.

**What it costs**

| test | change from the original model |
|---|---|
| four of the eight tests, among them school mathematics and programming | within about 2 points |
| MMLU-Pro, difficult knowledge questions | 4.8 points lower |
| GPQA Diamond, difficult science questions | 8.6 points lower |
| speed when writing | about 3 to 7% slower |

**How readable the units are.** The examples in the article are chosen for their clarity, and it says so. A blind test in its
appendix, on one layer of a smaller model, gives a measured answer. A reader receives a description of a unit and
must predict where it fires; chance gives 50%. The score is 86.2% on a unit's strongest cases and 65.1% on typical
ones. Earlier methods obtain similar scores. The new method's advantage is elsewhere: the model behaves more like the
original, and its units are the ones really used.

The same training started twice gives units that agree for about 21% on one side and 17% on the other. A unit's
meaning therefore belongs to one trained model.

## Why it matters to Softanza

Many tools explain a model through a second one, trained to resemble it. The explanation may then be true of the copy
and false of the original. Goodfire puts the readable units in the model that answers, which removes that doubt.

Softanza follows another road for work that must be explained: rules and a graph of knowledge, where each step of an
answer can be shown and checked. Language models serve beside them. Research like this may one day let a person check
part of what such a model did; at 65% on typical cases, it helps a researcher form an idea more than it proves one.

## What we do

- Keep explanations on rules and recorded steps, where they can be verified.
- Look again by 2027-06-25, for the whole-model audits that Goodfire announces.

## Sources

- Nick Cammarata, Curt Tigges, Mathilde Papillon, Aidan Lim, Luna, Tom McGrath,
  [Neuron-Based Attention Might Just Work](https://www.goodfire.com/research/neuron-based-attention-might-just-work),
  Goodfire, 2026-12-23. Radar read the article and part of its appendix.
- The [changed model](https://huggingface.co/Goodfire/Inkling-2-Mini-QK-Neurons), Apache 2.0 licence. Radar read its description page's data only.
