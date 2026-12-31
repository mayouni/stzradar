# Xing4.1-Flash: a large open model from China Telecom, and the price of Arabic

```json
{
  "id": "2026-12-31-xing-4-1-flash-and-the-price-of-arabic",
  "date": "2026-12-31",
  "title": "Xing4.1-Flash: a large open model from China Telecom, and the price of Arabic",
  "kind": "release",
  "summary": "China Telecom published Xing4.1-Flash on December 30, 2026, free to use and sell (Apache 2.0). It is made for programming and for agents that work alone during a long task. Its makers say they trained it on 8,192 Huawei chips, and that they drew the model to suit these chips. They also rebuilt its vocabulary for code. Radar measured what this vocabulary does to Arabic: 267 sentences cost 32,387 tokens, against 12,885 with the previous model of the same family and 11,577 with Qwen3. In Arabic, this model therefore reads two and a half times more pieces for the same text. A vocabulary is a file of 10 MB that can be read in seconds, so it is the first thing to check before choosing a model for Arabic.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Before you download a large model, fetch only its vocabulary file and count the tokens of a few pages in your own language. The test takes seconds, and it tells you what each page will cost.",
    "maintainer": "Xing4.1-Flash weighs 572 GB and needs several large graphics cards. For Arabic, prefer a model whose vocabulary was made with Arabic in it.",
    "learner": "A language model reads pieces of words, called tokens. When its vocabulary knows a language badly, it reads that language almost letter by letter."
  },
  "areas": ["softanza", "aicha", "stzlib.intelligence"],
  "domains": ["models"],
  "concerns": ["sovereignty", "cost", "speed"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Make the token cost of Arabic and French the first test of any candidate model, from its vocabulary file alone, before its weights are downloaded.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Xing4.1-Flash, model card", "url": "https://huggingface.co/XingChen-AGI/Xing4.1-Flash", "by": "China Telecom Artificial Intelligence Technology", "read": "2026-12-31"},
    {"title": "TeleChat to Xing4 (abstract)", "url": "https://arxiv.org/abs/2611.22115", "by": "China Telecom", "read": "2026-12-31"},
    {"title": "Xing4.0-29B-A4B, model card", "url": "https://huggingface.co/XingChen-AGI/Xing4.0-29B-A4B", "by": "China Telecom Artificial Intelligence Technology", "read": "2026-12-31"},
    {"title": "FLEURS, test sentences in Arabic, French and English", "url": "https://huggingface.co/datasets/google/fleurs", "by": "Google", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["open-weights", "tokenizer", "arabic", "french", "mixture-of-experts", "ascend", "agents", "sovereignty"]
}
```

## What happened

China Telecom, a national telephone operator, published a large language model with its weights: 285 billion numbers, of which 17 billion work on each token. It writes programs and
drives agents, and it can hold a million tokens in view. Anyone may use it, change it and sell what they build on it.

## What is interesting in how it was made

**The model was drawn for its machine.** The chips used are strong at multiplying large tables of numbers, and slower at the small operations between two multiplications.
So the makers chose a model with fewer and wider layers: more of the work the chip likes, less of the work it does slowly. This is a good lesson for any program: look at the machine
first, then choose the shape of the work.

**The vocabulary was drawn for code.** A model reads pieces of text called tokens. The makers gathered programs and the traces of agents, and gave the frequent pieces a token of their own.
They report that the same code takes 23% fewer tokens.

## What Radar measured

A vocabulary has a fixed number of places: 131,072 here. When some languages take more, others keep less. Radar counted the tokens of the same 267 sentences in three languages:

| text | Xing4.1 | Xing4.0, the previous one | Qwen3 |
|---|---|---|---|
| Arabic | **32,387** | 12,885 | 11,577 |
| French | 10,679 | 11,387 | 11,291 |
| English | 7,179 | 7,197 | 7,155 |

French and English cost about the same everywhere. **In Arabic, Xing4.1 needs two and a half times more tokens than the model before it.** The 30,005 characters of the test became 32,387
tokens: more tokens than characters. The reason is visible in the file. It holds 2 Arabic pieces of two letters or more; Qwen3 holds 3,388.

For a person who works in Arabic, this means slower answers, a higher price when tokens are paid, and a memory that fills sooner.

## How to read the announcement

- **The training on Huawei chips is the makers' own account.** It is detailed and credible, and it comes from them alone.
- **The scores are mixed, and the card says so.** It leads in several programming tests and is behind in others. Most of the comparisons were made by the makers; some come from an outside
  laboratory, and are marked.
- **"Flash" is a family name.** The files weigh 572 GB. A computer on a desk is far too small.
- **A smaller sister exists:** Xing4.0-29B-A4B, whose compressed files start at about 12 GB. It keeps the earlier vocabulary, much better for Arabic. Its card names English and Chinese
  as its languages, so its quality in Arabic remains to be tried.

## Why it matters to Softanza

- **Aïcha speaks Arabic and French first.** The cost of Arabic is a property of the model, fixed before the first question. It belongs at the top of the list when a model is chosen.
- **The test is almost free.** It takes one file of 10 MB and two seconds, where the weights take gigabytes and an evening.
- **An independent path exists.** A complete model made on other chips than the usual ones shows that a country, or a group of countries, can choose its own tools.

## What it prepares for later

One day, a model may be adapted for our region and for Haro. The vocabulary is then the first decision. Xing4.1 shows what is won when a vocabulary is made for a purpose, and what is
lost for the languages left outside. Arabic, French and the words of our own programs would each receive their places from the start.

## What we do

- RADAR-VOCABFIRST-01, to the intelligence desk: the token cost of Arabic and French becomes the first test of a candidate model.
- Look again by 2027-06-30, for outside measures of the model.

## Sources

- China Telecom, [Xing4.1-Flash](https://huggingface.co/XingChen-AGI/Xing4.1-Flash) and [Xing4.0-29B-A4B](https://huggingface.co/XingChen-AGI/Xing4.0-29B-A4B);
  [the technical report](https://arxiv.org/abs/2611.22115), abstract.
- The sentences come from [FLEURS](https://huggingface.co/datasets/google/fleurs) (CC BY 4.0). The counts were made by Radar on December 31, 2026, with the vocabulary files of the three models; the
  count for Xing4.0 uses Radar's own reader of its file.
