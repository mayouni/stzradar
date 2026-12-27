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
    "maintainer": "Joining an unsteady measure with occasional corrections is a general tool, useful for a sensor, a stock or a clock. In a Radar test in Haro, it took the middle error from 46 metres to 1.3."
  },
  "areas": ["softanza", "testoor"],
  "domains": ["devices", "data"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "stzlib.math", "do": "weigh a small estimator that joins a drifting measure with occasional corrections, gives its own uncertainty, refuses a correction that does not fit, records each refusal, and says when it is lost", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}},
    {"area": "stzlib.intelligence", "do": "where several sources are joined in one answer, report what each one brought, by running again with one source removed", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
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

## What Softanza can learn now

The idea is general. A shop's stock drifts from its records until someone counts it. A clock drifts until it is set. In each
case a continuous measure drifts, and a rare correction brings it back. Radar wrote the smallest form of it in Haro,
86 lines with the test included: something moves at 10 metres a second, its speed is read with a small constant error, and a
position arrives every 10 seconds. One position in five is wrong by 60 metres.

| what is used | middle error | largest error |
|---|---|---|
| the speed alone | 46 m | 98 m |
| the speed and every correction | 13 m | 78 m |
| the speed and the corrections that fit; the others refused | 1.3 m | 11 m |

These are 40 runs of 300 seconds. Refusing what does not fit brings the largest gain.

**The danger hides in the rare case.** Over 4,000 runs, about 1 in 100 ended lost: one wrong position was accepted, and
then the true ones were refused, because they no longer fitted. A simple rule, to trust again after three refusals in a row,
helped little: 32 lost runs in place of 42. So such a tool needs three things besides its answer: how sure it is, what it
refused, and a way to say "I am lost".

Two more habits apply today:

- **Ask what each source brought.** When a search or an answer joins several sources, run it again with one removed.
- **Check with a second source.** A test whose expected answer comes from the same place as the answer proves little.

## What it can prepare for later

- **A machine that acts on time.** A position that arrives late is a wrong position. Its age and its certainty can travel
  with it, as declared facts that a program must read before acting.
- **Maps as a reference.** Softanza's geography module reads grids of heights and gives the height at a point. Comparing a
  measured profile with such a map is the next step towards finding one's place on it.
- **Simulated worlds as tests.** A landscape built from public maps lets a program meet a thousand situations before the
  first real one.
- **A lesson for students.** Drift, correction and doubt fit in 86 lines, and one can see them move.

## What we do

- Send to the mathematics desk: a small estimator with its certainty, its refusals and its "lost" state.
- Send to the intelligence desk: what each source brought to a joined answer.
- Look again by 2027-06-27, for the flights with each source switched on and off, or the first real ones.

## Sources

- Ajinkya Patil, [LRLA](https://github.com/Ajinkya-001/LRLA) and
  [the method](https://github.com/Ajinkya-001/LRLA/blob/main/docs/method.md), read 2026-12-27.
- The table and the count of lost runs are Radar's own tests of 2026-12-27, on an invented case: the first in Haro, the second in
  Python.
- First seen in the author's LinkedIn post of 2026-12-26.
