# Very small AI models, of 8 to 30 million parameters, write the first four to eight words of an answer on the user's own device in 55 ms while a large model on a remote server writes the rest; people rated the joined answer as good as the large model's alone, or better, in 75.6% of judgments

```json
{
  "id": "2026-11-28-micro-language-models",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "Very small AI models, of 8 to 30 million parameters, write the first four to eight words of an answer on the user's own device in 55 ms while a large model on a remote server writes the rest; people rated the joined answer as good as the large model's alone, or better, in 75.6% of judgments",
  "kind": "paper",
  "summary": "Wen Cheng, Tuochao Chen, Karim Helwani, Sriram Srinivasan, Luke Zettlemoyer and Shyamnath Gollakota, of the University of Washington and Meta AI, present 'micro language models' at EMNLP 2026, a research conference on computer processing of language (pages 3240-3264). A model's parameters are the numbers it learns; their count measures its size. These models have 8.8 to 29.5 million parameters, and were trained from the start on 1.485 billion tokens (pieces of words) of chat. On the device the user holds, a micro model writes the first 4 to 8 words of an answer and shows them at once. A large model on a remote server (a 'cloud' model) then receives those words, is told to continue them rather than to answer from the start, and finishes the sentence. On an Orange Pi, a small cheap computer on one board, the 28-million-parameter model gives its first token in 45 ms and four words in 55 ms; a cloud answer takes 0.2 to 5 seconds or more to start. The cloud model must correct the opening words in 3.7% of answers when they are 4 words long, 8.4% at 8 and 16.4% at 16. Of 25 participants' judgments, 33.6% preferred the joined answer, 42.0% judged it equal and 24.4% preferred the cloud's answer alone; in a live test 10 participants preferred the joined answer in 42 of 50 trials. The trained model and a demonstration are published. The figures are the authors' own.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "The wait before the first word is what a user notices most. A model small enough to run on a watch can write the first words while a large model on a server writes the rest. Keep the opening words the small model commits to 4 to 8 words: at that length the large model rarely has to correct them.",
    "maintainer": "Softanza places each AI model where the data and the user are. This paper adds one more placement: a very small model on the device for the first words, a large model for the rest, joined in the middle of a sentence. It also gives a figure to measure Softanza's own small models against: the time to the first word on the user's machine.",
    "learner": "A very small AI program on your watch can start an answer at once while a big AI program on a distant computer writes the rest, so you do not wait for the first word."
  },
  "areas": ["aicha", "harobanda-edge"],
  "domains": ["models", "devices", "interfaces"],
  "concerns": ["speed", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "on the client's machine, measure the time to the first word of the local answer, beside the time to the whole answer; and evaluate a very small 'opener' model that writes the first 4 to 8 words while the chosen model continues, counting how often the continuation must correct the opening words", "state": "routed", "dates": {"proposed": "2026-11-28", "routed": "2026-11-28"}}
  ],
  "status": "routed",
  "confidence": "reported",
  "sources": [
    {"title": "Micro Language Models Enable Instant Responses", "url": "https://aclanthology.org/2026.emnlp-main.141/", "by": "Wen Cheng, Tuochao Chen, Karim Helwani, Sriram Srinivasan, Luke Zettlemoyer, Shyamnath Gollakota", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["small-models", "on-device", "latency", "wearables", "collaborative-generation", "edge"]
}
```

## What happened

Wen Cheng and Tuochao Chen, with Karim Helwani and Sriram Srinivasan of Meta AI and Luke Zettlemoyer and Shyamnath
Gollakota of the University of Washington, presented the paper Micro Language Models Enable Instant Responses at
EMNLP 2026, a research conference on computer processing of human language, held in Budapest (pages 3240 to 3264).
The paper is published under CC BY 4.0, a licence that lets anyone reuse it if they name the authors.

- **The models.** A language model is a program that writes text one token at a time; a token is a word or a piece
  of a word. A model's parameters are the numbers it learns in training, and their count measures its size. These
  models have 8.8 to 29.5 million parameters, where large chat models have billions. They were trained from the start
  on 1.485 billion tokens of cleaned chat, then fine-tuned (trained further on a narrower set of examples) on 323.4
  million more. Between 14 and 29 million parameters, they give short answers in a conversation about as well as
  several models of 70 to 256 million.
- **How the two models share an answer.** The micro model writes the first 4 to 8 words on the device and shows them
  at once, without waiting for a check. The large model on a remote server receives the question and those words. It
  is told to continue the words rather than to answer from the start, and it finishes the sentence. Adults read about
  4 words a second, so 4 to 8 words keep the reader busy for 1 to 2 seconds while the server answers.
- **When the first words are wrong.** The authors tried three ways for the large model to correct them: saying
  openly that they were wrong, turning the sentence naturally in a new direction, and turning it with humour.
  Participants preferred the natural turn and the humour to the open correction.

In the table, "first token" is the time until the first piece of the answer appears. The model first reads the whole
question (called prefill), then writes its first piece (called decode).

| measure | figure |
|---|---|
| first token, 28M model on an Orange Pi | 45 ms (prefill 42 ms, first decode 3 ms) |
| four words, same | 55 ms |
| first token of an answer from a server model, under light to moderate load | 0.2 to 5+ s |
| answers the server model must correct, when the opening is 4 / 8 / 16 words | 3.7% / 8.4% / 16.4% |
| 25 participants: joined answer preferred / equal / server model alone preferred | 33.6% / 42.0% / 24.4% |
| live test, 10 participants: joined answer preferred | 42 of 50 trials |

An Orange Pi is a small, cheap computer built on a single board. The large server models were Qwen2.5-72B and
Qwen3-235B-A22B, two open models from the Chinese company Alibaba. The best joined setting also did better than
Qwen3-0.6B, a small model of the same family, running alone. The authors state the scope of the work: everyday
conversation, one question and one answer at a time. Long questions, exact arithmetic and specialised words make
corrections more frequent, and the Orange Pi stands in for the chip of a wearable device such as a watch. The trained
model and a demonstration are at ulm.cs.washington.edu.

## Why it matters to Softanza

Softanza places each AI model where the data and the user are, and it measures its small models by what they get
right and what they cost. This paper measures what a user notices first: the wait before the first word. It shows
that a model of 28 million parameters is enough to start an answer, and that a large model can continue it in the
middle of a sentence. For Softanza, that gives a placement to evaluate, a very small opening model on the client's
machine with the chosen model behind it. It also gives a figure to report for every way Softanza answers: the time to
the first word on the user's own machine.

## What we do

- Send to the intelligence plane, the part of Softanza's library that runs AI models: measure the time to the first
  word of a local answer, and evaluate a very small opening model, counting how often its words must be corrected.
- Look again by 2027-02-28.

## Sources

- Wen Cheng and five co-authors, [Micro Language Models Enable Instant Responses](https://aclanthology.org/2026.emnlp-main.141/),
  EMNLP 2026, read 2026-11-28 in its PDF: the introduction, the method, the results, the user studies and the
  limitations. All figures are the authors' own.
