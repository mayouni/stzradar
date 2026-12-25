# How GPT-6.3 Astra appears to skip unchanged parts of a video, and what it then fails to see

```json
{
  "id": "2026-12-25-video-compression-blind-spots",
  "date": "2026-12-25",
  "title": "How GPT-6.3 Astra appears to skip unchanged parts of a video, and what it then fails to see",
  "kind": "practice",
  "summary": "A video model can save work by reading only the parts of a frame that changed. On 2026-12-17 Yuwei Niu of LMMs-Lab published 126 test calls to GPT-6.3 Astra and worked out, from the number of tokens billed, how it probably does this: frames are taken two by two, cut into squares of 32 by 32 pixels, and a square of the second frame that resembles the first is skipped. The tests also show the price. A grey square that lined up with the grid was missed 12 times out of 12, and found 12 times out of 12 once it moved by one pixel. With the saving switched off, the model found the first one 11 times out of 12. The authors of a 2025 paper with a similar rule presented the analysis as a sign that Astra uses their technique; the analysis itself says the behaviour is consistent with it.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["user", "developer", "maintainer"],
  "notice": {
    "user": "When you ask GPT-6.3 Astra to read small text or follow a small object in a video, ask it to switch video compression off. In the tests, asking it only to look at every frame left the compression on.",
    "developer": "If your program skips parts of an image that look unchanged, test it with a faint object placed exactly on the grid, and with an object that disappears. Both were missed here while every ordinary example worked.",
    "maintainer": "A step that skips unchanged frames needs two tests of its own: an object lined up with the grid, and an object that leaves the picture."
  },
  "areas": ["stzlib.intelligence", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["correctness", "speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "Add two cases to the proposed ladder for camera frames: a faint object lined up with the grid, and an object that disappears", "state": "routed", "dates": {"proposed": "2026-12-25", "routed": "2026-12-25"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "How Does Astra Compress Visual Context?", "url": "https://www.lmms-lab.com/posts/openai-visual-token-compression/", "by": "Yuwei Niu, LMMs-Lab", "read": "2026-12-25"},
    {"title": "DIVE-Bench: Codec-Style High-FPS Video Understanding", "url": "https://arxiv.org/abs/2509.14199", "by": "Haichao Zhang, Wenhao Chai, Shwai He, Ang Li and Yun Fu", "read": "2026-12-25"}
  ],
  "review_by": "2027-03-25",
  "tags": ["video", "tokens", "compression", "vision", "gpt-6-3-astra"]
}
```

## What happened

In most videos, one frame looks much like the one before it. A model that reads every frame in full reads the same wall
many times, and the user pays for it in tokens, the small units a model reads and bills.

Yuwei Niu sent simple made-up videos to GPT-6.3 Astra and watched how the bill changed. OpenAI has said that Astra can
encode several frames together. The method below is the author's reconstruction from outside, and it predicted the exact
bill of all 12 test videos:

1. Take the frames two by two, and read the first one in full.
2. Cut the second into squares of 32 by 32 pixels, and compare each with the same square of the first.
3. Read only the squares that differ by more than a set level, plus the top left and bottom right squares.

Because frames go two by two, the saving on a motionless video stops near one half.

**What the model then fails to see.** The author built cases to test the rule:

| test | compression on | compression off |
|---|---|---|
| find a faint square lined up with the grid | 0 of 12 | 11 of 12 |
| find the same square, moved by one pixel | 12 of 12 | 12 of 12 |
| say that a faint square has gone | 0 of 5 | 5 of 5 |
| count 9 red dots on a striped background | 0 of 3 | 3 of 3 |

The first line has a simple explanation. When the object fills its squares exactly, no square contains an edge, only a
slight change of brightness. Each change is small enough to skip, so the whole object is skipped.

Asked to follow a small ball in every single frame, the model still chose to compress, 4 times out of 4 across the
tests of this kind. It stopped when it was told to switch compression off.

**The paper behind the announcement.** A 2025 paper by Haichao Zhang and colleagues, updated on 2026-12-18, uses a
similar rule to choose which squares to read. It reports 53.6% less preparation time at one frame a second, on a small
model. At that speed the rule alone keeps 90% of the squares; merging similar scenes brings it down to 14%. The two
methods share the comparison of squares and differ in time: the paper lets many frames follow one full frame, where
Astra appears to use pairs.

## Why it matters to Softanza

Softanza reads camera frames, and Radar proposed on 2026-12-24 that cheap steps come first, so that a large model sees
only the frames that need it. Skipping what looks unchanged is the first of those steps. These tests show how such a
step fails: silently, on a rare arrangement, while every ordinary example passes.

They also show a way to examine a closed product: change one thing in the input, and read the bill.

## What we do

- Propose two more cases to the intelligence desk for the camera ladder: a faint object lined up with the grid, and an
  object that leaves the picture.
- Look again by 2027-03-25.

## Sources

- Yuwei Niu, LMMs-Lab, [How Does Astra Compress Visual Context?](https://www.lmms-lab.com/posts/openai-visual-token-compression/),
  2026-12-17. Read in its Chinese version. The figures are the author's; Radar repeated none of the calls.
- Haichao Zhang and others, [DIVE-Bench](https://arxiv.org/abs/2509.14199), first version 2025-09-17, third version
  2026-12-18.
- Radar's entries on [the camera ladder](2026-12-24-vision-cascade-camera-frames.md) and on
  [GPT-6.3 Astra](2026-12-15-gpt-6-3-astra.md).
