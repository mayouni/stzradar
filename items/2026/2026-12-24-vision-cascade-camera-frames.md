# A cascade of vision models: small models look at every camera frame, a large one only at the doubtful few

```json
{
  "id": "2026-12-24-vision-cascade-camera-frames",
  "date": "2026-12-24",
  "title": "A cascade of vision models: small models look at every camera frame, a large one only at the doubtful few",
  "kind": "practice",
  "summary": "Narendra Kumar Vadapalli explains how to watch cameras without sending every picture to a large vision-language model. A fast detector drops empty frames, a second model compares what remains with known items, and the large model answers only for the doubtful cases. A small program gives 716 dollars a month in place of 22,500, for 100,000 frames an hour. That factor of 31 comes from the program's assumed values, above all that 3% of the frames reach the large model: at 10%, the same program gives a factor of about 10. The method is sound, and its gain has to be measured on one's own pictures, together with what the small models let through unseen.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza already holds each step: camera frames, a difference picture, an object detector, a comparison of pictures with words, and a description by a small vision-language model. A declared ladder that joins them, records where each frame stopped and samples the dropped ones, would let a camera run all day on an ordinary computer.",
    "developer": "Compare each frame with the last one before running any model; a still scene needs none. Then send to a model only what changed, and check a random sample of the frames you dropped: a miss is silent, so it has to be looked for.",
    "learner": "A cascade puts a cheap test first and an expensive one last. It saves money only when the cheap test settles most cases, and it is safe only when someone measures what the cheap test missed."
  },
  "areas": ["softanza", "agents"],
  "domains": ["models", "devices"],
  "concerns": ["cost", "speed", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh a declared ladder for camera frames that joins parts already in the library: the difference picture, the object detector, the comparison with words, and the description by a vision-language model; record for each frame the step that settled it, give a random sample of the dropped frames to the last step to estimate what is missed, and report the saving from the measured shares", "state": "routed", "dates": {"proposed": "2026-12-24", "routed": "2026-12-24"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Vision Models in Action: Real-World Pipelines with CLIP, YOLO, and VQA", "url": "https://www.narenvadapalli.com/blog/vision-models-in-action-clip-yolo-vqa-pipelines/", "by": "Narendra Kumar Vadapalli", "read": "2026-12-24"},
    {"title": "Ultralytics YOLO, licence", "url": "https://github.com/ultralytics/ultralytics", "by": "Ultralytics", "read": "2026-12-24"}
  ],
  "review_by": "2027-03-24",
  "tags": ["vision", "cascade", "camera", "cost", "edge", "yolo", "clip"]
}
```

## What happened

On 2026-12-23 Narendra Kumar Vadapalli published the third part of a series on vision models. Its subject is a common
waste: a shop or a factory sends every camera picture to a **vision-language model**, a large model that looks at a
picture and answers in words. The author proposes a **cascade**, in which cheaper models come first:

| step | model | what it does | time given |
|---|---|---|---|
| 1 | YOLO, an object detector | drops empty frames and cuts out the objects | about 4 ms a frame |
| 2 | CLIP or SigLIP, which compares pictures with words | recognises known items and near-identical pictures | about 12 ms a crop |
| 3 | a vision-language model | explains the doubtful cases | about 450 ms a question |

A short program computes the cost for 100,000 frames an hour: 22,500 dollars a month when every frame goes to the
large model, 716 with the cascade, 31.4 times less. The article calls its rates and times illustrative.

**What the factor rests on.** Radar worked through the program's formula. The share of frames that reach the large
model decides almost everything:

| frames sent to the large model | cost a month | saving |
|---|---|---|
| 1% | 266 dollars | 85 times |
| 3%, the article's value | 716 | 31 times |
| 10% | 2,291 | 10 times |
| 30% | 6,791 | 3 times |

The formula also counts parts of a graphics card. Renting whole cards, two with the cascade and thirteen without it,
the article's own prices give a saving of about 11 times. The saving stays large, and it belongs to each place's own
pictures. The article advises comparing a sample of the results with the judgement of a person; the program measures
cost only, and leaves out what the first steps miss.

## Why it matters to Softanza

Softanza runs its models on the user's own computer, where the limit is time more than rent. The cascade fits there
even better, and the library holds its parts: frames from a camera, the picture of the differences between two frames,
an object detector, a comparison of a picture with words, and a description by a small vision-language model.

The difference picture gives Softanza a step before the article's first one. A scene where nothing moved needs no
model at all. What a plan would add is the ladder itself, declared in one place: which step settles which case, and
where each frame stopped.

The detector is a choice of licence too. Ultralytics' YOLO is under AGPL-3.0, which asks a program that includes it to
publish its own source under the same terms. Softanza uses YOLOX, under Apache 2.0.

## What we do

- Send to the intelligence desk: a declared ladder for camera frames built from the library's own parts, with the step
  that settled each frame recorded, and a random sample of the dropped frames checked by the last step.
- Look again by 2027-03-24.

## Sources

- Narendra Kumar Vadapalli, [Vision Models in Action](https://www.narenvadapalli.com/blog/vision-models-in-action-clip-yolo-vqa-pipelines/),
  2026-12-23. The other shares in the table are Radar's own calculation with the article's formula.
- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), licence AGPL-3.0, read 2026-12-24.
