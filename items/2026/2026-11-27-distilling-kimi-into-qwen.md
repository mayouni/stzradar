# Together AI teaches the small model Qwen3.8-27B to translate into Lao from 4,000 translations by the large model Kimi-K3.1-Pro, for $260 in all, reaching 93% of the large model's score while a language it was not trained on keeps its level

```json
{
  "id": "2026-11-27-distilling-kimi-into-qwen",
  "date": "2026-11-27",
  "updated": "2026-11-30",
  "title": "Together AI teaches the small model Qwen3.8-27B to translate into Lao from 4,000 translations by the large model Kimi-K3.1-Pro, for $260 in all, reaching 93% of the large model's score while a language it was not trained on keeps its level",
  "kind": "practice",
  "summary": "Together AI, a company that runs AI models for its customers, published on November 26, 2026 (Zain Hasan and Sonny Khan) how it taught the model Qwen3.8-27B to translate English into Lao from the translations of a larger model, Kimi-K3.1-Pro. This is called distillation: a large model, the teacher, produces examples, and a smaller model, the student, is trained on them. The two models cut text into pieces (tokens) in different ways, so the teacher passes only text. It translates sentences from FLORES-200, a public set of test sentences in many languages, and from Wikipedia, always choosing its most likely words (temperature 0) and without reasoning first. A filter keeps the translations written at least 70% in the Lao alphabet. The student is trained on them with LoRA, a method that trains a small set of added numbers rather than the whole model. On chrF++, a translation score from 0 to 100, the student's Lao rises from 5.5 to 44.3, against 47.5 for the teacher. Its Thai, which was mixed into the training data, rises from 46.7 to 47.8. Training on 945 human Lao translations alone scores 44.7 on Lao and drops Thai to 5.3. The teacher's 4,000 Lao translations cost $7.46, and all the experiments $260. Training on five languages at once raised Northern Sotho from 32.7 to 48.0 and Zulu from 37.7 to 39.2. The figures are the authors' own.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "learner": "A large AI model can teach a small one a new language from its own translations. Check the languages the small one already knew, because it can forget them.",
    "developer": "A large model's translations can teach a small one a language it barely knows, for a few dollars of the large model's text. Measure a language you did not train on as well: training on Lao alone took the student's Thai from 46.7 to 5.3.",
    "maintainer": "Softanza measures its models language by language, and runs small models on the machine that holds the data. This method moves a large model's skill in one language into a small model, with text alone, even when the two cut text into tokens in different ways. It is the way to raise a language where the local model scores lower, measured with a second language, a guard language, checked beside it."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models", "data"],
  "concerns": ["cost", "correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "for each language in Softanza's table of measured languages where a small local model scores lower than a large one, generate the large model's translations of public sentences, keep those written in the right alphabet, train the small model on them with a guard language mixed in, and measure on sentences kept out of the training the target language, the guard language, and the cost of the large model's text", "state": "routed", "dates": {"proposed": "2026-11-27", "routed": "2026-11-27"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Distilling Kimi into Qwen", "url": "https://www.together.ai/blog/distilling-kimi-into-qwen", "by": "Zain Hasan and Sonny Khan, Together AI", "read": "2026-11-27"},
    {"title": "post-training cookbook: distillation", "url": "https://github.com/togethercomputer/post-training-cookbook/tree/main/post_training_cookbook/distillation", "by": "Together AI", "read": "2026-11-27"}
  ],
  "review_by": "2027-02-27",
  "tags": ["distillation", "translation", "low-resource-languages", "lora", "fine-tuning", "small-models", "multilingual"]
}
```

## What happened

Zain Hasan and Sonny Khan of Together AI, a company that runs AI models for its customers, published on November 26,
2026 how they taught the model Qwen3.8-27B to translate English into Lao. Qwen3.8-27B has 27 billion parameters, the
numbers a model learns, and barely wrote Lao before. It learned from the translations of a larger model,
Kimi-K3.1-Pro. This method is called distillation: the large model, the teacher, produces examples, and the smaller
model, the student, is trained to do the same.

- **Why text and not probabilities.** A model reads text cut into pieces called tokens; the part that cuts it is the
  tokenizer. One form of distillation trains the student on the teacher's probabilities for each of the student's
  tokens, and in practice that needs both models to use the same tokenizer. Kimi and Qwen use different ones. So the
  teacher passes only text, and the student is trained on it as ordinary examples, written in the student's own chat
  template, the fixed layout in which it receives a conversation.
- **The teacher's text.** Kimi translated 997 sentences from FLORES-200, a public set of test sentences in many
  languages, and 4,000 English Wikipedia sentences. It always chose its most likely words (temperature 0) and did not
  reason before answering (thinking off). With reasoning on, it scored lower on Lao (43.5 against 47.3) and used about
  eight times the tokens. A filter kept the translations written at least 70% in the alphabet of the target language,
  which removed 4% of the Lao.
- **The training.** LoRA trains a small set of added numbers rather than all of the student's numbers; here at rank
  64, the size of that added set. The training corrected only the tokens of the answers (with the usual measure of
  error, cross-entropy), on groups of 16 examples, with a learning rate, the size of each correction, rising to at most
  1e-4. A step took about 3 seconds on B200 graphics processors; the best Lao run used its machine for 46 minutes.
- **The price.** The teacher's 4,000 Lao translations cost $7.46, and all the experiments $260.

The score is chrF++, which compares a translation with a reference translation letter by letter and word by word, from
0 to 100. It was measured on the FLORES test sentences (1,012 Lao sentences, 300 Thai):

| run | Lao | Thai |
|---|---|---|
| Qwen3.8-27B as published | 5.5 | 46.7 |
| trained on 945 human Lao translations | 44.7 | 5.3 |
| distilled, Lao only | 41.8 | 44.3 |
| distilled, Lao and Thai | 41.9 | 47.4 |
| distilled, Lao and Thai, four times the Lao | 44.3 | 47.8 |
| Kimi-K3.1-Pro, the teacher | 47.5 | 49.9 |

Every distilled run writes Lao in the Lao alphabet on all sentences, against 11% for the published model. The authors
note that the human translations score higher partly because the test sentences were translated by the same process.
A set of added numbers trained on five languages at once (8,871 examples) raised Northern Sotho from 32.7 to 48.0
(teacher 50.7), Yoruba from 20.7 to 25.7 (27.7), Zulu from 37.7 to 39.2 (50.3), where 1 to 2% of outputs fell into
repeating the same words, and Thai from 46.7 to 48.0. The programs used are in Together's post-training cookbook, a
public collection of examples of training a model after its first training.

## Why it matters to Softanza

Softanza measures its models language by language, and runs small models on the machine that holds the data. In the
languages its users write, a small local model often scores lower than a large one. This post gives a measured,
low-cost way to raise it: a large model's translations, filtered by alphabet, taught to a small model as plain text,
so the two models need not use the same tokenizer. Two of its lessons apply to Softanza as they stand. First, mix into
the data a language you are not teaching, and measure it: training on one language alone damaged another. Second,
when the task is translation, use the teacher without reasoning: it scored higher with an eighth of the tokens.

## What we do

- Route to the part of Softanza that works on AI models: for each language where the local model scores lower,
  distil a large model's translations into it with a guard language mixed in, and measure the target language, the
  guard language and the cost of the teacher's text.
- Look again by 2027-02-27.

## Sources

- Zain Hasan and Sonny Khan, [Distilling Kimi into Qwen](https://www.together.ai/blog/distilling-kimi-into-qwen),
  Together AI, November 26, 2026, read 2026-11-27 in full; and the
  [distillation scripts](https://github.com/togethercomputer/post-training-cookbook/tree/main/post_training_cookbook/distillation)
  it links. All figures are the authors' own.
