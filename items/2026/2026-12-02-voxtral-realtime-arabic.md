# Mistral's Voxtral Mini 4B Realtime Arabic: open weights that write Arabic speech while it is spoken, in fifteen dialects

```json
{
  "id": "2026-12-02-voxtral-realtime-arabic",
  "date": "2026-12-02",
  "title": "Mistral's Voxtral Mini 4B Realtime Arabic: open weights that write Arabic speech while it is spoken, in fifteen dialects",
  "kind": "release",
  "summary": "Mistral published Voxtral Mini 4B Realtime Arabic, a speech recognition model of about 4.4 billion parameters under the Apache 2.0 licence, made with Morocco's Ministry of Digital Transition and Administrative Reform. It writes the text while the person speaks, with a delay the user sets, and covers Modern Standard Arabic and fourteen dialects, Tunisian, Moroccan, Egyptian, Gulf and Levantine among them, including speech that switches between Arabic and another language. At a delay of 480 milliseconds its average character error rate over seven Arabic benchmarks is 8.82%, against 7.91% for Mistral's model that waits for the whole recording; at 160 milliseconds it is 9.76%. It runs with vLLM or transformers 5.2, and community copies exist in ONNX for the browser and in GGUF for local engines.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's engine hears Arabic with a local model and a list of the words that matter in a domain, and it measures its models on Arabic dialects on its own court. This model is open, local, streaming and trained on the dialects Softanza's users speak, Tunisian and Moroccan among them; its GGUF copies fit the local engine. Its claims are measured on Softanza's own recordings before it is relied on.",
    "user": "A voice interface in Arabic can show the words as you speak them, within half a second, in your own dialect, on a machine you control.",
    "learner": "Speech recognition that streams writes the text as the sound arrives instead of after the speaker stops. Its quality is measured by the character error rate: the share of characters wrong in the text it writes. A shorter delay answers faster and makes a few more errors."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "interfaces"],
  "concerns": ["sovereignty", "correctness", "speed"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "measure Voxtral Mini 4B Realtime Arabic on Softanza's Arabic hearing court, beside the Whisper model and word list that are today's candidate: character error rate on the dialect recordings (Tunisian, Moroccan, Modern Standard Arabic and mixed Arabic and French) and on the technical-terms set, time to first text at 160 and 480 milliseconds of delay, and memory, with a GGUF copy on the laptop's GPU; and compare Softanza's Arabic scoring with the published normaliser that was made for this model", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Voxtral Mini 4B Realtime Arabic (model card)", "url": "https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic", "by": "Mistral AI", "read": "2026-12-02"},
    {"title": "Voxtral Mini 4B Realtime Arabic, browser demo (WebGPU)", "url": "https://huggingface.co/spaces/mistralai/Voxtral-Mini-4B-Realtime-Arabic-WebGPU", "by": "Mistral AI", "read": "2026-12-02"},
    {"title": "Voxtral Mini 4B Realtime Arabic, ONNX copy", "url": "https://huggingface.co/onnx-community/Voxtral-Mini-4B-Realtime-Arabic-ONNX", "by": "ONNX Community", "read": "2026-12-02"},
    {"title": "Voxtral Transcribe 3: technical deep dive", "url": "https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/", "by": "Mistral AI", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["speech-recognition", "arabic", "dialects", "streaming", "open-weights", "mistral", "morocco"]
}
```

## What happened

Mistral published Voxtral Mini 4B Realtime Arabic on Hugging Face, with open weights under the Apache 2.0 licence. It
is a speech recognition model: it turns spoken Arabic into written text. It has about 4.4 billion parameters and was
trained from Mistral's general streaming model of the same size. It was made with Morocco's Ministry of Digital
Transition and Administrative Reform, under the partnership Mistral and Morocco signed in January 2026, and the model
card calls it a sovereign AI asset.

**It writes while you speak.** The model reads sound at 16 kHz and writes text as the sound arrives, instead of
waiting for the end of the recording. The user sets the delay: a shorter delay shows the words sooner and makes a few
more errors.

| delay set | average character error rate, seven benchmarks |
|---|---|
| 80 ms | 10.64% |
| 160 ms | 9.76% |
| 320 ms | 9.17% |
| 480 ms | 8.82% |
| 720 ms | 8.80% |

The character error rate is the share of characters wrong in the written text. For comparison, on the same seven
benchmarks, Mistral's Voxtral Transcribe Arabic, which waits for the whole recording, scores 7.91%; Microsoft's
MAI-Transcribe 2 scores 8.23%, ElevenLabs Scribe v2 9.74% and Gemini 3.8 Flash 14.45%.

**Dialects and mixed speech.** The card lists Modern Standard Arabic and fourteen dialects with their codes: Moroccan,
Libyan, Tunisian, Algerian, Hassaniya (Mauritania), Gulf, Najdi (Saudi Arabia), Omani, Sanaani (Yemen), Egyptian,
Sudanese, Mesopotamian (Iraq), South and North Levantine, and Chadian. It was trained on code-switching, speech that
moves between Arabic and another language within a sentence.

**Two new benchmarks**, made with the ministry: ISMA, 357 clips in nine subjects from business and engineering to
history and tourism, and Darija in the Wild, 109 clips of Moroccan speech, a third of them everyday code-switching
and a sixth technical code-switching. On Darija in the Wild the model scores 9.69% at 480 ms. The ministry and Mistral
also published the normaliser used to score Arabic, which treats spelling variants of dialects, attached words,
borrowed words and spoken numbers the same way for every model.

**How it runs.** With vLLM, which serves it and takes audio as a stream, or with the transformers library from
version 5.2. Community copies exist in ONNX, which runs in a web browser on the graphics card (Mistral's demo page uses
it), and in GGUF, the format of local engines built on llama.cpp and ggml.

## Why it matters to Softanza

Softanza's engine hears Arabic with a small local model and a list of the words that matter in a domain, and it
measures each candidate model on Arabic dialects, Tunisian and Moroccan among them, on its own court. This model
brings four properties Softanza looks for in one open model: local, streaming, trained on the dialects of Softanza's
users, and trained on mixed Arabic and French or English. The published numbers are Mistral's own; Softanza measures
the model on its own recordings, beside its current candidate, before relying on it.

The delay table matters for a voice interface: between 160 and 480 milliseconds the error rate moves by about one
point, so the interface can choose speed or accuracy per use.

## What we do

- Send to the intelligence part of Softanza's library: measure this model on Softanza's Arabic hearing court, beside the
  current candidate, for error rate on dialect, mixed-language and technical recordings, time to first text at two
  delays, and memory with a GGUF copy on the laptop's GPU; and compare Softanza's Arabic scoring with the published
  normaliser.
- Look again by 2027-03-01.

## Sources

- Mistral AI, [Voxtral Mini 4B Realtime Arabic](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-Arabic),
  model card with its result charts, read on 2026-12-02.
- Mistral AI, [browser demo](https://huggingface.co/spaces/mistralai/Voxtral-Mini-4B-Realtime-Arabic-WebGPU), and the
  [ONNX copy](https://huggingface.co/onnx-community/Voxtral-Mini-4B-Realtime-Arabic-ONNX) it runs on.
- Mistral AI, [Voxtral Transcribe 3: technical deep dive](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/),
  on the family's streaming delays.
