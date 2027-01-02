# Sirocco-ASR-v1: open-weights Arabic speech recognition, first on the Open Universal Arabic ASR Leaderboard, with word timestamps and a confidence score

```json
{
  "id": "2026-12-19-sirocco-asr-arabic-dialects",
  "date": "2026-12-19",
  "title": "Sirocco-ASR-v1: open-weights Arabic speech recognition, first on the Open Universal Arabic ASR Leaderboard, with word timestamps and a confidence score",
  "kind": "release",
  "summary": "ai71 released Sirocco-ASR-v1 on 2026-12-07: a 2.1-billion-parameter model for Modern Standard Arabic and its dialects, fine-tuned from Cohere's cohere-transcribe-arabic (Apache 2.0) on about 36,000 hours of speech weighted toward dialects, with a second decoding branch added: a 34-million-parameter CTC head that checks every candidate transcript against the audio, stops transcripts that outrun the speech, and gives word timestamps (median 52 ms from a forced aligner on FLEURS) and a confidence score. The leaderboard's maintainers scored the released files at 19.34 per cent average word error over six test sets, first of 43 models; in ai71's own run of 13 systems it is the lowest open model on Gulf, Yemeni and Maghrebi speech, while Maghrebi stays above 57 per cent for every open model. Its write-up gives the failures by kind: loops fell from 35 to none against the base model, transcripts running past the speech from 38 to 13, and empty transcripts of very short clips rose from 8 to 46. The weights are under CC BY-NC 4.0, for research and other non-commercial use. Softanza measured it the same day on its 15 FLEURS Arabic recordings beside Voxtral: with numbers written as digits, 3.4 per cent character error and 13.2 per cent word error, against Voxtral's 3.7 and 13.9.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "On Softanza's 15 FLEURS Arabic recordings, Sirocco with numbers written as digits makes 3.4 per cent character error against Voxtral's 3.7, at 11.6 GB of memory against 3.2. Its licence is non-commercial, so Voxtral, under Apache 2.0, stays the Arabic hearer Softanza ships.",
    "developer": "An average error rate hides the failures that matter most in speech: loops, transcripts that continue after the speech ends, empty answers to short clips. Sirocco's write-up counts each kind separately, and a CTC head gives the timestamps and confidence a voice interface needs."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "data"
  ],
  "concerns": [
    "correctness",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "measure Sirocco-ASR-v1 for research beside Voxtral on the phone voice tier's 15 FLEURS Arabic recordings, with the scorer of Voxtral's figures, and count loops, transcripts past the speech and empty transcripts apart from the average",
      "state": "done",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19",
        "done": "2026-12-19"
      }
    },
    {
      "area": "stzlib.intelligence",
      "do": "measure Sirocco's Apache 2.0 base, cohere-transcribe-arabic, beside it; its download sits behind a Hugging Face account, which is the Principal's",
      "state": "declined",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19",
        "declined": "2026-12-19"
      }
    }
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    {
      "title": "Sirocco-ASR-v1: open-weights speech recognition for Arabic and its dialects",
      "url": "https://ai71.ai/insights/sirocco-asr-v1/",
      "by": "Abdelrahman Sharaf and Mamoun Alaoui, ai71",
      "read": "2026-12-19"
    },
    {
      "title": "AI71ai/Sirocco-ASR-v1 (model card)",
      "url": "https://huggingface.co/AI71ai/Sirocco-ASR-v1",
      "by": "ai71",
      "read": "2026-12-19"
    },
    {
      "title": "Open Universal Arabic ASR Leaderboard",
      "url": "https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard",
      "by": "Elm Research Center",
      "read": "2026-12-19"
    },
    {
      "title": "cohere-transcribe-arabic-07-2026 (model card)",
      "url": "https://huggingface.co/CohereLabs/cohere-transcribe-arabic-07-2026",
      "by": "Cohere Labs",
      "read": "2026-12-19"
    }
  ],
  "review_by": "2027-03-19",
  "tags": [
    "speech-recognition",
    "arabic",
    "dialects",
    "ctc",
    "open-weights",
    "measured"
  ]
}
```

## What it is

**Sirocco-ASR-v1** is a speech-recognition model for Arabic, released by ai71 on 2026-12-07 as the first of its
Sirocco family of audio models. It has 2.1 billion parameters and covers Modern Standard Arabic and the dialects. Its
authors, Abdelrahman Sharaf and Mamoun Alaoui, start from two difficulties: the same word sounds different from one
region to another, and spoken Arabic is written in several forms, so a test that keeps one spelling counts the others
as errors.

It is a fine-tune of **cohere-transcribe-arabic**, an open model by Cohere and Cohere Labs under Apache 2.0, on about
36,000 hours of speech (9.6 million utterances) weighted toward dialects. Its main addition is a **second decoding
branch**: a CTC head of 34 million parameters, which predicts a token or a blank for each 80 ms of audio and so cannot
write past the speech. A beam search keeps four candidates from the main decoder, the head adds its own as a fifth,
and the best weighted score of the two branches wins. The same head gives:

- **word timestamps**: a median of 52 ms from an independent aligner on the 428 clips of FLEURS, 96 per cent within
  160 ms;
- **a confidence score**: on FLEURS, the more confident half of the clips has 1.7 per cent word error, against 5.8 for
  all of them.

Short tags learned in training let a request choose how numbers and foreign words are written. Its training set was
cleaned of every leaderboard clip, by audio fingerprint and by text, and the cleaning was itself checked by an audit
that first had to catch 17 planted violations.

## What it measures

The **Open Universal Arabic ASR Leaderboard** averages word error over six public test sets, 46,757 clips. Its
maintainers ran the released files themselves and listed Sirocco-ASR-v1 first of 43 models, at 19.34 per cent. In
ai71's own run of 13 systems with the same script:

| system | average word error |
|---|---|
| Sirocco-ASR-v1 | 19.35% |
| MAI-Transcribe-2 (service) | 20.70% |
| cohere-transcribe-2.0 (open) | 20.77% |
| Voxtral-Mini-4B-Realtime-Arabic (open) | 26.86% |

By dialect, it is the lowest open model on Gulf and Saudi (24.1), Yemeni (44.8) and Maghrebi speech (57.3), and
cohere-transcribe-2.0 is lower on Egyptian, Levantine and Modern Standard Arabic by under 1.5 points. Maghrebi speech
stays above 57 per cent for every open model, the authors' next target.

The write-up counts failures by kind, beyond the average. Against the base model, **loops** fell from 35 to none and
**transcripts running past the speech** from 38 to 13, while **empty transcripts** of clips under two seconds rose
from 8 to 46. It also names the cost of each serving choice: its own server transcribes 135 seconds of audio a second
on one RTX 6000 with timestamps and confidence; a vLLM build, 436 seconds, at 0.6 to 0.8 points more error and
without them. Most of the gain came from fine-tuning (4.15 points); the second branch adds almost nothing to the
fine-tuned weights' accuracy and is kept for its timestamps, confidence and guard.

The weights are under **CC BY-NC 4.0**: research and other non-commercial use, and a request to ai71 for commercial
use.

## Why it matters to Softanza

Softanza's phone voice tier measured Voxtral on Arabic at 3.7 per cent character error (2026-12-02). Sirocco is
listed first for Arabic and its dialects, and its write-up teaches how to measure a speech model: failures counted by
kind, as the AutoFA and Waraqa entries of this week also ask, and the confidence and timestamps a voice interface uses
to ask again or to highlight a word. For a product, its Apache 2.0 base model is the one Softanza can ship as is.

## What we measured

The Principal approved the 4.27 GB download, and Softanza ran Sirocco on the 15 FLEURS Arabic recordings (Modern
Standard Arabic read aloud, 179 seconds) that Voxtral heard on 2026-12-02, with the same scorer. "Marks set aside"
reads the hamza, the madda, the final alef maqsura, the ta marbuta and the short-vowel marks as the same letter on
both sides, since writers and models put them in or leave them out freely.

| model | character errors | marks set aside | word errors | marks set aside |
|---|---|---|---|---|
| Voxtral Arabic, 4-bit | 3.7% | 1.7% | 13.9% | 6.1% |
| Sirocco, numbers as words (its default) | 5.3% | 3.4% | 13.2% | 4.8% |
| Sirocco, numbers as digits | **3.4%** | **1.2%** | **13.2%** | **4.5%** |

- **With numbers written as digits, as FLEURS writes them, Sirocco leads on all four counts.** Its default writes
  numbers as words ("ألف وتسعمائة تمانية وثمانين" for "1988"); two recordings with numbers hold 49 of its 51
  character errors, and on the other 13 it makes 2 where Voxtral makes 16.
- **Both write the same time of day differently from the reference**: it reads "06:30 و 07:30", and both write "36 و 37". Corrected on January 2, 2027: the speaker says thirty-six and thirty-seven, so both heard well.
- **The 30 transcripts are free of loops, of text past the speech and of empty answers.**
- **It costs memory**: 11.6 GB at its peak in float32 on a CPU, against Voxtral's 3.2 GB file, and 236 seconds for
  the 179 seconds of audio on four threads. Voxtral writes while it listens; Sirocco hears the whole recording first.

The model's own Python file was read in full and run from a folder of its own. The transcripts, the run script and
the scorer are in stzlib, `base/test/clusterbench` (commit ee2a601a4).

## What we do

- Keep Voxtral, under Apache 2.0, as the Arabic hearer Softanza ships; Sirocco serves as the measure of what a
  dialect-trained hearer reaches, for research.
- Commercial use of Sirocco's weights is a request to ai71, which is the Principal's.
- Measure both again on dialect recordings when the court holds them, and look again by 2027-03-19.

## Sources

- Abdelrahman Sharaf and Mamoun Alaoui, [Sirocco-ASR-v1](https://ai71.ai/insights/sirocco-asr-v1/), ai71, 2026-12-18.
- ai71, [model card](https://huggingface.co/AI71ai/Sirocco-ASR-v1); Cohere Labs,
  [cohere-transcribe-arabic](https://huggingface.co/CohereLabs/cohere-transcribe-arabic-07-2026).
- [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard).
