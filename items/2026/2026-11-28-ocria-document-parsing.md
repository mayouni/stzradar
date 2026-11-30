# LlamaIndex publishes OCRia-1, an AI model of 4 billion parameters that reads a picture of a page and writes it out as text with its tables, first of 23 openly published models on the ParseBench 2 test at 85.24, and OCRia-nano-1, a set of models of 8.1 million parameters that runs on an ordinary processor; both under a licence that charges larger companies and forbids competing document readers

```json
{
  "id": "2026-11-28-ocria-document-parsing",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "LlamaIndex publishes OCRia-1, an AI model of 4 billion parameters that reads a picture of a page and writes it out as text with its tables, first of 23 openly published models on the ParseBench 2 test at 85.24, and OCRia-nano-1, a set of models of 8.1 million parameters that runs on an ordinary processor; both under a licence that charges larger companies and forbids competing document readers",
  "kind": "release",
  "summary": "LlamaIndex, a company that sells software for reading documents with AI, published the weights of OCRia-1 (the learned numbers that make up the model) on Hugging Face and Ollama, two services that distribute AI models, in November 2026, a day after OCRia-nano-1. OCRia-1 is a vision-language model, one that reads images and text and answers in text. It was made from Qwen3.5-4B, an existing model, by training it further on 100,979 pages: 82,943 real and 18,036 generated. That training had two stages: first on examples with correct answers, then by reinforcement learning, where the model is rewarded when a program confirms its output is right. It reads one page image and writes Markdown, a plain-text format for documents. Tables and chart data come out as HTML tables with merged cells, diagrams in Mermaid (a text format for diagrams) and formulas in LaTeX (a text format for mathematics). On ParseBench 2, a test of 4,317 pages, it scores 85.24 overall: seventh of 61 systems and first of the 23 whose weights are public. On charts it scores 77.63, where the next public models score 62 to 63. Ollama offers it with its numbers stored in 8 bits (5.8 GB) and in 16 bits, the BF16 format (10 GB); a 4-bit version, smaller and less exact, lost 6.3 points on financial tables and is not published. Its 'thinking' mode, in which it writes reasoning before the answer, must be off. OCRia-nano-1 is 8.1 million parameters of models in ONNX, a standard file format for models. It was distilled from OCRia-1, meaning trained to copy the larger model's outputs, and runs on the main processor (CPU) inside LiteParse, LlamaIndex's free document reader, at 27.8 pages per second on 16 virtual processors. It scores 59.2 on ParseBench 2. Both licences are based on Open RAIL-M, a published model licence with use restrictions. They allow research, evaluation and personal use. Commercial use is free below $2M of annual revenue and $2M of funding, and a document-reading product that competes with LlamaParse, LlamaIndex's paid service, needs a commercial licence at any size. The figures are LlamaIndex's own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "A model of 4 billion parameters now turns scanned pages, tables and charts into Markdown text about as well as models nine times larger, and it runs on one workstation graphics card through Ollama, a program that runs AI models locally. Read the licence before building on it: commercial use above $2M of revenue or funding, or inside any competing document reader, needs a paid licence. Keep its numbers at 8 bits: the 4-bit version lost over 6 points on tables.",
    "maintainer": "Softanza reads documents through its own OCR faculty, the part of its library that reads text from images. OCRia-1's licence lets Softanza evaluate and compare it freely and forbids building a document reader on it, so its place is as a measured point of comparison beside the faculty's own engine. Its method can be reused as it is: a general model that reads images, trained further on real and generated pages, then rewarded when a program confirms its output.",
    "learner": "A model can now read a photo of a page and rewrite it as clean text, with its tables and charts turned into tables. Its maker shares the model, but larger companies must pay to use it in their products."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "cost", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "measure OCRia-1, with its numbers at 8 bits, through Ollama as a point of comparison for the OCR faculty: run it on the faculty's reference pages with known correct text, including Arabic and French, and record its scores for text, tables and reading order and its seconds per page on this machine, beside the faculty's own engine; record that its licence permits evaluation and keeps it out of anything Softanza ships", "state": "routed", "dates": {"proposed": "2026-11-28", "routed": "2026-11-28"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "llamaindex/ocria-1", "url": "https://ollama.com/llamaindex/ocria-1", "by": "LlamaIndex", "read": "2026-11-28"},
    {"title": "OCRia-1 model card", "url": "https://huggingface.co/llamaindex/OCRia-1", "by": "LlamaIndex", "read": "2026-11-28"},
    {"title": "OCRia-nano-1 model card", "url": "https://huggingface.co/llamaindex/OCRia-nano-1", "by": "LlamaIndex", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["ocr", "document-parsing", "vision-language-models", "tables", "licensing", "ollama", "qwen"]
}
```

## What happened

LlamaIndex, a company that sells software for reading documents with AI, published two models that read documents
in November 2026: OCRia-nano-1, then OCRia-1 a day later. It published their weights, the numbers the models learned
in training, on Hugging Face and Ollama, two services from which anyone can download AI models. LlamaIndex's paid
service for reading documents, LlamaParse, runs an adjusted version of the same models. OCR, in the names, stands for
optical character recognition: reading text from a picture.

- **OCRia-1.** A vision-language model, one that reads images and text together and answers in text. It was made
  from Qwen3.5-4B, an existing model of 4 billion parameters, by training it further (Hugging Face counts 5 billion
  parameters with the part that reads images). The training used 100,979 pages: 82,943 real pages from eleven sources
  whose licences allow this use, and 18,036 generated ones, mostly tables and charts. The model first went twice
  through examples with correct answers. It was then trained with GRPO, a method of reinforcement learning, in which
  the model is rewarded when a program confirms its output is right. Finally, two saved stages of the model were
  averaged into one.
- **What goes in and what comes out.** One picture of a page per request, of about 4.1 million pixels for the
  published scores; a PDF file must be turned into pictures first by the user's own program. What comes out is
  Markdown, a plain-text format for documents. Tables and chart data come out as HTML tables (the table format of web
  pages) with merged cells, diagrams as Mermaid (a text format that describes diagrams), formulas as LaTeX (a text
  format for mathematics), and headers, footers and checkboxes marked.
- **Running it.** The command is `ollama run llamaindex/ocria-1 --think=false ./page.png`. The model has a "thinking"
  mode, in which it writes reasoning before its answer, and that mode must be off. Ollama offers two versions: q8_0,
  with each number stored in 8 bits (5.8 GB), and BF16, with each number in 16 bits (10 GB). Storing numbers in fewer
  bits, called quantization, makes a model smaller and less exact. A 4-bit version lost 6.3 points on financial tables
  and 4.8 on insurance tables, and is not published. On one Nvidia B200, a large data-centre graphics processor, with
  LlamaIndex's own code it reads 10.2 pages per second. The published weights on vLLM, a common free program that
  serves models, write about 320 tokens (pieces of words) per second.
- **OCRia-nano-1.** 8.1 million parameters of models in ONNX, a standard file format for models. It was distilled
  from OCRia-1: trained to copy the larger model's outputs. It runs on the main processor, the CPU, with no graphics
  card, inside LiteParse, LlamaIndex's free document reader (Apache 2.0 licence). It has recognizers for Latin, CJK
  (Chinese, Japanese and Korean), Arabic and Hebrew scripts and about 17 more.

ParseBench 2 is a test of 4,317 pages; each figure is a score out of 100. The figures are LlamaIndex's:

| system | overall | text | tables | charts | forms |
|---|---|---|---|---|---|
| OCRia-1, 4B | 85.24 | 87.87 | 86.28 | 77.63 | 82.09 |
| Infinity-Parser2-Pro, 35B | 78.50 | 85.55 | 86.27 | 55.64 | 77.79 |
| LightOnOCR-3, 4B | 78.39 | 84.30 | 78.25 | 62.90 | 79.19 |
| Chandra-OCR-2, 4B | 77.54 | 77.18 | 85.60 | 62.48 | 78.73 |
| Mistral OCR 4.1 | 73.96 | 84.44 | 81.89 | 29.83 | 79.78 |
| LiteParse with OCRia-nano-1, CPU | 59.2 | 68.5 | 59.5 | 3.1 | 69.8 |

On three other tests, olmOCR-bench (tables and formulas), PulseBench-Tab and fr-bench-pdf2md, OCRia-1 scores 90.5,
84 and 72.1, each the highest in the table LlamaIndex gives. The small CPU version reads 27.8 pages per second on 16
virtual processors (vCPUs, processor shares rented from a cloud provider).

**The licence.** Both models carry a licence based on Open RAIL-M, a published model licence that lists uses it
forbids. Research, teaching, evaluation, comparison and personal use are free. Commercial use is free for an
organisation under $2M of annual revenue and $2M of total funding. Above that, and for any product that reads or
extracts documents in competition with LlamaParse or LlamaCloud, at any size, a commercial licence is needed. Users
own what the models write.

## Why it matters to Softanza

Softanza reads documents through its own OCR faculty, the part of its library that reads text from images, in
Arabic, French and English. OCRia-1 shows how well a model of 4 billion parameters now reads tables and charts. These
are the parts of a page that are lost when a page is read one line of text at a time. Its licence decides its place:
free to evaluate and compare, closed to a document reader built on it. So Softanza uses it as a measured point of
comparison for the faculty, and keeps its method: a general model that reads images, real and generated pages, then
rewards that a program confirms.

## What we do

- Send to the intelligence plane, the part of Softanza's library that runs AI models: run OCRia-1 at 8 bits on the
  OCR faculty's reference pages as a point of comparison, scored and timed beside the faculty's own engine, with its
  licence recorded as evaluation only.
- Look again by 2027-02-28.

## Sources

- LlamaIndex, [llamaindex/ocria-1 on Ollama](https://ollama.com/llamaindex/ocria-1), the
  [OCRia-1 model card](https://huggingface.co/llamaindex/OCRia-1) and the
  [OCRia-nano-1 model card](https://huggingface.co/llamaindex/OCRia-nano-1), read 2026-11-28 through a program that
  summarises pages, from a LinkedIn announcement by Jerry Liu. All figures are LlamaIndex's own.
