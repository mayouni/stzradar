# NVIDIA's Nemotron 3.5 Parse reads a page image into text, tables and layout with 0.63 billion parameters; Softanza's OCR court tests it

```json
{
  "id": "2026-11-11-nemotron-parse",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA's Nemotron 3.5 Parse reads a page image into text, tables and layout with 0.63 billion parameters; Softanza's OCR court tests it",
  "kind": "release",
  "summary": "On October 17, 2026 NVIDIA released Nemotron 3.5 Parse, a model of 0.631 billion parameters that turns a page image into text, tables, chart data, reading order, the kind of each block (title, table, chart and so on) and the rectangle each block occupies, exported as Markdown, HTML or JSON. NVIDIA reports 75.20 on ParseBench, a public test of document reading, in its three-pass mode, the best of the systems it compares, and multilingual OCR (reading the text in an image) evaluated over 163 language and script entries. On November 4 it added an 89.3-million-parameter DFlash2 drafter, a small model that guesses the next tokens so the main model only checks them, which speeds up writing; this is speculative decoding. The model is published under the OpenMDW-1.1 licence.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "An open 0.63B model now reads whole pages, tables and charts included, into Markdown or JSON; Softanza measures it against its own OCR pipeline, its chain of text-reading steps, before choosing.",
    "maintainer": "Softanza's OCR court, its bench that compares text-reading models on the same golden pages, measures Nemotron 3.5 Parse by a reference run, the way its authors publish for running it, before Softanza's engine plans to run its encoder and decoder."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "cost", "sovereignty"],
  "actions": [
    { "area": "stzlib", "do": "run Nemotron 3.5 Parse once by its published reference path on the golden pages of the OCR part of Softanza's library, single and triple pass, and enter the result in the OCR court beside the PP-OCR pipeline and Granite-Docling, with the languages and scripts each one reads", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "Nemotron-3.5-Parse (model card)", "url": "https://huggingface.co/nvidia/Nemotron-3.5-Parse", "by": "NVIDIA", "read": "2026-11-11" }
  ],
  "review_by": "2027-01-11",
  "tags": ["nvidia", "nemotron", "ocr", "document-parsing", "slm"]
}
```

## What happened

NVIDIA released Nemotron 3.5 Parse on October 17, 2026, on Hugging Face, a website that hosts AI models. It takes a
page image (a scan, a rendered PDF page, a slide, a form) and returns its text, tables, chart data, reading order (the
order in which a person would read the blocks), the class of each block and its bounding box (the rectangle that
encloses the block), as Markdown, HTML or structured JSON. The model card, the page that describes the model, gives
0.631 billion parameters. Its encoder, the part that reads the image, comes from NVIDIA's C-RADIOv4 family of vision
models; its decoder, the part that writes the text, follows the design of mBART, a model built for many languages.

It offers three modes. A single pass reads the full page once. A double pass reads again, at higher detail, the tables
and charts it found. A triple pass also runs an independent layout detector, a second model that finds the blocks of
the page, and refines the union of both results. NVIDIA reports ParseBench overall scores of 72.74, 74.92 and 75.20
for the three modes, and about 18.6, 14.6 and 13.5 pages per second on one H200, a GPU built for data centres, with
the DFlash2 drafter added on November 4. It says multilingual OCR was evaluated over 163 language and script entries
in 26 script groups. The figures are NVIDIA's own.

## Why it matters to Softanza

Reading documents is one of Softanza's most used abilities: the OCR part of its library, its PDF reader and its
document flows all start from a page. They run the PP-OCR models, an open family of text-reading models, through
Softanza's own engine. These models were chosen by an OCR court, Softanza's bench that compares text-reading models
on the same golden pages, pages whose correct text is known. The engine also holds Granite-Docling, a document model
of 258 million parameters. Parse does in one small model what that pipeline does in stages, which makes it worth
learning from even before it is worth adopting: it predicts reading order and block classes together with the text,
and it reads tables and charts a second time on purpose.

The stance is to learn first. Its speed figures come from a data-centre GPU and its accuracy from NVIDIA's own
comparison. Its encoder and decoder are two designs that Softanza's engine would have to learn to run. One reference
run on Softanza's own pages, in the languages and scripts its users write, says whether that work is worth doing.

## What we do

- Propose to stzlib, Softanza's library, one measured run on the OCR golden pages, entered in the OCR court.
- Plan to run its design in Softanza's engine when the court's verdict calls for it.
- Look again by 2027-01-11.

## Sources

- NVIDIA, [Nemotron-3.5-Parse model card](https://huggingface.co/nvidia/Nemotron-3.5-Parse), read 2026-11-11.
  Accuracy and speed figures are NVIDIA's own.
