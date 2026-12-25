# A video model that remembers a place: small records of the past, found again by where the camera stands

```json
{
  "id": "2026-12-25-spatial-memory-codec",
  "date": "2026-12-25",
  "title": "A video model that remembers a place: small records of the past, found again by where the camera stands",
  "kind": "paper",
  "summary": "Some models generate a video as a camera moves through a place. Most keep only the last moments, so a room can change when the camera comes back to it. A paper accepted at ICLR 2027 gives such a model a memory: what was seen is stored as small records, each with a short label that says what it shows, where and when. To draw a new view, the model compares all the labels and opens only the few records that fit. It generates 28.3 frames a second at 512 by 768 pixels on one NVIDIA B200, a data-centre processor. The announced two hours of memory were tested on recorded driving footage joined from nine drives, with the memory rebuilding views; the generated clips are of 128 frames. The method needs the exact position of the camera.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "The useful pattern is general: keep a short label beside each stored record, compare the labels, and open only a fixed number of records. The cost of using the memory then stays the same while the store grows. Comparing the labels still grows with the store.",
    "learner": "A memory has two separate costs: keeping and finding. This paper keeps about 12.6 GiB for each hour of video, and finds what it needs and draws the view in about 19 thousandths of a second.",
    "maintainer": "Look again when the code is published, and check its licence and the size of machine it needs."
  },
  "areas": ["stzlib.intelligence"],
  "domains": ["models", "devices"],
  "concerns": ["correctness", "speed", "cost"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Learning a Spatial Memory Codec for Video World Models", "url": "https://arxiv.org/abs/2612.36761", "by": "Maksym Aslianskyi, Kfir Aberman, Chaim Baskin and Or Patashnik", "read": "2026-12-25"},
    {"title": "Project page, with example videos", "url": "https://aslyansky-m.github.io/spatial-memory-codec/", "by": "Maksym Aslianskyi and others", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["video", "world-models", "memory", "retrieval", "iclr-2027"]
}
```

## What happened

A video world model draws what a camera would see as it moves through a place. When the camera turns away and comes
back, the place should be the same. A model that keeps only recent frames invents it again.

The paper's memory works in three steps:

1. **Write.** Every eight frames become up to four small records. A plain scene gets fewer records than a rich one.
2. **Label.** Each record has a short label: what it shows, where the camera was, and when.
3. **Read.** For a new view, all the labels are compared with the camera's position, and only the best few records are
   opened.

The table compares it with other models that generate a video piece by piece, on 178 clips where the camera returns to
a place. A higher likeness score is better.

| model | likeness to the real video (PSNR) | error in camera direction |
|---|---|---|
| this paper | 16.25 | 2.0 degrees |
| AlayaWorld v1.1 | 13.38 | 21.5 degrees |
| ReWorld-5B | 12.41 | 16.6 degrees |
| SANA-WM | 12.18 | 16.5 degrees |

**What "nearly two hours" means.** The authors joined recorded footage from nine drives into stores of 1.87 to 1.98
hours, then asked the memory to rebuild known views. The quality changed by at most 0.3 decibels, so the unrelated
footage did little harm. This tests finding a view in a long store. For generated video, the authors chose short clips,
because generated video drifts over time and the two errors would mix.

**What it depends on.** The camera's position must be known, and a wrong position harms the result more than a damaged
picture. The store grows by about 12.6 GiB an hour. On moving objects, an earlier method, Gen3C, scores higher.

## Why it matters to Softanza

The lesson goes beyond video. Any long memory, of an agent, a set of documents or a camera, meets the same choice: read
everything, keep only a summary, or keep small records with good labels and open a few. The third keeps the reading
cost fixed, and it depends entirely on the label. Here the label is a position, and a wrong position gives a wrong
memory. In an agent's memory, the label is the subject, the source and the date.

The model itself runs on a data-centre processor, so Softanza follows the idea rather than the program.

## What we do

- Follow it. The authors announce that the code is coming.
- Look again by 2027-06-25.

## Sources

- Maksym Aslianskyi and others,
  [Learning a Spatial Memory Codec for Video World Models](https://arxiv.org/abs/2612.36761), 2026-12-22, accepted at
  ICLR 2027. The figures are the authors' own.
- The [project page](https://aslyansky-m.github.io/spatial-memory-codec/), with videos to compare.
- Radar's entry on [an agent's memory in a Google Doc](2026-12-25-gdocs-agent-memory.md).
