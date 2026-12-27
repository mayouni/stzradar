# MathGraph: after a change, which promises must be checked again?

```json
{
  "id": "2026-12-27-mathgraph-software-assurance",
  "date": "2026-12-27",
  "title": "MathGraph: after a change, which promises must be checked again?",
  "kind": "practice",
  "summary": "MathGraph, by Heath Sanchez and Metalogic Labs, keeps the promises that a program makes beside the evidence for each one: the test, the exact version it ran on, and the conditions. When the code changes, it names the promises whose evidence no longer covers the new version, and their state becomes unknown until the check runs again. Evidence can also be withdrawn, with a reason, and the history keeps everything. The method found real faults that were corrected in L4YAML, a NASA JPL project, and in the space library Nyx. The tool itself is young, and its demonstrations are its own.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Testoor, Softanza's test framework, already chooses the tests to run after a change. MathGraph adds the promise: a person who decides wants to know what still holds, in words.",
    "developer": "Test your test reader. Give it a broken report and see what it answers: anything other than a refusal is a green light with nothing behind it.",
    "learner": "A test that passed yesterday speaks about yesterday's program. After a change, the honest answer is 'unknown' until the test runs again."
  },
  "areas": ["testoor", "softanza"],
  "domains": ["code", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "testoor", "do": "count a damaged Testoor line as an unjudged claim, decide what the command answers when a run holds unjudged claims, and weigh a list of the promises to check again after a change", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "MathGraph", "url": "https://mathgraph.org/", "by": "Metalogic Labs", "read": "2026-12-27"},
    {"title": "MathGraph assurance version service", "url": "https://github.com/metalogiclabs/mathgraph/blob/main/docs/assurance-version-service.md", "by": "Metalogic Labs", "read": "2026-12-27"},
    {"title": "Reject malformed JUnit reports, L4YAML #232", "url": "https://github.com/nasa-jpl/L4YAML/pull/232", "by": "Heath Sanchez", "read": "2026-12-27"},
    {"title": "Preserve trajectory frame identity, Nyx #615", "url": "https://github.com/nyx-space/nyx/pull/615", "by": "Heath Sanchez", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["assurance", "evidence", "testing", "traceability", "dependencies"]
}
```

## What happened

Heath Sanchez, whose correction entered Linux this month, builds MathGraph around one question: when a part of a program
changes, which of its promises must be checked again?

A **promise** is a sentence a team relies on, such as "an exported path keeps its frame of reference". MathGraph links it to
its evidence and gives it one of three answers.

| answer | meaning |
|---|---|
| holds | the check passed, on this exact version, under these conditions |
| fails | the check ran and found a counter-example |
| unknown | the program moved, or the evidence was withdrawn, so the check must run again |

In the project's own demonstration, one shared part was changed. MathGraph named two promises of three to check again. The
tests then showed that one failed and that the other still held.

## Three faults that a green light had hidden

- **A broken report read as a success.** In L4YAML, the program that reads test reports accepted some damaged files. A
  maintainer reproduced the fault, asked for stronger tests, and merged the correction.
- **Right numbers with the wrong meaning.** In Nyx, a library for orbits, an exported path could carry the name of the wrong
  frame of reference. Each number looked normal.
- **A test that asks too little.** A rotation must keep lengths, and it must also keep right and left. In ANISE, a
  test of lengths alone would accept a mirror image. One more question, asked of the same numbers, tells them apart.

## What to know before using it

The project was opened in May 2026 and is mostly the work of two contributors. The site says exactly how far each result
goes. The method can be used today with any tool: write the promise, its evidence, the version and the conditions.

## Why it matters to Softanza

**Testoor has the first half.** Testoor sees a program as a graph and knows which test passes through which function, so it
chooses the tests to run after a change. MathGraph starts from the sentence that a person cares about. Together: these four
promises rest on what you changed.

**We gave Testoor a broken report.** Testoor marks a missing answer as "unjudged", which is right. Radar also found one
damaged line that it reads as ordinary text, and proposed that it be counted as unjudged as well.

## What we do

- Radar proposes this correction to Testoor, and a list of promises to check again after a change.
- Look again by 2027-06-27.

## Sources

- Metalogic Labs, [MathGraph](https://mathgraph.org/) and
  [its service](https://github.com/metalogiclabs/mathgraph/blob/main/docs/assurance-version-service.md).
- The corrections in [L4YAML](https://github.com/nasa-jpl/L4YAML/pull/232),
  [Nyx](https://github.com/nyx-space/nyx/pull/615) and [ANISE](https://github.com/nyx-space/anise/pull/933).
- Radar's entry on [the correction in Linux](2026-12-27-linux-rvgen-ambiguous-machine.md).
