# Waraqa: a 24 MB Arabic OCR for printed books that runs on an ordinary processor, and what a full benchmark changes in its comparison

```json
{
  "id": "2026-12-16-waraqa-arabic-ocr-on-cpu",
  "date": "2026-12-16",
  "title": "Waraqa: a 24 MB Arabic OCR for printed books that runs on an ordinary processor, and what a full benchmark changes in its comparison",
  "kind": "release",
  "summary": "Waraqa, from ieasybooks and released on 2026-12-12 under Apache 2.0, reads printed Arabic books, modern and classical, with a line reader of 11.78 million parameters (24 MB as ONNX, 14 MB in an 8-bit version) on an ordinary processor, at about 80 ms a line, and turns scanned PDFs into EPUB, Word, Markdown, HTML and searchable PDF; a layout model of 172 MB and a table model are added for whole books. On clean printed text it leads: across five printed sets of KITAB-Bench its average error is 2.2 per cent against 3.0 for Nuqta-0.8B and 2.6 for Nuqta-4B. Over all thirteen KITAB-Bench sets, run by Nuqta's author on GitHub, its average is 0.280 against 0.117 and 0.106, and on all 400 pages of Misraj-DocOCR 19.29 per cent against 9.20: handwriting, mixed documents, tables and manuscripts are outside what it was trained on. The same review found one Nuqta result in Waraqa's table cut short by the evaluation tool, which Waraqa's author confirmed and will fix.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza's OCR faculty reads its golden Arabic pages with a floor reader (5 of 8) and found all 8 with Nuqta 0.89B at 42 to 45 seconds a page. Waraqa is a printed-book reader of 24 MB on the processor, at 2 to 3 seconds a page in its authors' figures: a candidate between the two.",
    "developer": "A comparison on 15 pages a set can reverse on the full set: Waraqa's own Misraj figure is 5.35 per cent on pages 0 to 14 and 19.23 on pages 15 to 49. Run the whole set, show the count, and check that the scoring tool did not stop a model early."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "data"
  ],
  "concerns": [
    "correctness",
    "sovereignty",
    "speed"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "measure Waraqa v1 (24 MB line reader, one pinned revision, SHA-256 and Apache 2.0 recorded) on the OCR golden pages beside the floor reader, Nuqta 0.89B and OCRia-nano 1.5, Arabic first, with seconds per page on this machine's processor; score every reader on the whole golden set with the count shown, and record any run the scoring stopped early as a fault of the scoring, not of the model",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "ieasybooks/waraqa",
      "url": "https://github.com/ieasybooks/waraqa",
      "by": "ieasybooks",
      "read": "2026-12-16"
    },
    {
      "title": "ieasybooks/waraqa-rs",
      "url": "https://github.com/ieasybooks/waraqa-rs",
      "by": "ieasybooks",
      "read": "2026-12-16"
    },
    {
      "title": "ieasybooks-org/waraqa (model card)",
      "url": "https://huggingface.co/ieasybooks-org/waraqa",
      "by": "Hugging Face",
      "read": "2026-12-16"
    },
    {
      "title": "Comparison should use the full datasets: our full-set results (issue 9)",
      "url": "https://github.com/ieasybooks/waraqa/issues/9",
      "by": "GitHub",
      "read": "2026-12-16"
    },
    {
      "title": "Arabic OCR benchmark predictions",
      "url": "https://huggingface.co/datasets/SalahALHaismawi/Arabic-OCR-benchmark-predictions",
      "by": "Hugging Face",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "ocr",
    "arabic",
    "onnx",
    "cpu",
    "benchmarks",
    "turath"
  ]
}
```

## What it is

**Waraqa** (Arabic for "a sheet of paper") is an OCR for printed Arabic books, modern and classical, published by
ieasybooks on 2026-12-12 under Apache 2.0, with a Python package (`pip install waraqa`) and a Rust library and command
line (`waraqa-rs`). Its authors' post a day later counted 1,719 downloads of the model, 520 of the Python package, and
70 per cent of the Rust downloads for Windows.

Its core is a **line reader** of 11.78 million parameters: a convolutional network that reads the image of one line,
followed by six Transformer layers and a CTC output, the method that aligns characters to image columns without
character boxes. It is 24 MB as ONNX, 14 MB in an 8-bit version with the same error to a hundredth of a point, and
reads a line in about 80 ms on one processor core. To convert a whole book it adds a layout model of 172 MB (Docling
Heron retrained on twenty classes of classical books: text, commentary, margins, footnotes, headings, tables), a table
model and models for verse and Latin lines, and writes EPUB, Word, Markdown, HTML, JSONL and a searchable PDF, at 2 to
3 seconds a page with four workers. It keeps printed diacritics, `ي` apart from `ى`, `ة` apart from `ه`, both kinds of
digits, and Quranic signs.

## What a full benchmark changes

Waraqa's README compares it on 7 sets of 15 to 30 items each. Salah Al-Haismawi, the author of Nuqta (on Radar on
2026-12-10), opened issue 9 with both models run on **everything**: all 400 pages of Misraj-DocOCR and all 13 sets of
KITAB-Bench, every output published.

| | Waraqa v1 | Nuqta-0.8B | Nuqta-4B |
|---|---|---|---|
| five printed sets of KITAB-Bench, average | **2.2%** | 3.0% | 2.6% |
| all 13 sets of KITAB-Bench, average | 0.280 | 0.117 | **0.106** |
| Misraj-DocOCR, 400 pages | 19.29% | 9.20% | **8.45%** |

The two readings are both true. On clean print (ArabicOCR, Hindawi, SynthesizeAr, PATS, ISI-PPT) Waraqa is equal or
better, on a processor; on handwriting, mixed documents, tables and manuscripts Nuqta has about half the error. Waraqa's
own figures show how much a sample decides: 5.35 per cent on Misraj pages 0 to 14, 19.23 on pages 15 to 49.

The review found a second thing. On one Misraj page, Waraqa's table gave Nuqta 90 per cent error on 196 of 1,948
characters; run with Nuqta's own settings, the page reads at 12.97. Waraqa's author traced it to his evaluation tool:
a long dotted line looked like a repetition loop to its loop detector, which stopped Nuqta early and raised its error
on that set from 2.96 to 9.89 per cent. He announced the fix, full-set comparisons and Nuqta-4B in the table. Users
also reported tests of their own, which Radar read only in the post: 1.5 per cent error on 45 classical pages against
4.0 for another reader, and half Kraken's errors on 198 lines.

## Why it matters to Softanza

Softanza's OCR faculty reads golden pages where Arabic is the hard case: its floor reader finds 5 of 8 Arabic pages,
and Nuqta 0.89B found all 8 at 42 to 45 seconds a page. Waraqa sits between them: printed books only, 24 MB, a few
seconds a page on the processor, Apache 2.0 for code and weights, with a Rust library beside the engine's own move to
Rust. Its comparison also teaches the faculty how to measure: the whole golden set, the count shown, and a check that
the scoring did not stop a reader early. That last case is the one the AutoFA entry of the same day describes, a fault
of the grader read as a fault of the model.

## What we do

- Send to the intelligence desk: measure Waraqa v1 on the golden pages beside the floor reader, Nuqta 0.89B and
  OCRia-nano 1.5, Arabic first, with seconds per page, every reader scored on the whole set.
- Look again by 2027-03-16, when the fixed comparison and the next release are out.

## Sources

- ieasybooks, [waraqa](https://github.com/ieasybooks/waraqa) and [waraqa-rs](https://github.com/ieasybooks/waraqa-rs),
  read 2026-12-16; [model card](https://huggingface.co/ieasybooks-org/waraqa).
- Salah Al-Haismawi, [issue 9](https://github.com/ieasybooks/waraqa/issues/9), 2026-12-15, and the
  [published predictions](https://huggingface.co/datasets/SalahALHaismawi/Arabic-OCR-benchmark-predictions).
- The authors' LinkedIn post of 2026-12-16, in Arabic, read as text pasted by the reader.
