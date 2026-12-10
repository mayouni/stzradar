# Nuqta OCR: open models that read Arabic documents and keep their diacritics, the smallest fit for a phone

```json
{
  "id": "2026-12-10-nuqta-arabic-ocr",
  "date": "2026-12-10",
  "title": "Nuqta OCR: open models that read Arabic documents and keep their diacritics, the smallest fit for a phone",
  "kind": "paper",
  "summary": "Nuqta OCR, published on 2026-12-02, gives two open vision-language models, of 0.89 and 4.75 billion parameters, that turn Arabic books, scans, photos, identity cards and passports into text or Markdown while keeping the printed diacritics, the short-vowel marks. The 4.75B model reports a macro character error of 0.111 on KITAB-Bench, against 0.13 for the best published system, and the 0.89B model, said to run fully offline on a phone, reports 76.3 on Misraj-DocOCR. Diacritic F1 is 0.88 to 0.93, against 0.72 to 0.78 for two other open systems. The code is Apache 2.0; the weights are Apache 2.0 too, on their model card. Measured in Softanza on 2026-12-10, the 0.89B model at 4 bits found all 8 Arabic sentences of the OCR golden pages exactly, with their marks, against 5 for the platform's reader. In the same week, a study of weight-space editing on a small vision-language model cut Arabic handwriting errors by 20% without adding any missing skill.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza's OCR faculty is measured on golden pages where Arabic is the hard case: the platform's reader finds 5 of 8, IBM's Granite Docling V2 found 1 of 8. A 0.89B model built for Arabic, keeping the diacritics and small enough for a laptop, was put on the same pages on 2026-12-10 and found all 8 Arabic sentences exactly.",
    "learner": "Arabic is usually printed without its short vowels; diacritics (tashkeel) are the marks that show them. An OCR that keeps them preserves exactly what the page says, which matters for religious, legal and teaching texts."
  },
  "areas": ["softanza"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "read the licence of Nuqta OCR's weights, then measure the 0.89B model on the OCR golden pages beside the platform's reader (Arabic 5 of 8) and Granite Docling V2 (1 of 8), with the faculty's own checker and the diacritics scored apart; the download is the Principal's", "state": "done", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10", "done": "2026-12-10"}}
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    {"title": "Nuqta OCR: Open Vision-Language Models for Arabic Document OCR with Faithful Diacritics", "url": "https://arxiv.org/abs/2612.03484", "by": "AlHaismawi, Tulib, Ibrahim", "read": "2026-12-10"},
    {"title": "nuqta-ocr (code)", "url": "https://github.com/SalahAlHaismawi/nuqta-ocr", "by": "AlHaismawi", "read": "2026-12-10"},
    {"title": "Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model", "url": "https://arxiv.org/abs/2611.39858", "by": "Hennara, Hreden, Chrouf, AlModhayan", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["ocr", "arabic", "diacritics", "vision-language-models", "on-device"]
}
```

## What happened

AlHaismawi, Tulib and Ibrahim published **Nuqta OCR** on 2026-12-02: two open vision-language models that read
Arabic documents, books, scans, photos, identity cards and passports, into text or Markdown, keeping the printed
diacritics (tashkeel), the marks that show short vowels.

| | Nuqta 0.89B | Nuqta 4.75B |
|---|---|---|
| reported score | 76.3 on Misraj-DocOCR | macro character error 0.111 on KITAB-Bench, against 0.13 for the best published system; 81.0 on Misraj-DocOCR, against 77.8 |
| where it runs | "fully offline on a phone", by the authors' account | a GPU |

Diacritic F1 is 0.88 to 0.93, against 0.72 to 0.78 for two other open systems. The code repository is Apache 2.0;
the weights are Apache 2.0 too, as their model card states.

In the same week, a study of weight-space editing on a small vision-language model, a follow-up to the work Radar read
on 2026-12-03, cut errors by up to 46% on English OCR and 20% on Arabic handwriting, while no edit added a missing
skill.

## Why it matters to Softanza

Softanza's OCR faculty is judged on golden pages, and Arabic is where readers fail: the platform's own reader finds 5
of 8 Arabic lines, IBM's Granite Docling V2 found 1 of 8, both measured on 2026-12-01 and 2026-12-02. A model built
for Arabic, keeping the diacritics and small enough for a laptop, was put on the same pages on 2026-12-10 and found all
8 Arabic sentences exactly, with their marks.

## What we do

- Done on 2026-12-10, by the intelligence part of Softanza's library: the weights are Apache 2.0, built on Qwen3.5-0.8B,
  also Apache 2.0. The 0.89B model at 4 bits (765 MB with its vision encoder) found **all 8 Arabic sentences** of the
  golden pages exactly, with their marks: the first reader measured in Softanza to do so, against 6 for OCRia-1 and 5
  for the platform's reader. It took 42 to 45 seconds a page on this laptop's processor, read French 8 of 9, and reads
  no Russian, as an Arabic model. Two of the seven golden pages are Arabic, so more Arabic pages come next before it
  becomes the faculty's Arabic reader.
- Look again by 2027-03-10.

## Sources

- AlHaismawi, Tulib, Ibrahim, [Nuqta OCR](https://arxiv.org/abs/2612.03484), 2026-12-02, and
  [its code](https://github.com/SalahAlHaismawi/nuqta-ocr).
- Hennara, Hreden, Chrouf, AlModhayan, [Edits Without Abilities](https://arxiv.org/abs/2611.39858), 2026-11-29.
