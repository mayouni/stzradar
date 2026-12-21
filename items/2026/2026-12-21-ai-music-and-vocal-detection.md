# AI Music and Vocal Detection: a 35-million-parameter model that scores which of four sources made a recording, and a model card that says what a score can establish

```json
{
  "id": "2026-12-21-ai-music-and-vocal-detection",
  "date": "2026-12-21",
  "title": "AI Music and Vocal Detection: a 35-million-parameter model that scores which of four sources made a recording, and a model card that says what a score can establish",
  "kind": "release",
  "summary": "Sabian Hibbs (Tesseract3D) published on Hugging Face on 2026-12-20 a 35-million-parameter audio classifier (a ResNet-RS-50 image backbone over mel spectrograms) that scores a recording against four sources, a human recording, Suno, Udio and Riff, with a matching vocal score for each, and marks the passages where each source leads, in six-second windows. It was trained on 16 million audio files; the owner reports 96 per cent accuracy over 5,157,514 labelled examples and, measured on one hour of audio, 3.33 seconds on an RTX 5090 and 61 seconds on a 16-core CPU. The weights are in Safetensors with a Python runner; the training code is in a GitHub repository under the MIT licence. The model card states what a score can establish: the model always chooses among the four sources, even for an unknown generator, an edited track or silence, so a high score does not prove who made a recording.",
  "stance": "watch",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "A source detector for generated music, small enough for a CPU. Its model card is a good pattern for any classifier Softanza publishes: it says the model must pick one of four labels and that a score is an estimate, not proof of origin.",
    "developer": "A classifier with a fixed set of labels always answers with one of them. Report its score as an estimate and test it on your own labelled examples before relying on it."
  },
  "areas": ["softanza"],
  "domains": ["models", "society"],
  "concerns": ["clarity"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "Tesseract3D/AI-Music-and-Vocal-Detection (model card)", "url": "https://huggingface.co/Tesseract3D/AI-Music-and-Vocal-Detection", "by": "Sabian Hibbs", "read": "2026-12-21" },
    { "title": "TtesseractT/AI_AUDIO_TOOLS, AIMD/Development (training code)", "url": "https://github.com/TtesseractT/AI_AUDIO_TOOLS/tree/main/AIMD/Development", "by": "Sabian Hibbs", "read": "2026-12-21" }
  ],
  "review_by": "2027-03-21",
  "tags": ["audio", "music", "deepfake-detection", "suno", "udio", "provenance", "model-card"]
}
```

## What happened

On 2026-12-20 Sabian Hibbs published on Hugging Face a model that estimates which source made a piece of music. It
chooses among four sources: a human recording, Suno, Udio and Riff (three music generators). For each it gives a
music score and a vocal score, so there are eight labels in all.

- **How it reads audio.** The runner mixes the audio to mono, resamples it to 32 kHz, and cuts it into six-second
  windows. Each window becomes a mel spectrogram, a picture of the sound's frequencies over time, which a ResNet-RS-50
  image model classifies. The model has about 35 million parameters.
- **What it reports.** A score per source for the whole track, and the passages where one source leads, with their
  start and end times, so a person can jump to a passage and listen.
- **Training and accuracy.** It was trained on 16 million audio files, with over 1,000 hours for each label. The
  owner reports 96 per cent accuracy, and an F1 score of 0.96, over 5,157,514 labelled examples.
- **Speed.** On one hour of audio, a second pass took 3.33 seconds on an RTX 5090 (about 1,000 times real time) and 61
  seconds on a 16-core Ryzen 9 7950X (59 times real time). The test method is published step by step.
- **Licence.** The training code is in a GitHub repository under the MIT licence, as the post says. The model card
  names no separate licence for the weights.

## Why it matters to Softanza

The model card is a clear example of how to publish a classifier. It states that the model must always pick one of
its four sources, even for a generator it never saw, an edited track, a mix of human and generated sound, or silence.
So a high score is an estimate and does not prove who made a recording. It explains how the vocal score is filtered,
and it says the timestamps are cues for listening. Any classifier Softanza publishes, such as the image and OCR
planes' models, can describe its scores the same way.

## What we do

- Watch it, and look again by 2027-03-21.

## Sources

- Sabian Hibbs, [Tesseract3D/AI-Music-and-Vocal-Detection](https://huggingface.co/Tesseract3D/AI-Music-and-Vocal-Detection),
  model card, read 2026-12-21.
- Sabian Hibbs, [AI_AUDIO_TOOLS, AIMD/Development](https://github.com/TtesseractT/AI_AUDIO_TOOLS/tree/main/AIMD/Development),
  training code, read 2026-12-21.
- First seen in a LinkedIn post by Sabian Hibbs, 2026-12-20.
