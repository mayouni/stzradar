# FlashSfM: from a folder of photos to a 3D scene in about one second

```json
{
  "id": "2027-01-02-flashsfm-photos-to-a-3d-scene",
  "date": "2027-01-02",
  "title": "FlashSfM: from a folder of photos to a 3D scene in about one second",
  "kind": "paper",
  "summary": "Hao Xuan Zhang and Zhengbo Zou published FlashSfM, a program that takes a folder of photos of one place and finds where each photo was taken. It needs 0.42 second on average on nine public scenes, and with a second program, InstantGS, the whole way from the photos to a 3D scene takes 0.95 second. These times are measured on a strong graphics card, in a program already running and warmed up on the same scene. No step is new, say the authors: the gain comes from removing work that does not change the result, above all most comparisons between photos. Days after the code opened, another developer brought it to the cards of five other makers, phones included.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "Before you make a step faster, measure what it adds. Here, comparing all pairs of photos costs five times the total time and adds half a point of accuracy.",
    "maintainer": "When you publish a speed, say what was already warm. This paper gives the warm time, the first run on a new scene and the start of the program, each with its number.",
    "learner": "All the steps are classical and explained in ten pages: find points, match them, place the cameras, refine. It is a good map of the subject.",
    "user": "A few dozen overlapping photos of a place can become a scene that you turn around. The program needs a computer with a recent graphics card."
  },
  "areas": [
    "gpu",
    "foundry",
    "atelier"
  ],
  "domains": [
    "models",
    "devices",
    "interfaces"
  ],
  "concerns": [
    "speed",
    "correctness",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Compare a folder of photos in two passes: a cheap look at every pair, then the exact comparison for the best partners only; measure what the second pass loses.",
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
      "title": "Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second",
      "url": "https://arxiv.org/abs/2612.45186",
      "by": "Hao Xuan Zhang, Zhengbo Zou",
      "read": "2027-01-02"
    },
    {
      "title": "FlashSfM (code)",
      "url": "https://github.com/harryzhangzhx/FlashSfM",
      "by": "Hao Xuan Zhang, Zhengbo Zou",
      "read": "2027-01-02"
    },
    {
      "title": "InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training",
      "url": "https://arxiv.org/abs/2612.29510",
      "by": "Jongyoon Kim, Jungdam Won",
      "read": "2027-01-02"
    },
    {
      "title": "FlashSfM Vulkan (a version for other graphics cards and phones)",
      "url": "https://github.com/unclearness/flashsfm-vulkan",
      "by": "unclearness",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "3d",
    "photos",
    "gpu",
    "gaussian-splatting",
    "benchmarks",
    "vulkan"
  ]
}
```

## What happened

Take many photos of a place while walking around it. A program can find, from the photos alone, where the camera stood for each one. This
step is called **structure from motion**. A second program then fills the place with millions of small coloured clouds, called
**Gaussians**, and the scene can be seen from any side.

The second step already took less than a second. The first took minutes. **FlashSfM** brings the first below a second too.

| From photos to a 3D scene, mean of 13 scenes | Time | Quality of the picture (PSNR, higher is better) |
|---|---|---|
| FlashSfM, fastest setting | 0.95 s | 26.87 |
| FlashSfM, finer setting | 1.81 s | 27.41 |
| GLOMAP, a known program, then the same second step | 349 s | 26.86 |

The code is open under Apache-2.0, and so is InstantGS.

## Where the time went

The paper says it plainly: no step is new in principle. Two decisions make the gain.

1. **Remove the work that does not change the result.** With 185 photos there are 17,020 pairs to compare. The program first compares only
   the 512 largest details of each photo, counts the votes, and keeps 24 partners for each. Comparing all pairs in full takes five times the total
   time, and adds half a point of accuracy.
2. **Keep everything on the graphics card, in large groups.** The photos are decoded there, and the next step reads them there, without a
   file in between.

## How to read "one second"

- The card is an RTX 4090. The program was already running and had done the same scene once, without being timed.
- The first run on a new scene adds 0.1 to 0.3 second, and the start of the program a few seconds. The authors give these numbers themselves.
- The method was adjusted on the same scenes that judge it, and the paper says so. New scenes are the test that remains.
- GLOMAP keeps more precise positions on all nine scenes of the first set. Buildings with parts that look alike can be assembled wrongly, and two
  runs can differ.

## A week later, on a phone

The code opened on December 26. On January 2, a developer named unclearness published a version written with Vulkan, a common language of graphics
cards. On the same 185 photos, for the first step:

| Device | Time |
|---|---|
| NVIDIA RTX PRO 6000 | 0.34 s, equal to the original on the same card |
| AMD Radeon | 1.7 s |
| Apple M5 Pro | 1.9 s |
| Intel graphics inside a desktop processor | 17.7 s |
| Three phones and tablets | 15.5 to 26.7 s |

These are the developer's own measures. They show that the open way loses nothing here against the maker's own language.

## Why it matters to Softanza

- **Our GPU layer made the same choice**: it speaks one language to the cards of every maker, through WebGPU and Vulkan. This is good
  evidence for it.
- **Cheap look first, exact look after** serves every task that compares all things with all others: photos, documents, records.
- **The honest way to write a speed** is in this paper: warm time, first time, start time, and the scenes where the method loses.

## What it prepares for later

A place could enter a lesson, a game or a museum page from a walk with a phone: an old house, a workshop, a mountain road. The photos give
the real shape, and an artist or a learner builds on it.

## What we do

- Propose the two-pass comparison for a folder of photos to the desk of our image tools.
- Look again by 2027-07-02.

Radar read the paper and both code pages, and ran neither program.

## Sources

- [The paper](https://arxiv.org/abs/2612.45186) and [its code](https://github.com/harryzhangzhx/FlashSfM), Apache-2.0
- [InstantGS](https://arxiv.org/abs/2612.29510), the second step, Apache-2.0
- [FlashSfM Vulkan](https://github.com/unclearness/flashsfm-vulkan), Apache-2.0
- The announcement by Hao Xuan Zhang on LinkedIn
