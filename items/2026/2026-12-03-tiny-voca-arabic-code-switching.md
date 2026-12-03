# tiny-voca-arabic-code-switching: an 18 MB voice that reads Arabic with English words in the same sentence, on a processor

```json
{
  "id": "2026-12-03-tiny-voca-arabic-code-switching",
  "date": "2026-12-03",
  "title": "tiny-voca-arabic-code-switching: an 18 MB voice that reads Arabic with English words in the same sentence, on a processor",
  "kind": "release",
  "summary": "Ahmed Wasfy published tiny-voca-arabic-code-switching, a text-to-speech model of 4.54 million parameters, 18 MB, under the Apache 2.0 licence, trained from scratch. It reads Modern Standard Arabic, English, and the two mixed in one sentence as people write about work ('اجتماع الـ team على Zoom'), in a male and a female voice, with no GPU and no network; its author reports more than 90 times faster than real time on one processor thread. Transcribed back by Jais-ASR, its speech has 4.1 to 4.5% of words wrong on held-out test texts, against 3.6 to 4.3% for the recordings it learned from, and 9.8 to 11.3% on new sentences dense with English. It comes as PyTorch weights and as one ONNX graph that takes phonemes and gives 24 kHz audio; the text front end, which adds Arabic vowels with the CATT model and spells English with the dizione phonemizer, stays in Python. Its training speech, 133 hours, is synthetic.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's engine speaks through each platform's own voice: SAPI on Windows, the system voice on macOS, espeak-ng on Linux. Aicha's voice design reads answers aloud, on the road too, in the language people use at work, where Arabic sentences carry English terms. A local voice of 18 MB that reads both in one sentence is a candidate for that tier; it is judged by ear and by a transcript before it is relied on.",
    "user": "An assistant can read an Arabic message aloud with its English words, such as 'الـ meeting' or 'الـ email', pronounced in the same voice, on a phone or a laptop with no internet.",
    "learner": "Text-to-speech turns written text into sound. A small model first turns the text into phonemes, the sounds of the language, then into audio. Code-switching means moving between two languages in one sentence."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "interfaces"],
  "concerns": ["sovereignty", "clarity"],
  "actions": [
    {"area": "stzlib", "do": "the sound desk: weigh a local neural voice beside the platform voices, starting with this model: run it from a pinned copy, have a person listen to Softanza's own sentences in both voices, and transcribe them with the engine's speech recogniser to count words wrong; then weigh moving its 4.5-million-parameter network and its text front end into the engine", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "aicha", "do": "weigh this voice for Aicha's spoken answers in Arabic with English work terms, the road mode first: one sentence from Aicha Live in each voice, heard by a person, with the result recorded", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "tiny-voca-arabic-code-switching (model card)", "url": "https://huggingface.co/oddadmix/tiny-voca-arabic-code-switching", "by": "Ahmed Wasfy", "read": "2026-12-03"},
    {"title": "tiny-voca-arabic-code-switching, demo", "url": "https://huggingface.co/spaces/oddadmix/tiny-voca-arabic-code-switching", "by": "Ahmed Wasfy", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["text-to-speech", "arabic", "code-switching", "small-models", "onnx", "offline"]
}
```

## What happened

Ahmed Wasfy published **tiny-voca-arabic-code-switching** on Hugging Face, under the Apache 2.0 licence. It is a
text-to-speech model, which turns written text into speech, of 4.54 million parameters and 18 MB, trained from
scratch on the architecture of tiny-voca by Muhammed Nazeem.

**What it reads.** Modern Standard Arabic, English, and the two mixed in the same sentence, as people write about work:
"اجتماع الـ team هيكون بكرة على Zoom". The Arabic article before an English word is written `الـ` and pronounced the
Arabic way. Numbers are read in Arabic, except inside English names such as `iPhone 15`. It has a male and a female
voice, runs on a processor with no GPU and no network, and its author reports more than 90 times faster than real time
on a single processor thread.

**How well.** Its speech was transcribed back by Jais-ASR, a recogniser that keeps English words in Latin letters, and
compared with the text, on texts the model never saw in training:

| | male voice | female voice |
|---|---|---|
| words wrong, test texts | 4.5% | 4.1% |
| words wrong, the training recordings of the same texts | 4.3% | 3.6% |
| English words written back in English | 91.5% | 87.6% |
| words wrong, new sentences dense with English | 11.3% | 9.8% |

**How it runs.** The network comes as PyTorch weights and as one ONNX graph, which takes phonemes, the sounds of the
language, and gives 24 kHz audio. The text front end stays in Python: it adds Arabic short vowels with the CATT model,
applies pronunciation rules, and spells English words with the dizione phonemizer. The card states its own bounds:
English carries an Arabic accent, the vowelling model sometimes chooses the wrong reading of an unvowelled word,
pauses run about 15% longer than in the recordings, and the training speech, 133 hours, is synthetic.

## Why it matters to Softanza

Softanza's engine speaks today through each platform's own voice: SAPI on Windows, the system voice on macOS,
espeak-ng on Linux, delivered as sound in memory. Aicha's voice design reads answers aloud, on the road too, in the
language of a working day, where Arabic sentences carry English terms such as `الـ email` or `الـ deadline`. A local
voice of 18 MB that reads both languages in one sentence fits that tier and keeps the text on the device.

It is judged the way Softanza judges speech: a person listens to Softanza's own sentences, and the engine's speech
recogniser transcribes them to count the words wrong. The network itself is small enough for the engine; the text
front end, with its vowelling model and phonemizer, is the larger part to bring in.

## What we do

- Send to Softanza's sound desk: weigh a local neural voice beside the platform voices, starting with this model,
  heard by a person and checked by the engine's recogniser; then weigh moving it into the engine.
- Send to Aicha: weigh this voice for spoken answers in Arabic with English terms, the road mode first.
- Look again by 2027-03-01.

## Sources

- Ahmed Wasfy, [tiny-voca-arabic-code-switching](https://huggingface.co/oddadmix/tiny-voca-arabic-code-switching), model
  card read on 2026-12-03, and the [demo](https://huggingface.co/spaces/oddadmix/tiny-voca-arabic-code-switching).
- Ahmed Wasfy, LinkedIn post announcing the model, 2026-12-03.
