# NVIDIA's Nemotron 3.5 Embed 1B finds document pages from their text or their image in 34 languages; Softanza measures it on Arabic and French search

```json
{
  "id": "2026-11-11-nemotron-embed-1b",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA's Nemotron 3.5 Embed 1B finds document pages from their text or their image in 34 languages; Softanza measures it on Arabic and French search",
  "kind": "release",
  "summary": "On October 20, 2026 NVIDIA released Nemotron 3.5 Embed 1B, an embedding model: it turns a query, a passage or the image of a document page into one vector, a list of numbers that stands for its meaning, so that a search finds the pages whose vectors are closest to the question's. It is built for retrieval, finding what answers a question, across text, tables, charts and infographics. NVIDIA evaluated text retrieval in 34 languages, Arabic, French and Persian among them, and image retrieval in 18. Its vectors can be cut to their first 1024 or 512 numbers and stay usable once normalised, rescaled to length one. It is published under the OpenMDW-1.1 licence, with an NVFP4 variant, a copy stored in NVIDIA's 4-bit number format for its recent GPUs.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A 1B open model now finds document pages from their images as well as their text, in many languages; Softanza keeps its own embedding models until a multilingual test says otherwise.",
    "maintainer": "Softanza adds Arabic and French search items to its embedding golden set, fixed questions with known answers, so the model court can judge multilingual challengers such as Nemotron 3.5 Embed against MiniLM and SigLIP2, the models in use."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "add Arabic and French items to the retrieval golden set, so the model court, Softanza's bench that tests models side by side on the same questions, can judge a multilingual embedding challenger against all-MiniLM-L6-v2 on text and SigLIP2 on page images", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "Nemotron-3.5-Embed-1B-BF16 (model card)", "url": "https://huggingface.co/nvidia/Nemotron-3.5-Embed-1B-BF16", "by": "NVIDIA", "read": "2026-11-11" }
  ],
  "review_by": "2027-02-11",
  "tags": ["nvidia", "nemotron", "embeddings", "retrieval", "multilingual"]
}
```

## What happened

NVIDIA released Nemotron 3.5 Embed 1B on October 20, 2026, on Hugging Face, a website that hosts AI models. It came
with a larger 8B sibling and an NVFP4 copy of the 1B, whose numbers are stored in NVIDIA's 4-bit format. It is a
bi-encoder: the question and the documents are turned into vectors separately, so the documents can be prepared in
advance. A text query, a passage, the image of a page, or an image with its text each becomes one vector of fixed
size, a list of numbers that stands for its meaning. A question typed in words can then find the page that answers
it, even when that page is a chart or a table. Its vision encoder, the part that reads images, comes from Mistral's
Ministral 3 model. NVIDIA evaluated text retrieval in 34 languages, including Arabic, French, Persian, Urdu and
Swahili, and image retrieval in 18, and reports the best results among models of its size. Its vectors can be cut to
their first 1024 or 512 numbers (dimensions) and remain effective once rescaled to length one (L2-normalised).

## Why it matters to Softanza

Softanza tests models on golden sets, fixed questions with known answers, and compares each model with a hand-written
floor, a program of fixed rules that a model must beat to be worth using. Retrieval is the one task where a small
model already beats its floor: all-MiniLM-L6-v2, a 25 MB embedding model trained on English, scored 1.00 against 0.50
on the support-desk sets. SigLIP2 turns images into vectors for the part of Softanza that handles images. Softanza
serves readers of Arabic and French as well as English, and Embed 1B is built for that mix, with pages as images too.

The stance is to watch, because the test that would judge it is the one to build first. The golden set on which
MiniLM was chosen is in English. With Arabic and French items in it, the model court, Softanza's bench that tests
models side by side on the same questions, can judge any multilingual challenger fairly, this one included. The model
is about forty times the size of MiniLM, and Softanza's engine would have to learn its design to run it, so it has to
win clearly to be worth it.

## What we do

- Propose to the intelligence part of Softanza's library, the part that runs AI models, Arabic and French items in the
  retrieval golden set.
- Look again by 2027-02-11.

## Sources

- NVIDIA, [Nemotron-3.5-Embed-1B-BF16 model card](https://huggingface.co/nvidia/Nemotron-3.5-Embed-1B-BF16), read
  2026-11-11. Results are NVIDIA's own.
