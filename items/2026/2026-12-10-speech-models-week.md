# Speech this week: an Arabic voice at the top of the open leaderboard, a voice tuned by its own word errors, and an 80-language streaming voice

```json
{
  "id": "2026-12-10-speech-models-week",
  "date": "2026-12-10",
  "title": "Speech this week: an Arabic voice at the top of the open leaderboard, a voice tuned by its own word errors, and an 80-language streaming voice",
  "kind": "release",
  "summary": "Four speech models. tiny-voca-arabic, the Modern Standard Arabic sibling of the code-switching voice, 4.5 million parameters under Apache 2.0, ranks first of 13 Arabic models on the Open TTS Leaderboard with a word error of 3.40 against 4.45 for the next, and runs about 200 times faster than real time on two processor threads. Kyutai tuned its Pocket TTS by reinforcement learning with the word error of a speech recogniser as the only reward, from 5.90% to 4.01% on hard English texts in four hours on one GPU; its voices cover seven European languages. KTH's VoXtream3 streams speech in 80 languages, Arabic and French among them, with its first audio after 20 milliseconds, but its weights are for non-commercial use. Qwen-Audio-3.1-Jev-Tiny answers questions about audio with probabilities, also non-commercial.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "For Aicha's voice, the Arabic candidates are now two Apache-licensed tiny voices, the MSA one and the code-switching one; VoXtream3 covers Arabic and French but only for listening tests, under its non-commercial licence. Kyutai's method shows how a voice can be tuned on Softanza's own sentences, with the engine's recogniser as the judge.",
    "learner": "Reinforcement learning with a recogniser as judge means the voice is changed in whichever direction makes its speech easier to transcribe correctly, with nothing else as the reward."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "interfaces"],
  "concerns": ["sovereignty", "clarity"],
  "actions": [
    {"area": "stzlib", "do": "the sound desk, with RADAR-TINYVOCA-01: measure tiny-voca-arabic beside the code-switching voice on the same sentences, heard by a person and transcribed by the engine's recogniser; keep VoXtream3 and Qwen-Audio-Jev for listening tests only under their non-commercial licences; weigh Kyutai's reward-by-word-error tuning as the way to fit a voice to Softanza's own sentences", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "tiny-voca-arabic (model card)", "url": "https://huggingface.co/oddadmix/tiny-voca-arabic", "by": "Ahmed Wasfy", "read": "2026-12-10"},
    {"title": "Pocket TTS with reinforcement learning", "url": "https://kyutai.org/blog/2026-12-04-pocket-tts-rl/", "by": "Kyutai", "read": "2026-12-10"},
    {"title": "Pocket TTS", "url": "https://github.com/kyutai-labs/pocket-tts", "by": "Kyutai", "read": "2026-12-10"},
    {"title": "Qwen-Audio-3.1-Jev-Tiny, ONNX INT8", "url": "https://huggingface.co/ahmadw/Qwen-Audio-3.1-Jev-Tiny-ONNX-INT8", "by": "ahmadw", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["text-to-speech", "arabic", "reinforcement-learning", "audio-models", "licences"]
}
```

## What happened

| model | what it does | licence | a figure |
|---|---|---|---|
| tiny-voca-arabic | reads Modern Standard Arabic, 4.5 million parameters, one voice | Apache 2.0 | first of 13 Arabic models on the Open TTS Leaderboard (version 1.7.3 on its card): word error 3.40 against 4.45; about 200 times real time on two processor threads |
| Pocket TTS, tuned by Kyutai | an English voice of 100 million parameters, retrained with the recogniser's word error as its only reward | code MIT, weights CC-BY-4.0 | word error on hard texts from 5.90% to 4.01%, in about four hours on one H100; voices in seven European languages |
| VoXtream3, KTH | streams speech in 80 languages, Arabic and French among them, cloning a voice from a short sample | weights CC-BY-NC-4.0, non-commercial | first audio after 20 milliseconds; real time on one processor core through llama.cpp |
| Qwen-Audio-3.1-Jev-Tiny | answers questions about audio ("is someone speaking?") with probabilities, not text | CC BY-NC-SA 4.0, non-commercial | an INT8 copy of 898 MB runs on a processor with no PyTorch |

**Kyutai's method** freezes the part of the voice that turns its internal values into sound, adds noise to those
values, and rewards the variants a recogniser transcribes best: the reward can be any measure of the audio.

## Why it matters to Softanza

Aicha speaks Arabic and French to people at work. Two Apache-licensed Arabic voices of 18 MB now exist, the MSA one
here and the code-switching one Radar read on 2026-12-03, and the sound desk measures them together. VoXtream3 is the
only one of the four that covers Arabic and French together, and its licence keeps it to listening tests. Kyutai's
method points to tuning a voice on Softanza's own sentences, with the engine's own recogniser as the judge.

## What we do

- Send to Softanza's sound desk: measure the two Arabic voices together, keep the non-commercial models to tests, and
  weigh tuning by word error.
- Look again by 2027-03-10.

## Sources

- Ahmed Wasfy, [tiny-voca-arabic](https://huggingface.co/oddadmix/tiny-voca-arabic), card read on 2026-12-10.
- Kyutai, [Pocket TTS with reinforcement learning](https://kyutai.org/blog/2026-12-04-pocket-tts-rl/), 2026-12-04, and
  [the repository](https://github.com/kyutai-labs/pocket-tts).
- ahmadw, [Qwen-Audio-3.1-Jev-Tiny, ONNX INT8](https://huggingface.co/ahmadw/Qwen-Audio-3.1-Jev-Tiny-ONNX-INT8).
- KTH, VoXtream3, model card and arXiv 2612.07804.
