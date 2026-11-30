# IBM's Granite Docling V2: two small open models that turn a page image into a structured document, with Arabic among the languages they read better

```json
{
  "id": "2026-12-01-granite-docling-v2",
  "date": "2026-12-01",
  "title": "IBM's Granite Docling V2: two small open models that turn a page image into a structured document, with Arabic among the languages they read better",
  "kind": "release",
  "summary": "IBM released Granite Docling V2 on November 30, 2026: two open models, 500M and 2B in size (0.54 and 2.5 billion parameters, the numbers a model learns), under the Apache 2.0 licence. Each reads the image of a page and writes the whole page in one pass, in DocLang, a markup language in which every element (heading, paragraph, list, table cell, formula, code, picture and caption) carries its type, its position on the page and its place in the reading order. On IBM's own scoring of 16,205 pages from nine benchmarks, the 2B model keeps 96.5% of the page's text right and the 500M 94.9%, against 79.4% for the earlier Granite-Docling 258M and 92.9% for NVIDIA's Nemotron 3.5 Parse. On one H100 graphics card the 500M converts 18.5 pages per second with speculative decoding and 14.2 without. The model card says both read Arabic, Chinese, Japanese, Korean, Hindi and Russian far better than the 258M model.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Granite Docling V2 converts a page image into DocLang, which the docling-core library turns into Markdown, HTML or JSON. A short task prompt asks for only the tables, the formulas or the text. Decode with special tokens kept: DocLang's tags and positions are special tokens, and dropping them leaves bare text.",
    "maintainer": "Softanza's OCR part, the part of its library that reads text from images, is measured on its own golden pages, pages whose correct text is written down in advance, in French, Arabic and Russian. Arabic is where it reads least well, and Arabic is one of the languages this model card names. So the 500M model goes to the OCR court, Softanza's bench that compares readers on the same pages, beside Nemotron 3.5 Parse and Granite-Docling 258M.",
    "learner": "Reading a page is more than reading its letters. A program must also know which line is a title, which numbers form a table, and in what order a person reads the columns. Granite Docling V2 writes all of that at once, as text with labels, from the picture of the page."
  },
  "areas": ["softanza"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "speed", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "run Granite Docling V2 500M once by its published reference path on the golden pages of the OCR court, per language (French, Arabic, Russian), beside the platform reader, the ported PP-OCR models, Nemotron 3.5 Parse and Granite-Docling 258M, and file the result with the time per page on this machine", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib.intelligence", "do": "read the DocLang 0.9 specification and write how its elements map onto the blocks Softanza's PDF reader already produces (headings, paragraphs, list items, tables, figures), so a DocLang page can enter Softanza's document model", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib.intelligence", "do": "if the 500M model reads Arabic better than the platform reader on the golden pages, measure what Softanza's engine lacks to run it itself: its language part is built on IBM's Granite 4.0 350M model, and the vision encoder (157M parameters), the density router and the drafting heads are the parts to count", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion", "url": "https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models", "by": "Ahmed Nassar, Peter Staar and Madison Lee (IBM)", "read": "2026-12-01"},
    {"title": "ibm-granite/granite-docling-v2-500m (model card)", "url": "https://huggingface.co/ibm-granite/granite-docling-v2-500m", "by": "IBM Granite", "read": "2026-12-01"},
    {"title": "New Granite models help agents put enterprise documents to work", "url": "https://research.ibm.com/blog/new-granite-models-help-agents-put-enterprise-documents-to-work", "by": "IBM Research", "read": "2026-12-01"},
    {"title": "Granite Docling V2: Technical Report", "url": "https://arxiv.org/abs/2611.37727", "by": "Ahmed Nassar, Peter Staar and others (IBM)", "read": "2026-12-01"}
  ],
  "review_by": "2027-03-01",
  "tags": ["ocr", "documents", "vision-language", "doclang", "granite", "arabic", "small-models"]
}
```

## What happened

On November 30, 2026, the Docling team at IBM released Granite Docling V2. Docling is IBM's open-source library that
converts documents such as PDF files into structured data. The release has two models, named 500M and 2B after their
size: 0.54 and 2.5 billion parameters, the numbers a model learns while it is trained. Both are open under the Apache
2.0 licence, which allows anyone to use, change and sell them. They follow two earlier models from the same team,
SmolDocling and Granite-Docling 258M.

Each model is a vision-language model: it takes an image and writes text. Here the image is a page, and the text is
the whole page written in DocLang. DocLang is a markup language, a text format in which labels called tags mark what
each part is, like HTML for web pages. In DocLang every element opens with its type (heading, paragraph, list item,
table, formula, code, picture), then its position on the page as four numbers on a 512 by 512 grid, then its content.
Tables keep every cell, including cells that span several columns. Formulas are written in LaTeX, the usual notation
for mathematics. Captions sit inside the table or picture they describe. The order of the elements is the order in
which a person reads the page. A working group founded by IBM, NVIDIA, Red Hat, ABBYY and HumanSignal develops DocLang
under LF AI & Data, a foundation that hosts open-source AI projects. It replaces DocTags, the format of the earlier
models.

Each tag and each position is a single token (the unit a model reads and writes, often a piece of a word), so a page
costs fewer tokens in DocLang than in HTML, and fewer tokens means faster conversion. One DocLang page converts without
loss into Markdown, HTML or JSON with the docling-core library. A task prompt can ask for only part of a page: only
the tables, only the formulas, or only the text with its positions.

The 500M model adds a density router, a very small part (0.1M parameters) that looks at the page first. On an ordinary
page the model reads each tile of the image as 64 tokens; on a dense page, such as a newspaper or small Chinese,
Japanese or Korean print, it reads the page again at 256 tokens per tile.

Measured by IBM, according to the model card:

| measure | 500M | 2B | for comparison |
|---|---|---|---|
| page text kept right, 16,205 pages from nine benchmarks | 94.9% | 96.5% | Granite-Docling 258M 79.4%; Nemotron 3.5 Parse 92.9%; MinerU 2.5 Pro 94.4% |
| pages per second, one H100 card, with speculative decoding | 18.5 | 10.1 | Nemotron 3.5 Parse 20.4 |
| pages per second, the same, without it | 14.2 | 6.8 | Granite-Docling 258M 12.9 |

"Page text kept right" is one minus the normalised edit distance: the share of characters that need no correction to
match the correct text, so missing text and invented text both count as errors. IBM scored every model against
correct text that it converted to DocLang and revised by hand, with one scorer for all, so the card says these numbers
cannot be compared with the scores published on the original benchmarks. Two of the nine benchmarks are IBM's own and
their pages are not released. Speculative decoding is a method in which a fast part guesses the next few tokens and the
model checks them all at once; here the guesses come from three small extra layers stored with the model, and the card
says the output is the same with or without them. IBM's research blog gives other speed figures (3.8 pages per second
for the 2B and 6 for the 500M on one H100); the model card's table is the one that states how it was measured.

The card also says both models read Arabic, Chinese, Japanese, Korean, Hindi and Russian, and mixed Chinese and English
pages, far better than Granite-Docling 258M, and read handwriting better, with printed text still more accurate. They
run with Hugging Face Transformers, vLLM (a program that serves models), MLX-VLM on Apple computers, and the Docling
library.

## Why it matters to Softanza

Softanza's library has an OCR part (OCR, optical character recognition, means reading text from an image). It reads a
page with the reader built into the operating system and with the PP-OCR models, which it converted to run on its own
engine, the library's own code for running models. It chooses between them per language, by measuring each on golden
pages: pages whose correct text is written down in advance. Its PDF reader then turns the lines it reads into blocks:
headings, paragraphs, list items, tables and figures.

Two things in this release meet that work directly:

- **Arabic.** On Softanza's golden pages, Arabic is the language read least well: the system's reader keeps 5 of 8 key
  sentences and the ported models keep none, while French and Russian read well. The model card names Arabic among the
  languages where V2 improved most. That is a claim to measure on Softanza's own pages, not to take as given.
- **Structure in one pass.** Softanza builds a page's structure from many separate measurements of the image (rules,
  dark bands, list numbers, bold strokes). DocLang gives the structure as the model's own output. Mapping DocLang onto
  Softanza's blocks would let either path feed the same document model, and the two can then be compared page by page.

The 500M model's language part is built on IBM's Granite 4.0 350M model. Softanza's engine already runs Granite 4
models in its model court, the bench that tests models side by side on the same questions. The vision encoder, the
density router and the drafting layers are the new parts.

## What we do

- Send to the intelligence part of Softanza's library, which holds the OCR work: run the 500M model by its published
  reference path on the golden pages, per language, beside the readers already measured, and file the result with the
  time per page on this machine.
- Map DocLang's elements onto the blocks of Softanza's PDF reader.
- If the 500M model reads Arabic better than the system's reader, count what Softanza's engine needs to run it itself.
- Look again by 2027-03-01.

## Sources

- Ahmed Nassar, Peter Staar and Madison Lee, [Granite Docling V2: Compact Vision-Language Models for End-to-End
  Document Conversion](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models),
  Hugging Face, November 30, 2026, read on 2026-12-01.
- IBM Granite, [granite-docling-v2-500m](https://huggingface.co/ibm-granite/granite-docling-v2-500m), the model card
  with the accuracy, speed and model-size tables, read on 2026-12-01.
- IBM Research, [New Granite models help agents put enterprise documents to
  work](https://research.ibm.com/blog/new-granite-models-help-agents-put-enterprise-documents-to-work), read on
  2026-12-01.
- Ahmed Nassar, Peter Staar and others, [Granite Docling V2: Technical Report](https://arxiv.org/abs/2611.37727), cited
  by the model card. All figures are IBM's own.
