# Seven cameras on a small computer that served three: match the model's input to the camera

```json
{
  "id": "2026-12-27-seven-cameras-one-small-computer",
  "date": "2026-12-27",
  "title": "Seven cameras on a small computer that served three: match the model's input to the camera",
  "kind": "practice",
  "summary": "Dhruv Modi reports that an NVIDIA Jetson Orin Nano with 8 GB now watches seven cameras at 25 pictures a second, where it watched three. The program was rewritten from Python to Rust, the graphics processor is kept busy, and the detector reads a wide picture in place of a square one. This last change is simple and general: a wide camera picture placed in a square leaves 44% of it empty, and the model works on the empty part too. Radar's calculation predicts 60% of the work after the change, and the post measured 60.5%. The figures are the author's own, from recorded video.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Look at the shape your model reads. If it is a square and your camera is wide, up to 44% of each run is spent on filling. Many detectors accept a wide input whose sides are multiples of 32.",
    "maintainer": "Softanza's detectors of objects and faces place each picture in a square. For a wide camera picture, a fitted input would ask for about 60% of the work.",
    "learner": "Before buying a faster computer, find where the time goes. Here part of it went to looking at nothing."
  },
  "areas": ["softanza"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "cost", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh an input fitted to the picture's shape for the object and face detectors, and compare its time and its detections with the square input on the same pictures before choosing", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "From 3 to 7 live camera streams on the same 8 GB edge device", "url": "https://www.linkedin.com/posts/dhruv-modi-082219195_rust-edgeai-computervision-share-7541856170685317120-qK3l/", "by": "Dhruv Modi", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["vision", "camera", "edge", "jetson", "yolo", "performance"]
}
```

## What happened

On 2026-12-24 Dhruv Modi described how one small computer, an NVIDIA Jetson Orin Nano with 8 GB of memory, went from
three cameras to seven, each at 25 pictures a second. The cameras feed a **detector**, a model that finds objects in a
picture and draws a box around each one. Four changes were made.

| change | effect reported |
|---|---|
| the program rewritten from Python to Rust | processor use from 51% to 34%, with three cameras |
| a wide input for the YOLO detector | 7.6 to 4.6 ms a picture |
| the next picture queued while the present one is computed | the graphics processor stays busy |
| a wide input and 100 candidate objects in place of 300, for the RF-DETR Nano detector | 6.8 to 4.4 ms, with a small loss of accuracy |

The chart under the post says that the first figures come from recorded video. The author gives a test in production as the
next step.

## The square and the wide picture

A detector is often built to read a square, for example 640 by 640 points. A camera picture is wide. To enter the square it
is made smaller, and the rest of the square is filled with a plain colour. The model computes the filling as carefully
as the picture.

Radar worked out the sizes. A wide picture in a 640 square covers 640 by 361 points, so **44% of the square is filling**.
The nearest input whose sides are multiples of 32, as these detectors ask, is 640 by 384: 60% of the square. The post
measured 4.6 ms against 7.6, which is 60.5%. The calculation and the measurement agree.

The same figures show why several changes were needed. At 7.6 ms a picture, one graphics processor has time for five
cameras, and the first program served three: its limit was elsewhere. At 4.6 ms there is time for eight, and seven were
reached. This calculation counts one detector run for each picture.

## Why it matters to Softanza

Softanza finds objects with YOLOX and faces with YuNet, on the user's own computer. Radar read the code: both place the
picture in a square, of 416 and 640 points. For a wide camera picture, a fitted input would ask for about 60% of the
work, and the picture itself would keep exactly the same size.

The gain depends on the shape. A 4:3 picture leaves 25% of filling, and a square one leaves none. A detector was trained
with squares, so its results on the fitted shape are compared before the choice.

## What we do

- Send to the intelligence desk: weigh a fitted input for both detectors, with time and detections compared on the same
  pictures.
- Look again by 2027-06-27.

## Sources

- Dhruv Modi, [the post and its chart](https://www.linkedin.com/posts/dhruv-modi-082219195_rust-edgeai-computervision-share-7541856170685317120-qK3l/),
  2026-12-24. The percentages of filling and the number of cameras for each time are Radar's own calculation.
- Radar's entry on [a cascade of models for camera frames](2026-12-24-vision-cascade-camera-frames.md).
