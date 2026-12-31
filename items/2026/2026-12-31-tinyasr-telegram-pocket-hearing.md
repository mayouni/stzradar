# TinyASR: Telegram's speech recognition in 31 megabytes, and what it does with Tunisian

```json
{
  "id": "2026-12-31-tinyasr-telegram-pocket-hearing",
  "date": "2026-12-31",
  "title": "TinyASR: Telegram's speech recognition in 31 megabytes, and what it does with Tunisian",
  "kind": "release",
  "summary": "TinyASR, published by Telegram under Apache 2.0, writes down speech on the phone itself or inside a web page. It covers 75 languages in 38 packs of about 30 to 38 megabytes, so a program installs only the languages it needs. The Arabic pack is 31 megabytes and names eleven dialects, Tunisian among them. Radar ran it on its own recordings. On 310 words of read Arabic it makes 20 word errors, against 14 for a free model of 912 megabytes and 70 for Whisper small. On 429 words of French it makes 50, against 36 and 74. On ten short recordings of everyday Tunisian it makes 28 errors of 72 words, against 40 for the larger model. When a Tunisian speaker mixes in French, it usually writes the French words in Arabic letters. The recogniser is a Rust library without dependencies, with recipes to train it further.",
  "stance": "adopt",
  "relevance": "high",
  "level": "action",
  "audiences": ["developer", "maintainer", "user", "learner"],
  "notice": {
    "developer": "You can add speech recognition to a phone or a web page with a pack of about 31 megabytes, and the voice stays on the device. Give it one language for each recording. Test it with your own speakers before you choose it.",
    "maintainer": "Try the Arabic pack in the court of hearing models, with a separate score for Tunisian. Its size suits a phone, its licence suits a product, and its code is Rust.",
    "user": "Your phone can write down what you say without sending your voice to a company. In everyday Tunisian, read the text again before you use it.",
    "learner": "Each number inside this model is stored in 4 bits in place of the usual 32. This is a large part of how 60 million numbers fit in 31 megabytes."
  },
  "areas": ["softanza", "foundry", "aicha", "takamba"],
  "domains": ["models", "devices", "web"],
  "concerns": ["sovereignty", "correctness", "speed", "cost"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Judge TinyASR's Arabic pack in the hearing court as the small tier for phones and web pages, with a separate Tunisian score and a rule for French words written in Arabic letters.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "TinyASR (model card)", "url": "https://huggingface.co/TelegramMessenger/TinyASR", "by": "Telegram", "read": "2026-12-31"},
    {"title": "tinyasr (source code)", "url": "https://github.com/dkaraush/tinyasr", "by": "dkaraush", "read": "2026-12-31"},
    {"title": "tinyasr on device (web demonstration)", "url": "https://dkaraush.github.io/tinyasr/web/", "by": "dkaraush", "read": "2026-12-31"},
    {"title": "linto-dataset-audio-ar-tn (Tunisian recordings)", "url": "https://huggingface.co/datasets/linagora/linto-dataset-audio-ar-tn", "by": "LINAGORA", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["speech-recognition", "arabic", "tunisian", "french", "on-device", "webassembly", "rust", "measured"]
}
```

## What happened

In December 2026, Telegram published TinyASR, a family of small models that listen to speech and write the words. The work happens on the device: a phone, a
computer, or a web page. The code and the models are under Apache 2.0, so a product can use them.

The licence is recent: Telegram moved from GPL to Apache 2.0 on December 29, 2026. Copies converted before that day, on other pages, still carry the GPL. A product takes the files
from Telegram's own page, at a revision of that day or later.

- **One pack for a language or a small group of languages.** There are 38 packs, each about 30 to 38 megabytes, for 75 languages in total. The figure of 35 megabytes that
  circulates is the size of one pack.
- **Arabic with its dialects.** The Arabic pack is 31 megabytes. It has a code for standard Arabic and for eleven dialects, including Tunisian, Algerian and Moroccan.
- **Two ways to listen.** It writes a complete recording, or it shows words while the person speaks and corrects them when the sentence ends.
- **The rest of the work is included.** It adds punctuation, gives the time of each word, detects the end of a turn, and can name the language with a separate file of 4 megabytes.
- **It can learn more.** The authors publish their training recipes and the fuller versions of the models.

## What Radar measured

Radar used the public web demonstration, in a browser on an ordinary computer, with recordings whose correct text is known. It compared the result with
cohere-transcribe-2.0-nano, a free model of 912 megabytes, and with Whisper small, which Softanza uses today.

**Sentences read aloud**, from the FLEURS collection, 15 recordings in each language:

| model | size | Arabic, word errors of 310 | French, word errors of 429 |
|---|---|---|---|
| cohere-transcribe-2.0-nano | 912 MB | 14 (4.5%) | 36 (8.4%) |
| **TinyASR** | **31 MB a pack** | **20 (6.5%)** | **50 (11.7%)** |
| Whisper small | 488 MB | 70 (22.6%) | 74 (17.2%) |

In the browser, on one thread, it wrote 179 seconds of Arabic in 28 seconds.

**Everyday Tunisian**, 30 short recordings from the test part of the TunSwitch collection. Ten of them contain only Tunisian words, 72 in all:

| model | word errors of 72 | letters wrong |
|---|---|---|
| **TinyASR, Tunisian code** | **28 (39%)** | **8.8%** |
| cohere-transcribe-2.0-nano | 40 (56%) | 13.6% |

People spell Tunisian in several correct ways, so two correct spellings of one word can count as an error. When Radar accepted the most common variants for both models, TinyASR had
18 errors of 68 words and the larger model 31. The order stays the same. Ten recordings show a direction; a decision needs more.

The other twenty recordings mix Tunisian with French or English, as people do in daily life. Here is the main lesson of the test:

- The correct texts contain 92 words in Latin letters. TinyASR wrote 11, and the larger model 18.
- The other foreign words are often heard well and then written in Arabic letters. For "par exemple", TinyASR wrote «باغ إكزومبل».
- TinyASR takes one language for each recording. A reader can guess the French word; a search for it finds nothing.

**Words shown while speaking.** With the same Arabic sentences, the last words shown before a sentence closed had 29 errors. The final text had 20, exactly as for a complete
recording. The program repairs its own first draft.

## How to read the announcement

- **The maker's own table agrees with ours in Arabic.** It gives 5.03% of errors for Arabic FLEURS on up to 400 recordings, against 4.51% for the larger model.
- **French is good, and larger models are better.** The maker says so too: 8.82% against 4.71%.
- **Read speech is the easy case.** On Casablanca, a collection of everyday speech, the maker reports 31.56% of errors for Egyptian.

## Why it matters to Softanza

- **A voice that stays on the phone.** For a school, a health centre or a shop, a 31 megabyte pack can be installed once and used without a connection.
- **Three times fewer errors in Arabic than Softanza's present model**, in a file fifteen times smaller.
- **A good fit for the engine.** The recogniser is a Rust library with no other library behind it, and Softanza's engine is moving to Rust.
- **Each language keeps its own best model.** Hausa is outside these packs, so Softanza's Hausa model keeps its place.

## What it prepares for later

A speech model for Tunisian could now start from this pack: it already knows Tunisian, it fits in a phone, and its training recipes are public. The most useful recordings to
collect, with permission, are those where people mix Tunisian and French, with the French words written in French.

## What we do

- RADAR-POCKETHEARER-01, to the intelligence desk: judge the Arabic pack as the small tier for phones and web pages, with a Tunisian score of its own.
- The idea of a Tunisian speech model, in Radar's list for later, now names this second starting point.
- Look again by 2027-06-30.

## Sources

- Telegram, [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR), and its [source code](https://github.com/dkaraush/tinyasr) and
  [web demonstration](https://dkaraush.github.io/tinyasr/web/).
- LINAGORA, [linto-dataset-audio-ar-tn](https://huggingface.co/datasets/linagora/linto-dataset-audio-ar-tn), under CC BY 4.0: the Tunisian recordings, part TunSwitchCS.
- Radar's own test, December 31, 2026: free spelling marks set aside on both sides; the larger model at revision d99838e on four threads.
