# Lansy-ASR-Arabic: accurate Arabic hearing without a graphics card, and what it costs to write while a person still speaks

```json
{
  "id": "2026-12-31-lansy-arabic-hearing-live",
  "date": "2026-12-31",
  "title": "Lansy-ASR-Arabic: accurate Arabic hearing without a graphics card, and what it costs to write while a person still speaks",
  "kind": "release",
  "summary": "Lansy-ASR-Arabic-v1, by the company Collabo Tech, writes down Arabic and English speech with 760 million parameters. By its maker's own run, it gets 19.81% of the words wrong on the six collections of the Open Universal Arabic ASR Leaderboard, a figure that would place it second. It needs 5.2 minutes for an hour of speech on an ordinary processor. Its licence keeps it for research and for a company's trial of up to 90 days. For a product, cohere-transcribe-2.0 has almost the same average, 19.96%, under Apache 2.0. The page also publishes the price of writing live: with pieces of 320 milliseconds, the errors go from 20.02% to 24.37%. Radar measured the same question on a free model made for complete recordings: cut every 4 seconds, it makes 33 word errors of 310 in place of 14; cut at the quiet moments, it makes 16.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner", "user"],
  "notice": {
    "developer": "If you cut a long recording before a speech model hears it, cut where the voice is quiet. In Radar's test on 15 Arabic recordings, this brought the errors from 33 words to 16, against 14 for whole recordings.",
    "maintainer": "Give two figures for every speech model: one for complete recordings, one for speech written live. The second is always harder, and an interface that shows words while a person speaks lives by it.",
    "learner": "A speech model understands a word with the help of its neighbours. Cut the sound in the middle of a word and both halves become a guess.",
    "user": "Words that appear while you speak come with more errors than a text written after you finish. Read the final text before you use it."
  },
  "areas": ["softanza", "foundry", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["correctness", "speed", "sovereignty", "cost"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "When a recording is cut before hearing, cut it at the quiet moments; and record two figures for each speech model, complete recordings and live speech.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Lansy-ASR-Arabic-v1 (model card)", "url": "https://huggingface.co/collabo-tech/Lansy-ASR-Arabic-v1", "by": "Collabo Tech Ltd", "read": "2026-12-31"},
    {"title": "Lansy-ASR-Arabic: Arabic speech recognition on your server", "url": "https://lansy.ai/arabic-asr", "by": "Collabo Tech Ltd", "read": "2026-12-31"},
    {"title": "GigaAM-Multilingual-v2 (model card)", "url": "https://huggingface.co/ai-sage/GigaAM-Multilingual-v2", "by": "ai-sage", "read": "2026-12-31"},
    {"title": "Open Universal Arabic ASR Leaderboard", "url": "https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard", "by": "Elm Research Center", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["speech-recognition", "arabic", "dialects", "streaming", "cpu", "licence", "measured"]
}
```

## What happened

On December 30, 2026, Collabo Tech published a model that listens to Arabic, with its dialects and the English words people mix into it, and writes the words. The usual
measure is the **word error rate**: of 100 words spoken, how many are written wrongly, forgotten or added. Lower is better.

This is the table of its page, with the licences added by Radar:

| model | parameters | average word errors | minutes for an hour of speech, ordinary processor | licence |
|---|---|---|---|---|
| Sirocco-ASR-v1 | 2.1 billion | 19.34% | 35.5 | non-commercial |
| **Lansy-ASR-Arabic-v1** | **760 million** | **19.81%** | **5.2** | research and trial |
| cohere-transcribe-2.0 | 2.1 billion | 19.96% | 17.7 | Apache 2.0 |
| cohere-transcribe-2.0-nano | 460 million | 22.29% | 7.6 | Apache 2.0 |

All the times come from one machine and the same short recordings, which makes them comparable. That is a good practice.

## How to read the announcement

- **The score is the maker's own.** The company ran the leaderboard's program itself on December 27, and says so on its page. The scores of the other models are those of the
  leaderboard.
- **"Openly" describes the download.** The weights are available after accepting a licence for research and personal projects, or for a company's internal trial
  of up to 90 days. A product needs a paid licence, and the texts the model writes follow the same rule. The program around it is under Apache 2.0.
- **It is strongest on dialects.** On Casablanca, a collection of everyday speech in eight dialects, it makes 38.63% of errors, the lowest of the table. That is still
  more than one word in three: a person reads the text before it is used.
- **For a product, a free neighbour is very close.** cohere-transcribe-2.0 is 0.15 points behind on average.

## The price of writing live

Some programs wait for the end of a recording. Others show the words while the person speaks. The second kind hears only a small piece of
sound at a time, so it has less to help it. Lansy's page gives both figures, on the same recordings:

| the model hears | average word errors |
|---|---|
| the complete recording | 20.02% |
| pieces of 640 milliseconds | 22.92% |
| pieces of 320 milliseconds | 24.37% |
| pieces of 160 milliseconds | 26.06% |

This model was trained for both ways. What happens to a model made only for complete recordings?

## What Radar measured

Radar took cohere-transcribe-2.0-nano, already on Softanza's test bench, and its 15 Arabic recordings of sentences read aloud: 179 seconds, 310 words. Each recording was
cut into pieces, the model heard each piece alone, and the texts were joined.

| how the sound is cut | words wrong, of 310 | share |
|---|---|---|
| no cut | 14 | 4.5% |
| every 4 seconds | 33 | 10.6% |
| **about every 4 seconds, at the quietest moment** | **16** | **5.2%** |
| every 2 seconds | 61 | 19.7% |
| about every 2 seconds, at the quietest moment | 49 | 15.8% |

- **A cut at a fixed time breaks words.** The errors stand at the joints: a word is lost, written twice, or replaced by another one.
- **A cut at a quiet moment repairs almost everything at 4 seconds.** It did better on 11 recordings and worse on none.
- **Very short pieces stay difficult.** At 2 seconds the model lacks the rest of the sentence, wherever the cut falls.

The method is simple: between 2 and 6 seconds after the last cut, find the 200 milliseconds with the least sound, and cut there. These are
clean recordings in a studio voice. In a noisy street, the quiet moment is harder to find, and a small model that recognises voices does it better.

## Why it matters to Softanza

- **Long recordings.** A meeting, a lesson or a visit at a counter lasts an hour, and every program cuts it before listening. The place of the cut now has a measured value.
- **Words on the screen while a person speaks.** A model for complete recordings can do it with a delay of a few seconds, when the cuts are well placed. For a delay under a
  second, choose a model trained for live speech.
- **An ordinary processor is enough** for good Arabic hearing. The recordings can stay in the school, the office or the health centre.

## What it prepares for later

Lansy did not start from nothing. Its first layer comes from **GigaAM-Multilingual-v2**, a model under the MIT licence that learned the sound of speech from 10 million hours
of recordings without text. The company then added about 16,000 hours of Arabic and English with their text.

A speech model for Tunisian Arabic could follow the same road: a free model that already knows how speech sounds, then recordings given with permission. The part to
collect becomes smaller. The same free model also transcribes French, live or complete, with 5.36% word errors by its maker's figures.

## What we do

- RADAR-LIVEHEARING-01, to the intelligence desk: cut at the quiet moments, and keep two figures for each speech model, complete and live.
- The idea of a Tunisian speech model, in Radar's list for later, now names its possible starting point.
- Look again by 2027-06-30.

## Sources

- Collabo Tech, [Lansy-ASR-Arabic-v1](https://huggingface.co/collabo-tech/Lansy-ASR-Arabic-v1) and [the company's page](https://lansy.ai/arabic-asr). Radar read the pages; the
  model's figures are its maker's.
- ai-sage, [GigaAM-Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2).
- Elm Research Center, [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard).
- Radar's own test: cohere-transcribe-2.0-nano, revision d99838e, four threads of an ordinary processor, 15 recordings of the FLEURS collection, free spelling marks set aside.
