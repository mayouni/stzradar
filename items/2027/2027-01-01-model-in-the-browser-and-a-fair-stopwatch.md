# A speech model in the browser, and a stopwatch that must start at the same place

```json
{
  "id": "2027-01-01-model-in-the-browser-and-a-fair-stopwatch",
  "date": "2027-01-01",
  "title": "A speech model in the browser, and a stopwatch that must start at the same place",
  "kind": "practice",
  "summary": "A developer shows a page where a speech model of Cohere listens and writes inside the browser, on the visitor's own graphics chip: the voice stays on the computer. The same page announces that a model reaches the chip 8.3 times faster with a new way of loading, inspired by FutureTensor of the LightSeek Foundation. Radar read the code and repeated the comparison with programs of its own. The slow side reads the file from the disk; the fast side starts with the file already in memory. When both start from the disk, the gain measured here is 1.14 times. The idea stays good, for a clear reason: what makes a second start fast is to keep the file in memory. Two lessons follow. A comparison needs the same starting point, and a proof of identity must see the order of the bytes.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "Before you believe \"8 times faster\", look where each stopwatch starts. Then give both sides the same start, and change one thing at a time.",
    "learner": "A checksum is a short number that summarises a file. A good one changes when the content changes, and also when the pieces change places.",
    "maintainer": "To prove that two files are the same, use a known method such as SHA-256. A formula written for the occasion may miss an exchange of two pieces."
  },
  "areas": ["softanza", "testoor", "stzlib.intelligence"],
  "domains": ["models", "web"],
  "concerns": ["speed", "trust", "sovereignty"],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "For models in a browser page, read the file straight into its final place, group the small pieces, and report the time of a first visit, a return visit and a restart separately.",
      "state": "routed",
      "dates": {"proposed": "2027-01-01", "routed": "2027-01-01"}
    },
    {
      "area": "testoor",
      "do": "Consider two checks for performance claims: both sides start from the same place, and a proof of identity fails when two pieces are exchanged.",
      "state": "routed",
      "dates": {"proposed": "2027-01-01", "routed": "2027-01-01"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "futuretensor-web, code at 2643c991", "url": "https://github.com/anusheel/futuretensor-web", "by": "anusheel", "read": "2027-01-01"},
    {"title": "The announcement", "url": "https://lnkd.in/p/dgPSK4mh", "by": "the author of futuretensor-web", "read": "2027-01-01"},
    {"title": "FutureTensor: a successor to Safetensors", "url": "https://lightseek.org/blog/lightseek-futuretensor.html", "by": "LightSeek Foundation, TokenSpeed team", "read": "2027-01-01"},
    {"title": "cohere-transcribe-2.0-nano, version for the browser", "url": "https://huggingface.co/onnx-community/cohere-transcribe-2.0-nano-ONNX", "by": "onnx-community", "read": "2027-01-01"}
  ],
  "review_by": "2027-07-01",
  "tags": ["webgpu", "browser", "speech", "model-loading", "benchmark", "checksum", "performance"]
}
```

## What happened

A model is a large file of numbers. Before it answers, these numbers travel from the disk to the memory, then to the graphics chip. The LightSeek Foundation published FutureTensor on
December 29, 2026: on 32 large chips, a model of 1.56 TB is ready in 14 seconds where the usual way takes more than six minutes. Two days later, a developer brought the idea to the browser, under the
free MIT licence, with a page where anyone can try it.

The page does two separate things: a **race** between two ways of loading, and a **speech studio** where Cohere Transcribe 2 Nano writes what it hears, on the visitor's chip.

## What is true in it

- **The speech runs on the computer of the visitor.** The voice is never sent away. This model weighs about 370 MB in its browser version, and its licence (Apache 2.0) allows any use.
- **Grouping is a good idea.** The model has 939 pieces, and 465 of them are smaller than 4 KB. To send them together, in 14 large blocks, avoids hundreds of small deliveries.

## What the code shows

The announcement compares 11.81 seconds with 1.42 seconds. Three facts of the code help to read these numbers:

1. **They are the total of several loads.** 6.43 GB per second during 1.42 seconds makes 9.1 GB: ten times the model. One load takes about 0.14 second against 1.2.
2. **The two sides start from different places.** The slow side reads the file from the disk at each turn, cuts it into 939 pieces and sends them. The fast side starts its stopwatch with the file already
   in memory, and with its places on the chip already reserved.
3. **The speech studio uses another loader,** and another file. The gain of the race is therefore a separate matter from the speed of the speech.

## What Radar measured

Radar wrote its own comparison, with 939 pieces in the same proportions, 228 MB in all, in a browser on a portable computer with an Intel graphics chip. Each number is the median of six turns:

| from | way | time |
|---|---|---|
| disk | cut into 939 pieces (the slow side) | 415 ms |
| disk | in large blocks | 363 ms |
| memory | cut into 939 pieces | 220 ms |
| memory | 939 pieces sent without cutting | 135 ms |
| memory | in large blocks (the fast side) | 110 ms |

- The race as the page runs it gives 415 against 110: **3.8 times** here. The author's computer, another machine, gave 8.3.
- From the same starting point, the disk, the large blocks give 415 against 363: **1.14 times**.
- **The first cause of the gain is the memory,** and the second is to avoid a useless copy of each piece.

LightSeek's own article separates these causes: it gives one time from the files and another from the memory, and it counts how many starts repay the preparation. This is the right way to present such a result.

## The proof that did not see the order

The page verifies that all the numbers arrived, with a checksum calculated on the chip. Radar rewrote its formula and tried it on 65,536 bytes. When one bit changes, the checksum changes: good. When the two halves of the
file are exchanged, or even when all the bytes are sorted, **the checksum stays the same**. The formula mixes the value of each byte and its position separately, so it never ties one to the other. The model may well be loaded correctly; this check
would stay green if two pieces had changed places, which is the natural error of a loader.

## Why it matters to Softanza

- **Speech in the page is within reach.** Radar measured this same model on Arabic and French in December, and it was the best of the small ones. A version that runs in a browser makes it a candidate for Softanza's voice tier.
- **Softanza announces speeds too.** Each of its figures should say where its stopwatch starts.
- **Testoor looks for checks that stay green when they should be red.** This formula is a clean example, in four lines.

## What it prepares for later

One day a page of ours will carry a model. Three times will matter to its visitor, and each needs its own promise: the first visit, where the file is downloaded; a return, where it is read from the disk; and a restart inside the
page, where it is still in memory.

## What we do

- RADAR-SAMESTART-01, to the intelligence desk and the Testoor desk.
- Look again by 2027-07-01.

## Sources

- [futuretensor-web](https://github.com/anusheel/futuretensor-web), MIT, `src/futuretensor.js` and `index.html` read in full for the race; [the announcement](https://lnkd.in/p/dgPSK4mh).
- LightSeek Foundation, [FutureTensor](https://lightseek.org/blog/lightseek-futuretensor.html), December 29, 2026 (CC BY 4.0).
- [The browser version of the speech model](https://huggingface.co/onnx-community/cohere-transcribe-2.0-nano-ONNX). The measurements are Radar's, with random numbers in place of the model's own.
