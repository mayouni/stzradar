# tinyasr-web: a web page that listens in Arabic, with a 31 megabyte download and no server

```json
{
  "id": "2027-01-02-tinyasr-web-hearing-in-a-page",
  "date": "2027-01-02",
  "title": "tinyasr-web: a web page that listens in Arabic, with a 31 megabyte download and no server",
  "kind": "release",
  "summary": "tinyasr-web is a free package, under Apache 2.0, that lets any web page write down speech on the visitor's own device. It carries TinyASR, the small hearing models published by Telegram, and adds what a page needs: the microphone, files, subtitles, a download that resumes, a check of each file, and use without a connection. Radar gave its public page 15 Arabic and 15 French recordings. Arabic had 22 word errors of 310, about the same as with TinyASR's own page. The 3 minutes 21 seconds of Arabic took 8.9 seconds on four threads at most. The browser's record shows the model coming in and no recording going out. Softanza's author tried it in Arabic and in Tunisian and found it excellent. In one sentence the speaker reads 06:30 and 07:30 as thirty-six and thirty-seven, and the page writes 36 and 37, as it hears.",
  "stance": "adopt",
  "relevance": "high",
  "level": "action",
  "audiences": [
    "developer",
    "user",
    "maintainer",
    "learner"
  ],
  "notice": {
    "developer": "You can add dictation to a page with a few lines. Ask for one language, show the download, and serve the model files from your own address. Use HTTPS: the microphone and the check of the files both depend on it.",
    "user": "Your browser can write down what you say while your voice stays on your device. Read numbers and hours again before you use the text.",
    "maintainer": "A page that listens is now within reach for Softanza: about 34 megabytes on the first visit for Arabic. Take the small-first, full-next start as a pattern.",
    "learner": "A program can start with a small model that arrives at once, then change to a better one during a pause in your speech."
  },
  "areas": [
    "softanza",
    "foundry",
    "aicha",
    "zindara"
  ],
  "domains": [
    "models",
    "web",
    "devices"
  ],
  "concerns": [
    "sovereignty",
    "speed",
    "correctness",
    "cost"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Put hearing in the first public page of Softanza's small models: Arabic and French packs served from our own address, a test of hours and numbers, and a measure on a phone.",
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
      "title": "tinyasr-web (source code)",
      "url": "https://github.com/hksharma2004/tinyasr-web",
      "by": "hksharma2004",
      "read": "2027-01-02"
    },
    {
      "title": "tinyASR[web] (public page)",
      "url": "https://asr.harsh1.me",
      "by": "hksharma2004",
      "read": "2027-01-02"
    },
    {
      "title": "tinyASR[web] documentation",
      "url": "https://asr.harsh1.me/docs/",
      "by": "hksharma2004",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "speech-recognition",
    "arabic",
    "tunisian",
    "french",
    "browser",
    "webassembly",
    "on-device",
    "measured"
  ]
}
```

## What happened

On December 29, 2026, an independent developer published tinyasr-web. It is a package for web pages, built on [TinyASR](2026-12-31-tinyasr-telegram-pocket-hearing.md), Telegram's
family of small hearing models. TinyASR gives the models and the program that runs them. The package adds the work around them:

- **The microphone.** The page shows a draft while the person speaks, then the settled text, and says when the speaker has finished.
- **Files and subtitles.** A recording or a video gives a text, the time of each word, and a subtitle file. One line adds captions to a video already on a page.
- **A careful download.** The model arrives in parts of 4 megabytes, so a broken connection continues where it stopped. Each file is compared with a fingerprint (SHA-256) written in
  the package.
- **Use without a connection.** After the first visit, the listening needs no network.
- **A quick start in English.** A model of 2.5 megabytes comes with the package and begins at once. The full model of 33 megabytes takes its place at the next pause. The author
  reports first words after about 3 seconds in place of 16 on a 20 megabit connection.

## What Radar measured

Radar opened the public page in a desktop browser and gave it the recordings of its December test, 15 in each language, joined into one file with a short silence between them.

| language | recording | time taken | word errors |
|---|---|---|---|
| Arabic | 3 min 21 s | 8.9 s | 22 of 310 (7%) |
| French | 3 min 8 s | 6.4 s | 43 of 448 (10%) |

- **The quality is TinyASR's own.** In December, TinyASR's page made 20 errors on the same Arabic words. Several of the 22 are only a number written in digits.
- **It is faster.** The December page used one thread and took 28 seconds for the same Arabic speech. This one uses up to four.
- **The voice stayed in the browser.** The browser's record of requests shows the program and the models coming in. It shows no recording going out. The page itself counts its visits with
  two common services.
- **It writes what it hears.** "Between 06:30 and 07:30" came out as "between 36 and 37". Corrected on January 2, 2027: Radar first called this an error of the model. Several independent models write the same, one in full words, because the speaker reads the hours that way.

Softanza's author tried the page too, in Arabic and in Tunisian, and the verdict was "excellent". Radar's December count on ten short Tunisian recordings was 28 errors of 72 words, many of
them a second correct spelling. A person who knows the language judges whether the message came through; a count of words judges the spelling. Both are useful.

## What to know before using it

- **Serve the files yourself.** By default the models come from Hugging Face, which sees the visitor's address. One setting moves them to your own site.
- **Use HTTPS.** On a plain HTTP address, browsers close the microphone, and the package accepts a downloaded file without comparing its fingerprint. This is its code's choice when the browser
  offers no tool for the comparison.
- **Keep the default of the compatible mode.** The package can replace the browser's own speech function and then works on the device. Its option `processLocally = false` returns to
  the browser's function, which sends the voice to a server in Chrome and Safari.
- **Safari clears saved files** after seven days of use without a visit, so the download can come again.
- **The author tested on a computer**, in three browser families, with Hindi and English measured.

## Why it matters to Softanza

- **Hearing now fits in a first visit.** For Arabic: 31 megabytes of model, 2 of voice detection, and about 1 of program.
- **The pack for French is separate**, 32 megabytes. A page that serves both languages downloads only the one its visitor speaks.
- **It is a good answer for a school or a health centre.** One visit with a connection, then dictation without it, and the voice stays in the room.

## What it prepares for later

The small-first, full-next start is a pattern for every page that carries a model. The visitor begins at once with the small one, and the better one arrives while they work. A 2.5 megabyte
model that hears Arabic or Tunisian would give the same quick start to our own readers, and TinyASR's training recipes are public.

## What we do

- RADAR-PAGEHEARING-01, to the intelligence desk: add hearing to the proposed public page of small models, with Arabic and French first.
- Before any use, test hours, prices and quantities separately: a wrong number in a good sentence is easy to miss.
- Look again by 2027-07-02.

## Sources

- [tinyasr-web](https://github.com/hksharma2004/tinyasr-web), version 0.5.3, its [public page](https://asr.harsh1.me) and its [documentation](https://asr.harsh1.me/docs/).
- Radar's own test, January 2, 2027: FLEURS recordings; spelling marks and punctuation set aside on both sides.
