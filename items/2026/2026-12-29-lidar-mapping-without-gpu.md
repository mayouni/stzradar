# Does a robot that maps its surroundings need a GPU? Look at the sensor and the method first

```json
{
  "id": "2026-12-29-lidar-mapping-without-gpu",
  "date": "2026-12-29",
  "title": "Does a robot that maps its surroundings need a GPU? Look at the sensor and the method first",
  "kind": "practice",
  "summary": "The robotics engineer Muhammad Hammad Ullah advises trying a Raspberry Pi 5 before buying a board with a graphics processor, when a robot finds its position with a laser scanner. The advice is sound for the light scanner in the post, which sends 200,000 points per second: the two methods named, FAST-LIO2 and DLIO, are written for an ordinary processor. A 2026 study adds the other half. With a scanner that sends 1.3 million points per second, on a stronger board, DLIO still handled 99.9% of the scans without a GPU, and FAST-LIO2 only 10.3%. The method and the sensor decide before the board does. For Softanza, the lesson is to state how often work arrives, and what share of it is finished, before choosing a machine.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "Before you buy a board, write three numbers: how often a piece of work arrives, how long the slowest pieces take, and what share is finished. An average time hides the pieces that were dropped.",
    "learner": "A graphics processor helps when the same simple calculation is made on a great many points. A method that chooses a few hundred useful points can run on an ordinary processor.",
    "maintainer": "When Softanza measures a small board, report the share of the work finished and the time under which 95% of it falls, beside the average."
  },
  "areas": ["harobanda-edge", "softanza", "zindara"],
  "domains": ["devices", "learning"],
  "concerns": ["speed", "cost", "correctness"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "FAST-LIO2: Fast Direct LiDAR-inertial Odometry", "url": "https://arxiv.org/abs/2107.06829", "by": "Wei Xu and co-authors", "read": "2026-12-29"},
    {"title": "Direct LiDAR-Inertial Odometry: Lightweight LIO with Continuous-Time Motion Correction", "url": "https://arxiv.org/abs/2203.03749", "by": "Kenny Chen, Ryan Nemiroff, Brett T. Lopez", "read": "2026-12-29"},
    {"title": "Pelorus: Resource-Aware Lidar-Inertial Odometry", "url": "https://arxiv.org/abs/2611.22850", "by": "Charlotte Sieh and Mario Porrmann", "read": "2026-12-29"},
    {"title": "Mid-360 specifications", "url": "https://www.livoxtech.com/mid-360/specs", "by": "Livox", "read": "2026-12-29"},
    {"title": "LiDAR odometry-based flight with a Raspberry Pi 5", "url": "https://lnkd.in/p/dmxutv8u", "by": "Muhammad Hammad Ullah", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["lidar", "raspberry-pi", "embedded", "measurement", "real-time", "gpu"]
}
```

## What happened

A **LiDAR** is a laser scanner: it measures the distance to thousands of points around it, usually ten times per second. A robot can
compare each scan with the previous ones to know how far it has moved, and draw a map at the same time. A small motion sensor helps between two scans.

Many people buy a board with a graphics processor (GPU) for this work. The author asks a simple question first: does your method use it?
Two well-known methods, FAST-LIO2 and DLIO, run on the ordinary processor. The author reports having flown a drone indoors with such a method on a Raspberry Pi 5.

## What the papers say

Ten scans per second leave 100 milliseconds for each one.

- **On a small processor of an older generation than the Pi 5's**, FAST-LIO2 took between 44 and 100 milliseconds per scan, depending on the recording.
  It fits, and at the top of the range it uses all the time available.
- **On a laptop-class processor**, the same method took between 11 and 32 milliseconds.
- **DLIO's own paper** measured it on a fast 8-core laptop processor: 8 to 36 milliseconds. A figure for the Pi 5 is still to be published, as far as Radar's search shows.

## The sensor changes the answer

The scanner in the picture, a Livox Mid-360, sends 200,000 points per second. In 2026, two researchers tested several methods with a much denser scanner, 1.3 million points per
second, on an NVIDIA board of the kind the post compares with:

| method | scans handled | uses the GPU |
|---|---|---|
| DLIO | 99.9% | no |
| Pelorus, the authors' own, on the GPU | 99.7% | yes |
| Pelorus, on 8 processor cores | 93.1% | no |
| FAST-LIO2 | 10.3% | no |

FAST-LIO2 lost its position on that recording, while it finished it on a desktop computer. DLIO, also without a GPU, kept the pace; its position error weighed against its energy
was about twice that of Pelorus.

So the good order of questions is: how much does the sensor send, which method, and only then which board.

## Two details to know

- The coloured map in the picture is an example from the DLIO project, made on the campus of the University of California in Los Angeles.
- These methods estimate movement step by step, so small errors add up. Recognising a place already seen, to correct them, is a further piece of work with its own cost.

## Why it matters to Softanza

The same question comes with every small machine: is the board too weak, or is the work badly chosen? Three numbers answer it: how often work arrives, how long the slowest pieces take, and what share is finished.
The last one matters most. A program that drops nine pieces out of ten can still show a good average on the tenth.

Softanza has a small tool of the same family: an **estimator**, which joins a measure that drifts with an occasional correction, for example a stock counted from time to
time. Radar timed it on a laptop: about 5 microseconds for one prediction and one correction on a single quantity. Work of this size belongs on the ordinary processor.

## What it prepares for later

Softanza programs will run on small boards. A program could declare its rhythm, for example ten times per second, and the runtime could report the share it kept.
The owner would then know, from a figure, whether to change the program or the board.

It is also a clear lesson for learners: choosing a better method can be worth more than buying a stronger machine.

## What we do

- Keep the three numbers as the way to describe work on a small board.
- Look again by 2027-06-29, for published measurements on the Raspberry Pi 5.

## Sources

- Wei Xu and co-authors, [FAST-LIO2](https://arxiv.org/abs/2107.06829), table of times per scan.
- Kenny Chen and co-authors, [Direct LiDAR-Inertial Odometry](https://arxiv.org/abs/2203.03749).
- Charlotte Sieh and Mario Porrmann, [Pelorus](https://arxiv.org/abs/2611.22850), 2026, table of scans handled on an NVIDIA Jetson Orin NX.
- Livox, [Mid-360 specifications](https://www.livoxtech.com/mid-360/specs).
- Muhammad Hammad Ullah, [the flight with a Raspberry Pi 5](https://lnkd.in/p/dmxutv8u).
