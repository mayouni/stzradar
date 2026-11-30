# Besimple trains two open speech recognition models further on medical terms for about $500 and makes fewer errors than three closed models on medical dictation; Softanza measures its own transcriber on the words of one subject

```json
{
  "id": "2026-11-24-medical-asr-post-training",
  "date": "2026-11-24",
  "updated": "2026-11-30",
  "title": "Besimple trains two open speech recognition models further on medical terms for about $500 and makes fewer errors than three closed models on medical dictation; Softanza measures its own transcriber on the words of one subject",
  "kind": "practice",
  "summary": "On November 23, 2026 Baseten, a company that trains and runs AI models for its customers, published how Besimple adapted two open speech recognition models, models that turn speech into text and whose trained numbers anyone can download: Nemotron 3.5 Transcribe and Qwen3-ASR. From a dictionary of 274,541 medical terms they generated sentences, had them spoken by synthetic voices (computer voices) with varied accents, replaced about 29% of those recordings with human ones over several rounds, and mixed in ordinary speech: 813 hours in all. They trained with LoRA, a method that trains a small set of added numbers instead of the whole model, for an estimated $500 of computing time for both models. Errors on medical terms in human dictation fell from 2.83% to 0.87% for Nemotron and from 5.84% to 2.05% for Qwen3-ASR; the best closed model measured, one whose numbers are kept by its company, scored 1.05%. On general English speech the adapted models stay behind the closed ones, and Qwen3-ASR made more errors there than before. The figures are the authors' own.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "One error rate over all words hides the words that matter. A transcriber can be right on 95% of words and wrong on the name of the drug. Score the subject's own terms separately, and keep a set of ordinary speech to see what the adaptation cost.",
    "maintainer": "Softanza's transcriber runs Whisper, an open speech recognition model, in Softanza's own engine. A glossary, a list of expected words given to the model with the audio, improves its results, and Hausa speech already goes to a version of the model trained further for Hausa, because the model court (Softanza's bench that tests models side by side on the same questions) measured it better. The same path serves a subject such as medicine: a set dense in terms, spoken from the glossary, errors on terms scored separately, and an adapter kept only where it wins."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "cost", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "score the transcriber's errors on a subject's own words separately from its error rate over all words, on a set dense in the subject's terms, spoken from the glossary, and on a set of ordinary speech kept to show whether anything got worse; then compare the glossary given with the audio against a small adapter trained on that set, and send a subject's speech to the adapter only where the model court measures it better", "state": "routed", "dates": {"proposed": "2026-11-24", "routed": "2026-11-24"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Post-train your own medical ASR model to outperform the frontier", "url": "https://www.baseten.co/blog/post-train-your-own-medical-asr-model-to-outperform-the-frontier/", "by": "Lei Pan, Ardin Lo, Brandon Tai, Reese Tateo, Yi Zhong (Baseten, Besimple)", "read": "2026-11-24"}
  ],
  "review_by": "2027-02-24",
  "tags": ["speech-recognition", "asr", "medical", "lora", "synthetic-data", "nemotron", "qwen3-asr", "post-training"]
}
```

## What happened

A speech recognition model, also called ASR (automatic speech recognition), turns spoken words into text. Baseten, a
company that trains and runs AI models for its customers, published on November 23, 2026 how Besimple, a data company,
adapted two open speech recognition models to medical words, using Baseten's training service. The two models are
Nemotron 3.5 Transcribe and Qwen3-ASR. They are open: their trained numbers can be downloaded and trained further.
Training a finished model further on new material is what the source's title calls post-training.

How the training material was built:

- **From a dictionary.** It held 274,541 medical terms. Sentences were generated around the terms the model got wrong,
  spoken by synthetic voices (voices made by a computer) with varied accents, and the round was repeated. About 28.9%
  of the synthetic recordings were then replaced by recordings of people.
- **Mixed with ordinary speech.** 482 hours of short passages from the dictionary, 243 hours of synthetic text dense
  in medical terms, 21 hours of people speaking medical text and 67 hours of people speaking ordinary text: 813 hours.
  An earlier attempt on 100 hours of people reading scripts, and nothing else, gave small gains and made the model
  repeat itself on long recordings.
- **Training.** First full fine-tuning, which changes all the numbers of the model; then LoRA, which trains only a
  small set of added numbers, with ordinary speech mixed in. It ran on H100 and B200 GPUs, processors built for this
  kind of computing, for an estimated $120 for Qwen3-ASR and $380 for Nemotron.

The error rate is the share of words a transcript gets wrong, compared with a correct reference. The table gives it on
the medical terms alone (Term-WER) and on all words (WER). The last three rows are closed models, sold as services by
companies that keep the models' numbers to themselves.

| model | medical dictation, terms | synthetic clinical notes, terms | general English, WER |
|---|---|---|---|
| Nemotron 3.5 Transcribe | 2.83% | 12.45% | 5.36% |
| the same, adapted | 0.87% | 6.43% | 5.13% |
| Qwen3-ASR | 5.84% | 14.72% | 4.59% |
| the same, adapted | 2.05% | 4.82% | 5.52% |
| Gemini 3.5 Transcribe | 1.05% | 9.61% | 4.39% |
| ElevenLabs Scribe V2 Medical | 1.13% | 7.09% | 4.23% |
| OpenAI GPT Transcribe | 1.48% | 10.64% | 4.86% |

The test sets are Corti's MedDictate (24 recordings of people) and MedTerm (200 synthetic recordings), and Google's
FLEURS (647 recordings) for general English. The authors note three things: the gain depends on the model you start
from; gains on the full dictionary stopped growing after the third round; and a test set should match the speech the
model will serve. The recipe, the data and the checkpoint (the saved trained model) are offered on request, and a
step-by-step guide for Qwen3-ASR is public.

## Why it matters to Softanza

Softanza turns speech into text in its own engine with Whisper, an open speech recognition model, offered to programs
as the `:transcribe` faculty. A glossary, a list of expected words given to the model with the audio, raised its
result on a test set from 7 to 9 correct of 10. Hausa speech goes to a version of the model trained further for Hausa,
because the model court, Softanza's bench that tests models side by side on the same questions, measured it better
for that language.

Besimple's account carries that path from languages to subjects such as medicine. Three of its parts suit Softanza as
they are. Errors on a subject's own words are scored separately from the rate over all words. A test set dense in
terms can be spoken from the glossary itself. And a set of ordinary speech stays beside it, to show what the
adaptation cost. A small adapter is then one more candidate for the court, kept for a subject only where it wins.

## What we do

- Route to Softanza's work on models a measure of the transcriber for one subject: term errors scored separately, a
  set spoken from the glossary, a set of ordinary speech as a guard, and the glossary compared with an adapter.
- Look again by 2027-02-24.

## Sources

- Lei Pan, Ardin Lo, Brandon Tai, Reese Tateo and Yi Zhong,
  [Post-train your own medical ASR model to outperform the frontier](https://www.baseten.co/blog/post-train-your-own-medical-asr-model-to-outperform-the-frontier/),
  Baseten, November 23, 2026, read 2026-11-24. The text was read in full; the demo video and the two charts were
  read by their captions. All figures are the authors' own, on 24 human recordings for medical dictation.
