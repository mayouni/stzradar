# A small text recogniser trained on computer-drawn Arabic words reads words it never saw; Softanza trains its Arabic recogniser the same way

```json
{
  "id": "2026-11-13-trocr-arabic-synthetic",
  "date": "2026-11-13",
  "updated": "2026-11-30",
  "title": "A small text recogniser trained on computer-drawn Arabic words reads words it never saw; Softanza trains its Arabic recogniser the same way",
  "kind": "practice",
  "summary": "An engineer reports turning Microsoft's TrOCR-Small into an Arabic word reader by fine-tuning it, that is, training it further on new examples. TrOCR-Small is a recogniser of single printed text lines, with 61 million parameters (learned numbers), trained on English receipts. He drew 78,000 unique Arabic words into about 900,000 synthetic images, made by a program, with damage that imitates real photographs. Training took 80 minutes on one RTX 3090 graphics card. He reports 97.6% of words read exactly right on words held out of training and 77.3% on photographs of street signs. TrOCR pairs two Transformer networks, an encoder that reads the image and a decoder that writes the text; its small size scores 95.86 F1 on the SROIE receipt set, and it reads one line at a time.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A text recogniser learns a script from pictures of text that a program draws: tens of thousands of words, many fonts, realistic damage, and a test on words kept out of training. For Arabic, one consumer graphics card and about an hour were enough.",
    "maintainer": "Softanza's OCR, its text recognition, already runs an Arabic recogniser in its own engine. Softanza trains that recogniser on drawn lines built from its Arabic word list, with the periods and Western digits real documents carry, and judges it on its Arabic golden sentences, sentences whose right reading is known."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "generate synthetic Arabic text lines, drawn by a program, from the engine's Arabic word list, with punctuation, Western and Arabic-Indic digits and mixed Latin words, in several fonts with the damage of scanners and cameras; fine-tune (train further) the PP-OCR Arabic recogniser the engine already runs on them, test on words held out of training, and judge it on the Arabic golden sentences against the platform floor, the score of the reader built into the operating system", "state": "routed", "dates": { "proposed": "2026-11-13", "routed": "2026-11-13" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "microsoft/trocr-small-printed (model card)", "url": "https://huggingface.co/microsoft/trocr-small-printed", "by": "Microsoft", "read": "2026-11-13" },
    { "title": "TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models", "url": "https://arxiv.org/abs/2109.10282", "by": "Li et al., Microsoft", "read": "2026-11-13" },
    { "title": "microsoft/unilm, TrOCR (README)", "url": "https://github.com/microsoft/unilm/tree/master/trocr", "by": "Microsoft", "read": "2026-11-13" }
  ],
  "review_by": "2027-02-13",
  "tags": ["ocr", "arabic", "trocr", "synthetic-data", "fine-tuning"]
}
```

## What happened

An engineer in AI and computer vision (programs that read images) described, in a public post this week, an Arabic
text reader built on Microsoft's TrOCR-Small. He drew 78,000 unique Arabic words into about 900,000 synthetic images,
pictures made by a program rather than photographed. He added augmentation: changes to the pictures that imitate real
photographs. He then fine-tuned the model, training it further on these pictures, for 80 minutes on a single
NVIDIA RTX 3090 graphics card. He reports 97.6% exact-word accuracy (words read with every letter right) on Arabic
words kept out of the training vocabulary, and 77.3% on real photographs of street signs. The point of the held-out
test is to show that the model reads letters and the way they join, and does more than recall the words it was shown.
The figures are the author's own.

The model he started from, `microsoft/trocr-small-printed`, is a recogniser with 61 million parameters, the numbers a
model learns in training. It was published with the TrOCR paper. It is made of two Transformer networks, the kind of
neural network most language models use. An encoder reads the picture in patches of 16 by 16 pixels; it started from
DeiT, an earlier image model. A decoder writes the characters one token, one piece of text, after another; it started
from UniLM, an earlier language model. This variant was fine-tuned on SROIE, a set of scanned English receipts, where
the small model scores 95.86 F1, a measure that combines how much of the text it found and how much of what it wrote
was right. It reads one line of printed text per image. It ships as files of 246 MB for PyTorch, a common library for
building models, and in the Safetensors format. A whole page needs a separate step that finds its lines.

## Why it matters to Softanza

Softanza reads documents with its OCR (optical character recognition) feature. For each language it chooses between
the platform's reader, the one built into the operating system, and a PP-OCR model, an open recogniser, running in
Softanza's own engine. French and Russian are settled. Arabic is the language with the most to gain. On Softanza's
Arabic golden sentences, sentences whose right reading is known, the platform reader scores 0.62. The engine's Arabic
recogniser, a published model of 5 million parameters, reads the letters and drops the periods and Western digits
that real documents carry.

The post gives the method for exactly that gap. A recogniser knows only the shapes its training pictures showed it,
and drawn pictures can hold whatever the documents hold. Softanza already has what the method needs: an Arabic word
list in its engine, font rendering, the scan and photo damage its OCR tests generate, a recogniser whose every
operation runs in the engine, and golden sentences that say whether the result is better. Training lines that mix
Arabic words with periods, both digit families and Latin product codes teach the recogniser what its first training
left out. A model of 5 million parameters can be trained on the 6 GB graphics card of Softanza's own machine.

Softanza keeps its own recogniser as the base. It is twelve times smaller than TrOCR-Small, reads a whole line in one
pass, and already has its place in the chain of steps that reads a document. TrOCR contributes the method and a
reference point for accuracy.

## What we do

- Send to the intelligence part of Softanza's library the making of drawn Arabic training lines and a fine-tune of the
  engine's Arabic recogniser, judged on held-out words and on the Arabic golden sentences.
- Look again by 2027-02-13.

## Sources

- Microsoft, [microsoft/trocr-small-printed](https://huggingface.co/microsoft/trocr-small-printed), read 2026-11-13.
- Li et al., [TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models](https://arxiv.org/abs/2109.10282),
  and the [TrOCR README](https://github.com/microsoft/unilm/tree/master/trocr) for the small model's scores, read
  2026-11-13.
- The Arabic fine-tune is reported in its author's public post of 2026-11-12; its figures are his own.
