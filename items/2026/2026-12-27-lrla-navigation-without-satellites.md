# LRLA: an aircraft that finds its way without satellites, in simulation, and an honest report of it

```json
{
  "id": "2026-12-27-lrla-navigation-without-satellites",
  "date": "2026-12-27",
  "title": "LRLA: an aircraft that finds its way without satellites, in simulation, and an honest report of it",
  "kind": "practice",
  "summary": "Ajinkya Patil spent almost a year on LRLA, a system that estimates an aircraft's position with satellite positioning switched off. It joins several weak sources: motion sensors, cameras, the distance to the ground, and a map of images and heights loaded before the flight. Over a simulated Réunion Island, the middle error of the longest flight is 2.05 metres over 319 seconds, from a known starting point. The report is a model of its kind: it says how the error was measured, and which questions the records leave open, among them how much the matching of images with the map really helped.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When several sources are combined, record each measurement that was accepted and each one that was refused. Without that record, a good result cannot say which source earned it.",
    "learner": "One method drifts slowly, another corrects now and then. Together they do better than either alone: this is called sensor fusion.",
    "maintainer": "Test the map with a second map. Here the simulated ground and the reference map come from different sources, so the system is not marked on its own answer sheet."
  },
  "areas": ["softanza", "testoor"],
  "domains": ["devices", "data"],
  "concerns": ["correctness", "trust"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Layered Resilient Localization Architecture", "url": "https://github.com/Ajinkya-001/LRLA", "by": "Ajinkya Patil", "read": "2026-12-27"},
    {"title": "How the flights were evaluated", "url": "https://github.com/Ajinkya-001/LRLA/blob/main/docs/method.md", "by": "Ajinkya Patil", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["navigation", "sensor-fusion", "simulation", "robotics", "evidence", "terrain"]
}
```

## What happened

A drone usually knows where it is from satellites (GPS and its cousins, together called **GNSS**). In a deep valley the
signal can be weak or absent. LRLA estimates the position without it, from sources that each have a weakness.

| source | what it gives | its weakness |
|---|---|---|
| motion sensors and forward cameras | how far and in which direction it moved | small errors add up with time |
| a camera that looks down | the speed over the ground | it needs a ground with visible details |
| the distance to the ground, compared with a map of heights | a correction of the position | flat land looks the same everywhere |
| the view of the ground, compared with satellite images | a correction of the position | the season or the light may have changed |

The first two are continuous, and they drift. The last two come now and then, and they bring the estimate back. Joining them
is called **sensor fusion**.

## The results

The author flew three routes in a simulator, over real images and heights of Réunion Island.

| flight | length | middle error | largest error recorded |
|---|---|---|---|
| 24 | 319 seconds | 2.05 m | 2.82 m |
| 25, a shorter route | 234 seconds | 0.94 m | 1.55 m |
| 26 | 261 seconds | 1.03 m | 1.90 m |

The post cites the first line, the longest flight and the least favourable figure. The aircraft knows its starting point and
its direction.

## What makes the report worth reading

- **Two maps.** The simulated ground comes from the French mapping agency, and the map carried on board from European
  satellites. Their details differ, as they would in life.
- **The method is written down**: how often the error was sampled, with which tolerance in time, and what this can miss.
- **The open question is named by its author.** In flight 26, the records show no correction from the comparison of images,
  and the error is among the lowest. So these flights leave open how much that comparison helped. The author proposes the
  test that would tell: the same route, with each source switched on and off.

The author gives real flight as the next stage. The tool that builds the simulated landscape, GeoTerrain, is open under the
MIT licence; the navigation program itself is private, and the repository presents its results.

## Why it matters to Softanza

The lesson goes well beyond aircraft. Any program that joins several sources (a search in several files, several models
that vote, several tests) meets the same question: which one earned the result? Two habits answer it: keep a record of each
piece of evidence, accepted or refused, and run again with one source removed.

Softanza's geography module reads grids of heights and gives the height at a point. This is the kind of map that such a
comparison starts from.

## What we do

- Keep the report as an example of how to present a result with its limits.
- Look again by 2027-06-27, for the flights with each source switched on and off, or the first real ones.

## Sources

- Ajinkya Patil, [LRLA](https://github.com/Ajinkya-001/LRLA) and
  [the method](https://github.com/Ajinkya-001/LRLA/blob/main/docs/method.md), read 2026-12-27.
- First seen in the author's LinkedIn post of 2026-12-26.
