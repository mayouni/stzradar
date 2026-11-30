# MeMo trains a small model on question-answer pairs drawn from a set of documents and lets the main model question it in place of a search; it scores above search on long stories and equal to it on web questions, at 240 to 420 GPU-hours per set of documents

```json
{
  "id": "2026-11-26-memo-memory-as-a-model",
  "date": "2026-11-26",
  "updated": "2026-11-30",
  "title": "MeMo trains a small model on question-answer pairs drawn from a set of documents and lets the main model question it in place of a search; it scores above search on long stories and equal to it on web questions, at 240 to 420 GPU-hours per set of documents",
  "kind": "paper",
  "summary": "MeMo: Memory as a Model (arXiv 2605.15156, May 2026), by nine authors from NUS, A*STAR, the University of Tokyo, Liquid AI, MIT CSAIL and the Singapore-MIT Alliance, replaces a search over documents with a model. The usual way to let an AI answer from a set of documents (a corpus) is retrieval: search the documents through an index, then give the passages found to the model. In MeMo, a large model (32 billion parameters) turns the corpus into question-answer pairs, about 0.7 to 1.6 million per corpus. A smaller model, Qwen2.5-14B in the main setting, is trained further on those pairs (fine-tuned) and never reads the documents themselves. The main model is left unchanged and questions the smaller one in three stages. On NarrativeQA, a test of questions on long stories, with Gemini 3 Flash as the main model, MeMo scores 53.58% against 26.62% for dense retrieval and 23.21% for graph retrieval. On BrowseComp-Plus, a test of questions on web pages, graph retrieval scores 56.11% against MeMo's 54.22% with Qwen2.5-32B as the main model, and the two are equal with Gemini. When false documents are added, retrieval loses up to 6.22 points and MeMo stays level. Building the memory for one corpus costs about 240 to 420 hours of work on H200 graphics processors (GPU-hours). The figures are the authors' own.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Retrieval finds the passages that look like the question. It misses answers that are spread across a long story or across many documents. A model trained on the documents can hold those connections. The price is training it, and training it again when the documents change.",
    "maintainer": "Softanza runs small models on the machine that holds the data. MeMo's memory model is that kind of model, specialised to one set of documents. Two facts decide where it fits: its cost of 240 to 420 GPU-hours per set of documents, and its update by merging a new model into the old one. It fits a set of documents that changes rarely, many questions that cross documents, and a client who keeps the data on their own machines."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "cost", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "record MeMo in the needs map, Softanza's list of what its users need from AI and which method answers each need, as a candidate for a set of documents that changes rarely and whose questions span many documents, with its cost per set of documents; and when a client has documents of that kind, measure a small memory model trained on their question-answer pairs against retrieval with the same main model, counting accuracy, hours to build, and hours to take in a changed document", "state": "routed", "dates": {"proposed": "2026-11-26", "routed": "2026-11-26"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "MeMo: Memory as a Model", "url": "https://arxiv.org/abs/2605.15156", "by": "Ryan Wei Heng Quek, Sanghyuk Lee, Alfred Wei Lun Leong, Arun Verma, Alok Prakash, Nancy F. Chen, Bryan Kian Hsiang Low, Daniela Rus, Armando Solar-Lezama", "read": "2026-11-26"}
  ],
  "review_by": "2027-02-26",
  "tags": ["memory", "rag", "retrieval", "fine-tuning", "small-models", "model-merging", "long-documents"]
}
```

## What happened

Nine authors from the National University of Singapore, A*STAR, the University of Tokyo, Liquid AI, MIT CSAIL and the
Singapore-MIT Alliance published MeMo: Memory as a Model on arXiv, a public site for research papers (2605.15156, May
14, 2026, revised May 20). It gives a language model the knowledge of a set of documents, called a corpus, without
searching them.

The usual method is called retrieval. A program builds an index of the documents, searches it for the passages that
look most like the question, and gives those passages to the model, which writes the answer from them. MeMo replaces
that search with a second model, in three steps.

- **Build the memory.** A generator model, Qwen2.5-32B, reads the corpus in five steps. It extracts facts, merges
  them, checks them, finds the people, places and things they name (entities), and joins facts across documents. The
  result is question-answer pairs: about 1.64 million for BrowseComp-Plus, 1.28 million for NarrativeQA and 665,000
  for MuSiQue. These are three tests of question answering: questions on web pages, questions on long stories, and
  questions whose answer needs several steps.
- **Train the memory model.** A smaller model, Qwen2.5-14B in the main setting, is trained further on those pairs, a
  step called fine-tuning, and all of its numbers are changed. It never reads the documents themselves. Models of 1 to
  1.5 billion parameters were also tried.
- **Ask it.** The main model stays unchanged. It questions the memory model in three stages: looking for clues,
  identifying the entity the question is about, and asking for the answer. Then it writes its reply.

Accuracy in percent, with Qwen2.5-32B / Gemini 3 Flash as the main model. Dense retrieval finds passages by comparing
numbers that stand for their meaning; graph retrieval also follows the links between the entities the passages name.

| system | BrowseComp-Plus | NarrativeQA | MuSiQue |
|---|---|---|---|
| dense retrieval (NV-Embed-V2) | 50.67 / 57.00 | 20.59 / 26.62 | 37.47 / 46.60 |
| graph retrieval (HippoRAG2) | 56.11 / 66.33 | 21.39 / 23.21 | 42.17 / 57.00 |
| MeMo | 54.22 / 66.67 | 26.85 / 53.58 | 48.30 / 60.20 |
| the right passages given by hand | 79.67 / 88.33 | 51.42 / 60.41 | 62.83 / 73.00 |

When false documents are added to the corpus, the retrieval systems lose up to 6.22 points on BrowseComp-Plus, and
MeMo stays within its own variation. Changing the main model from Qwen2.5-32B to Gemini 3 Flash raises MeMo by 12 to
27 points, with no new training of the memory model.

**The cost.** Training is counted in GPU-hours: one hour of work by one graphics processor, here the H200. Generating
the pairs takes about 150 to 240 GPU-hours per corpus, and training the memory model 90 to 180 more. A new corpus can
be merged into an existing memory model for about a third less than training it again, with lower accuracy (34.47%
against 53.58% on NarrativeQA). The authors list three limits of their own work: the cost per corpus, how much the
memory model can hold, and the numbers of questions in each stage, which they did not adjust. Code and data come with
the paper as supplementary material.

A widely shared post presented the paper as the end of retrieval and as MIT's proof. The paper reports a comparison
on three tests, with MIT among six institutions, in which retrieval scores higher or equal on one of the three.

## Why it matters to Softanza

Softanza runs small models on the machine that holds the data, so that a client's documents stay on the client's own
machines. MeMo shows a second use for such a model: holding a set of documents itself. A question whose answer is
spread across a long text or across many documents is then answered from what the model learned, rather than from
passages found because they look like the question. The cost decides where this fits: documents that change rarely,
many questions that cross documents, and data that must stay with the client. Retrieval remains the right choice for
the rest: it needs no training, and its index changes as fast as the documents.

## What we do

- Route to the part of Softanza that works on AI models: record MeMo in the needs map, Softanza's list of what its
  users need from AI and which method answers each need, as a candidate with its cost per set of documents; and
  measure it against retrieval on the first client documents of that kind.
- Look again by 2027-02-26.

## Sources

- Ryan Wei Heng Quek and eight co-authors, [MeMo: Memory as a Model](https://arxiv.org/abs/2605.15156), arXiv,
  version 2 of May 20, 2026, read 2026-11-26 in its HTML version: the method in full, the results and appendices
  through a summary. All figures are the authors' own.
