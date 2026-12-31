# audio.cpp: one free engine for hundreds of sound models, and why a number should be written in words before it is spoken

```json
{
  "id": "2026-12-31-audio-cpp-many-voices-one-engine",
  "date": "2026-12-31",
  "title": "audio.cpp: one free engine for hundreds of sound models, and why a number should be written in words before it is spoken",
  "kind": "release",
  "summary": "audio.cpp, by Liang Wang and 224 contributors, runs speech and music models on one's own computer with a single program in C++, under Apache 2.0. Its author counts 232 models after six months. The project is also a good map: for each model it lists the languages and says whether its licence allows commercial use. From that map, Radar took one voice model that speaks Arabic and French, Supertonic 3, and asked a second model to write down what it heard. The speech is very clear: 11 words of 310 came back different in Arabic and 21 of 429 in French. Numbers are the weak point. Of eight Arabic sentences with a number in digits, five came back with a wrong number. With the same numbers written in words, all eight came back right.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user", "learner"],
  "notice": {
    "developer": "Before a program speaks a price, a date, an hour or a dose in Arabic, write the number in words. In Radar's test this took the correct numbers from three of eight to eight of eight.",
    "maintainer": "Test a voice by having another model write down what it said, and look at the numbers first. A wrong number is spoken with the same confidence as a right one.",
    "user": "When a machine reads you a number that matters, check it on the screen.",
    "learner": "A voice model learns to turn letters into sound. The digits 1988 give it no letters, so it has to guess the words."
  },
  "areas": ["softanza", "aicha", "studio", "narrations"],
  "domains": ["models", "devices"],
  "concerns": ["correctness", "sovereignty", "clarity"],
  "actions": [
    {
      "area": "softanza",
      "do": "Write numbers in words before an Arabic voice speaks them, with a test that listens back; and measure Supertonic 3 beside the small Arabic voices already proposed.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "audio.cpp (source code)", "url": "https://github.com/0xShug0/audio.cpp", "by": "Liang Wang and contributors", "read": "2026-12-31"},
    {"title": "Model licenses", "url": "https://github.com/0xShug0/audio.cpp/blob/main/docs/model_licenses.md", "by": "audio.cpp", "read": "2026-12-31"},
    {"title": "Text normalization", "url": "https://github.com/0xShug0/audio.cpp/blob/main/docs/framework/text_normalization.md", "by": "audio.cpp", "read": "2026-12-31"},
    {"title": "Supertonic 3 (model card)", "url": "https://huggingface.co/Supertone/supertonic-3", "by": "Supertone", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["text-to-speech", "arabic", "french", "on-device", "numbers", "licence", "ggml", "measured"]
}
```

## What happened

On December 31, 2026, Liang Wang looked back on six months of audio.cpp. A sound model usually arrives with its own Python program and its own long list of
libraries. audio.cpp replaces them with one program in C++ that reads many models. It runs on Windows, Linux and macOS, with a graphics card or with the processor alone.

The figures of the post: 232 models, 354 variants, 224 contributors, and 75 million downloads of its files. The project's page, read the same day, counts 191 families of models
and more than 287 variants; the two pages count in different ways.

Its models speak, listen, clone a voice, separate the instruments of a song, or compose music. TinyASR, which Radar measured the same day, is among them.

## What is worth borrowing from the project

- **A table of licences.** The engine is free, and each model keeps its own licence. The project lists them one by one, with a plain answer for commercial use: yes, no,
  or under a condition, and the date when the line was checked. Several well-known Arabic voices are reserved for non-commercial use.
- **A checklist for a new model.** A contributor first looks for the parts that already exist, then shows that the new version gives the same results as the original.
- **A grammar of Arabic numbers.** 109 lines of code turn a number into Arabic words, masculine or feminine, with the right case. The authors compared 5,360 forms with an
  independent program and found them equal.

## What Radar measured

Radar chose Supertonic 3 from the list, because one model of 398 megabytes speaks both Arabic and French and its licence allows commercial use. Radar ran the
files published by its maker, on an ordinary processor.

**The method is a round trip.** The voice reads a sentence whose text is known. A second model, cohere-transcribe-2.0-nano, writes what it hears. The two texts are compared.

| the same sentences | read by a person, wrong words | read by Supertonic 3, wrong words |
|---|---|---|
| Arabic, 310 words | 14 | **11** |
| French, 429 words | 36 | **21** |

The voice is at least as easy to understand as the recordings of real readers. It spoke 195 seconds of Arabic in 74 seconds on a busy computer.

**Then the numbers.** Most of the mistakes in Arabic were in two sentences with digits. So Radar wrote eight everyday sentences twice: once with digits, once with the number
in words.

| in the text | what was heard with digits | with the number in words |
|---|---|---|
| 08:30 | eight and thirty | right |
| 25 | right | right |
| 1988 | **1975** | right |
| 347 | **words without meaning** | right |
| 270 | right | right |
| 2027 | **words without meaning** | right |
| 12.5% | **18.7%** | right |
| 1500 | **505** | right |

The danger is in the third line: the sentence sounds perfect, and the year is false. In French, one number of the test was damaged in the same way: 1100.

The round trip says that the words can be understood. It cannot judge the melody of the voice or the short vowels at the end of the words. For that, a person must listen.

## A detail about licences

Supertonic 3 is under OpenRAIL-M: commercial use is allowed, with a list of forbidden uses that passes on to every product. One of them is giving medical advice. A health project
reads this list before choosing the voice.

## Why it matters to Softanza

- **Aicha speaks to people at work.** Prices, quantities, dates and hours are the heart of such a conversation, and they are exactly where a voice goes wrong.
- **The remedy is a rule, and it works with every voice.** A program knows how to write a number in words, with certainty. The voice then reads letters.
- **Studio and Narrations read lessons aloud.** The same step protects the numbers of a mathematics lesson.

## What it prepares for later

A test that listens back can run each time a voice changes. It takes sentences with the numbers people really use, has them spoken, and compares the numbers it hears with the
numbers of the text. One wrong number is enough to refuse the voice.

## What we do

- RADAR-SPOKENNUMBER-01, to the sound desk: numbers in words before speech, a round-trip test, and Supertonic 3 beside the small Arabic voices.
- Look again by 2027-06-30.

## Sources

- Liang Wang and contributors, [audio.cpp](https://github.com/0xShug0/audio.cpp), revision 9297cc8, with its
  [table of licences](https://github.com/0xShug0/audio.cpp/blob/main/docs/model_licenses.md) and its
  [reading of numbers](https://github.com/0xShug0/audio.cpp/blob/main/docs/framework/text_normalization.md).
- Supertone, [Supertonic 3](https://huggingface.co/Supertone/supertonic-3), revision 3cadd1e.
- Radar's own test, December 31, 2026: voice F1, eight steps, four threads; sentences of the FLEURS collection; free spelling marks set aside. audio.cpp itself was read; the
  voice ran through the files of its maker.
