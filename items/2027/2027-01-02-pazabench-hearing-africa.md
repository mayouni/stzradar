# PazaBench: 70 hearing models compared on 237 African languages

```json
{
  "id": "2027-01-02-pazabench-hearing-africa",
  "date": "2027-01-02",
  "title": "PazaBench: 70 hearing models compared on 237 African languages",
  "kind": "paper",
  "summary": "PazaBench, by Microsoft Research Africa in Nairobi, compares programs that write down speech in African languages. The paper tests 52 models on 39 languages; the public page now covers 70 models and 237 languages. Meta's free omniASR family leads in most of them. Its fast version comes close to its best one while running 17 times faster. Radar tried the smallest fast version, 366 megabytes, on 25 Hausa recordings: 172 word errors of 641, against 225 for the Hausa model Softanza uses, 966 megabytes in the form tested. The lead comes mostly from one recording, where the second model stopped after its first sentence, so a larger test must decide. The Whisper figures of the public page look too low for that model, and Radar explains why.",
  "stance": "learn",
  "relevance": "high",
  "level": "info",
  "audiences": [
    "developer",
    "user",
    "maintainer",
    "learner"
  ],
  "notice": {
    "developer": "Before you choose a hearing model for an African language, look at that language's own line on the PazaBench page. Then test two or three models on your own recordings.",
    "user": "Free programs now write down Hausa, Swahili or Kabyle with useful quality. In most other languages, read the text again before you trust it.",
    "maintainer": "Add omniASR 300M to the Hausa test, count character errors beside word errors, and check that a text covers the whole recording.",
    "learner": "An average over all models can mislead: it mixes the models that learned a language with those that never heard it. Look at the best ones first."
  },
  "areas": [
    "foundry",
    "aicha",
    "softanza",
    "zindara"
  ],
  "domains": [
    "models",
    "society",
    "devices"
  ],
  "concerns": [
    "correctness",
    "speed",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Propose omniASR 300M as a candidate for Hausa on a larger test, with character errors counted beside word errors and a check that the text covers the whole recording.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "PazaBench: Large-Scale ASR Benchmark for Low-Resource Languages in Africa",
      "url": "https://doi.org/10.24963/ijcai.symp.2026/22",
      "by": "Mercy Muchai, Nick Mumero Mwangi, Kevin Chege, Samuel Chege Maina",
      "read": "2027-01-02"
    },
    {
      "title": "PazaBench leaderboard",
      "url": "https://huggingface.co/spaces/microsoft/paza-bench",
      "by": "Microsoft Research Africa",
      "read": "2027-01-02"
    },
    {
      "title": "Omnilingual ASR (source code and models)",
      "url": "https://github.com/facebookresearch/omnilingual-asr",
      "by": "Meta",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of the paper",
      "url": "https://lnkd.in/p/dPnarC_G",
      "by": "Nick Mumero",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "speech",
    "african-languages",
    "hausa",
    "arabic",
    "evaluation",
    "omniasr"
  ]
}
```

## What happened

Four researchers of Microsoft Research Africa, in Nairobi, published PazaBench at the Third IJCAI Symposium in Africa. It gives
the same recordings to many hearing models and counts their errors. The paper covers 52 models and 39 languages. The public
page, renewed on December 7, 2026, covers 70 models, 237 languages and 1.3 million recordings.

Two counts are used. **Word errors** count each wrong word. **Character errors** count each wrong letter. In languages where
one word carries many pieces of meaning, one wrong letter spoils a long word, so the second count is fairer.

## What the paper finds

There are three ways to build a hearing model:

| How it is built | Example | Character errors | Speed on the test machine |
|---|---|---|---|
| A listener, then a language model that writes | omniASR-LLM-7B | 9 of 100 | 7.5 times real time |
| A listener that writes directly | omniASR-CTC-7B | 11 of 100 | 128 times real time |
| The same, much smaller | omniASR-CTC-300M | 16 of 100 | 639 times real time |

These are middle values over 39 languages, on a large graphics card. The announcement says that the way a model is built
counts more than its size. The table supports the first half: at equal size, writing directly is 17 times faster. It also
shows that size still matters: from 7 billion to 300 million numbers, errors rise from 11 to 16, and speed is five times
higher.

## Two figures to read with care

**Arabic is easier than the paper suggests.** The paper places Arabic among the least supported languages, with 98 character
errors in 100, and gives the writing system as a main cause. That figure is the middle of all 52 models, and 19 of them learned only
English: they write Latin letters whatever they hear. On the public page, the models that learned Arabic make 7 to 9 errors
in 100 for Egyptian and Libyan Arabic. What a model was taught explains more than the alphabet.

**The Whisper figures look wrong.** The page gives Whisper large 65 character errors in 100 for French read with African
accents. The same page gives 3 to a model made from Whisper large by further training. In Radar's own tests, Whisper *small*
made 74 word errors in 429 words of French, and 70 in 310 words of Arabic. So large a distance points to a setting of the test, such as the language
announced to the model, more than to the model itself. This is Radar's reading, offered as a question to the authors.

## What Radar tried

Radar took the smallest omniASR listener, in a compact form of 366 megabytes, and gave it the recordings of its own test, on
four threads of an ordinary computer, with no mention of the language.

| Language | omniASR 300M, word errors | For comparison |
|---|---|---|
| Hausa, 25 recordings | 172 of 641 | 225 for the Whisper small trained on Hausa that Softanza uses |
| Arabic, 15 recordings | 55 of 310 | 20 for TinyASR, 31 megabytes |
| French, 15 recordings | 104 of 448 | 43 for TinyASR's page |

- **For Hausa it is a serious candidate.** It makes fewer errors with a file less than half the size, and 229 character
  errors against 572.
- **The proof needs more recordings.** omniASR is better on 14 recordings, the other on 10. Chance alone could give this. Much
  of the distance comes from one recording: the present model wrote its first sentence and stopped, and 42 words were lost
  without a sign.
- **For Arabic and French, the small specialist wins**, by a wide margin and with a file ten times smaller.
- **It writes plain text**, without punctuation, and it is weak on numbers: "70km/h" came out as "kilm7".

## Why it matters to Softanza

- **Choose a model for each language.** One model for all of Africa is convenient, and it is rarely the best one for the
  language in front of you.
- **A text can be clean and incomplete.** A model that stops early leaves no error message. A program can compare the length
  of the recording with the number of words, and ask for a second look.
- **Our languages are within reach.** Hausa and Kabyle have free models with useful quality today. Tunisian Arabic and Zarma are
  absent from the page's list, and the page accepts new sets of recordings from anyone.

## What it prepares for later

A community could record its own language, send the recordings to this test, and see in one table which free model already
understands it best, and how much work remains.

## What we do

- RADAR-HAUSAHEARING-01, to the intelligence desk: omniASR 300M for Hausa on a larger test, character errors beside word errors,
  and a check that the text covers the whole recording.
- **A correction to our own pages.** In the entries on [tinyasr-web](2027-01-02-tinyasr-web-hearing-in-a-page.md) and
  [Sirocco](../2026/2026-12-19-sirocco-asr-arabic-dialects.md), Radar said that models misheard "06:30 and 07:30" as "36 and 37".
  Several independent models write the same thing, one of them in full words: the speaker reads the hours that way. The
  models heard well, and both entries are corrected.

## Sources

- [The paper](https://doi.org/10.24963/ijcai.symp.2026/22), IJCAI proceedings, pages 197 and following
- [The public page](https://huggingface.co/spaces/microsoft/paza-bench), third version, read on January 2, 2027
- [Omnilingual ASR](https://github.com/facebookresearch/omnilingual-asr), Apache 2.0; compact file from the
  [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project
- Radar's own test, January 2, 2027: FLEURS recordings; punctuation, accents of spelling in Arabic and the hooked letters of Hausa set aside on both sides
