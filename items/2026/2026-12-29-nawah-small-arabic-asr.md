# Nawah 1.1: a very small Arabic speech model reaches ninth place of 44, and its neighbour is free to use

```json
{
  "id": "2026-12-29-nawah-small-arabic-asr",
  "date": "2026-12-29",
  "title": "Nawah 1.1: a very small Arabic speech model reaches ninth place of 44, and its neighbour is free to use",
  "kind": "release",
  "summary": "Nawah Arabic ASR 1.1, by the engineer Ahmed Wasfy, writes down Arabic speech with 62.7 million parameters, the numbers a model learns. On the Open Universal Arabic ASR Leaderboard it gets 29.72% of the words wrong on average, ninth of 44 systems, ahead of models up to hundreds of times larger. An earlier model of the same family was trained from zero on 8,723 hours of speech with one graphics card. The page of version 1.1 states that no licence is granted, so it is a result to learn from. For a product, the leaderboard shows a neighbour: cohere-transcribe-2.0-nano, 450 million parameters, 22.29% on the same test, under the Apache 2.0 licence, with Arabic and French among its 14 languages.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner", "user"],
  "notice": {
    "developer": "Read the licence line before the score. Nawah 1.1 grants none; cohere-transcribe-2.0-nano is under Apache 2.0, and small versions of about 284 MB exist for ordinary computers.",
    "maintainer": "The Arabic speech model that Softanza uses today is a file of 3.2 GB. A model of 450 million parameters with a better leaderboard score deserves a measurement on the same recordings.",
    "learner": "A small model that learns one language well can pass a giant that learned a hundred. Choose the task first, then the size.",
    "user": "Speech recognition in Arabic can run on your own computer, so a recording can be written down without leaving it. Clear speech works well; everyday dialect still needs a careful second reading."
  },
  "areas": ["softanza", "foundry", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["sovereignty", "cost", "correctness", "speed"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Measure cohere-transcribe-2.0-nano beside Voxtral and Whisper small on the same recordings in Arabic and French: errors, memory and time on an ordinary processor.",
      "state": "routed",
      "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Nawah Arabic ASR 1.1-final (model card)", "url": "https://huggingface.co/oddadmix/nawah-arabic-asr-1.1-final", "by": "oddadmix (Ahmed Wasfy)", "read": "2026-12-29"},
    {"title": "Nawah-ASR-60M-Max-Arabic (model card)", "url": "https://huggingface.co/oddadmix/Nawah-ASR-60M-Max-Arabic", "by": "oddadmix (Ahmed Wasfy)", "read": "2026-12-29"},
    {"title": "Open Universal Arabic ASR Leaderboard", "url": "https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard", "by": "Elm Research Center", "read": "2026-12-29"},
    {"title": "cohere-transcribe-2.0-nano (model card)", "url": "https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano", "by": "Cohere and Cohere Labs", "read": "2026-12-29"}
  ],
  "review_by": "2027-03-29",
  "tags": ["speech-recognition", "arabic", "small-models", "dialects", "licence"]
}
```

## What happened

A speech recognition model listens to a recording and writes the words. The usual measure is the **word error rate**: of
100 words spoken, how many are written wrongly, forgotten or added. Lower is better.

The Open Universal Arabic ASR Leaderboard, kept by the Elm Research Center, averages this measure over six collections of
Arabic speech. On December 9, 2026, it added Nawah 1.1:

| model | parameters | average word errors | licence |
|---|---|---|---|
| Sirocco-ASR-v1, first of the 44 | 2.1 billion | 19.34% | non-commercial |
| cohere-transcribe-2.0-nano | 450 million | 22.29% | Apache 2.0 |
| **Nawah 1.1, ninth** | **62.7 million** | **29.72%** | none granted |
| Qwen3-Omni-30B | 30 billion | 30.71% | see its page |
| Whisper large-v3 | 1.55 billion | 36.86% | see its page |

The figures in the announcement agree with the leaderboard.

## Reading the average

The six collections are very different, and Nawah's place changes with them:

| collection | Nawah's errors | its place |
|---|---|---|
| MASC, clean recordings | 12.19% | 2nd |
| MASC, noisy recordings | 24.41% | 5th |
| Casablanca, everyday dialects | 55.81% | 8th |
| SADA, Saudi broadcasts | 46.93% | 17th |
| MGB-2, news broadcasts | 17.26% | 19th |
| Common Voice, sentences read by volunteers | 21.70% | 27th |

So the model is excellent on one kind of recording and ordinary on another. Choose by the collection that resembles your
own recordings, and keep the average for a first look.

One more detail: the best score uses a second file, a language model of 362 MB that helps choose between similar words. Without it, the
author measures 30.75% in place of 30.00%, several times faster. For a small device, that second mode is the one to look at.

## Three good practices to borrow

The page of the sister model, Nawah-ASR-60M-Max-Arabic, is a careful piece of work:

- **It looks for test recordings inside its training recordings.** The author compared the sound of all 1.79 million
  training clips with the 46,846 test clips, found 39 in common, removed them and measured again: the score moved by
  0.007 points. Before that, the detector itself was tested and found 97.9% of planted copies.
- **It separates spelling from hearing.** Arabic writers often exchange ة and ه at the end of a word. Counting them as the same letter
  takes Nawah 1.1 from 30.00% to 26.58%. A reader then knows which part of the error is a matter of spelling.
- **It gives its cost.** 8,723 hours of speech, one pass, one RTX 5090 graphics card. A single engineer can
  train a useful model for one language.

## Why it matters to Softanza

Softanza hears Arabic with Voxtral, a file of 3.2 GB under the Apache 2.0 licence. A much smaller model that hears as
well would let a telephone, a school computer or a small box in an office do the same work.

Nawah proves that the size can fall. Its licence line keeps it as a source of ideas. The model of Cohere can be used:

- its licence is Apache 2.0, and its download asks for no account;
- its maker reports 4.35% word errors in Arabic and 4.31% in French on FLEURS, the collection from which Softanza took its own test recordings;
- versions prepared by other developers for ordinary computers weigh from 284 MB;
- its page states its limits: it transcribes complete recordings, it does not tell speakers apart, and it makes about twice as many errors as its larger
  sister when two languages mix in a sentence.

That last point deserves a test of its own in Tunisia, where Arabic and French often share a sentence.

## What it prepares for later

A small model for Tunisian speech becomes a realistic project: some thousands of hours of recordings with permission, one
graphics card, and a test set kept apart from the start. The recordings are the difficult part, far more than the machine.

## What we do

- RADAR-SMALLHEARER-01, to the intelligence desk: measure cohere-transcribe-2.0-nano beside the present models, on the
  same recordings in Arabic and French.
- Look again by 2027-03-29, for a licence on Nawah and for new small Arabic models.

## Sources

- oddadmix, [Nawah Arabic ASR 1.1-final](https://huggingface.co/oddadmix/nawah-arabic-asr-1.1-final) and
  [Nawah-ASR-60M-Max-Arabic](https://huggingface.co/oddadmix/Nawah-ASR-60M-Max-Arabic). Radar read the pages and ran none of the models.
- Elm Research Center, [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard), read on 2026-12-29.
- Cohere and Cohere Labs, [cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano).
