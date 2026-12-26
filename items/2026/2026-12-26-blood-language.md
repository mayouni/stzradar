# Blood: a language built around the time between an edit and its verdict

```json
{
  "id": "2026-12-26-blood-language",
  "date": "2026-12-26",
  "title": "Blood: a language built around the time between an edit and its verdict",
  "kind": "release",
  "summary": "Anomaly, the team behind the coding agent OpenCode, announced Blood on 2026-12-22: an open systems language under the MIT licence. It compiles to native programs and to WebAssembly, and manages memory by ownership, with no garbage collector. Its stated goal is seconds from an edit to a complete verdict: the authors report about 0.2 seconds to check a one-line change in their own 3.6 million lines. A function lists the services it uses, such as files or the clock, and a test can replace each of them. Tests with generated inputs are part of the language, and a library explores every state of a small model. The authors call it early pre-alpha: they state that the ownership checker still accepts some unsafe programs, that the cryptography is unaudited, and that it is unsuitable for production. Its contracts are checked while the program runs, which separates it from Rattle, where they are proved.",
  "stance": "learn",
  "relevance": "high",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "The idea to study is the replaceable service: a function names what it uses, and a test supplies a file system in memory or a fixed clock. Haro already governs what a program may open, and Testoor already names what makes a test vary; a declared stand-in would join the two.",
    "developer": "Try it on small programs, away from real secrets and real data. The authors promise no compatibility before version 1.0, and Windows support is experimental.",
    "learner": "A contract checked while the program runs catches a mistake when it happens. A contract that is proved rules the mistake out beforehand, for every input. Both are useful, and they are different promises."
  },
  "areas": ["haro", "testoor", "softanza"],
  "domains": ["code", "agents"],
  "concerns": ["correctness", "speed", "trust"],
  "actions": [
    {"area": "haro", "do": "weigh a declared stand-in for a door: a test gives a function a file system in memory or a fixed clock in place of the real one, judged by the same rules, so that Testoor can control what it already names as varying", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Blood, the repository", "url": "https://github.com/anomalyco/blood", "by": "Anomaly", "read": "2026-12-26"},
    {"title": "Blood security policy", "url": "https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md", "by": "Anomaly", "read": "2026-12-26"},
    {"title": "Effects, Errors and Diagnostics, in the Blood guide", "url": "https://github.com/anomalyco/blood/blob/HEAD/docs/guide/effects.md", "by": "Anomaly", "read": "2026-12-26"},
    {"title": "blood-benchmarks", "url": "https://github.com/anomalyco/blood-benchmarks", "by": "Anomaly", "read": "2026-12-26"},
    {"title": "A deep dive into the Blood programming language", "url": "https://flaviocopes.com/blood/", "by": "Flavio Copes", "read": "2026-12-26"}
  ],
  "review_by": "2027-03-26",
  "tags": ["programming-languages", "agents", "testing", "effects", "ownership", "incremental-compilation"]
}
```

## What happened

A **systems language** is used to write programs close to the machine: compilers, databases, command-line tools. Blood
is a new one, written in itself, by the team that makes OpenCode. The public repository holds the compiler, a standard
library, and libraries for windows, databases and web services. It had about 13,000 stars on 2026-12-26.

**The idea is a short wait.** When agents write code quickly, the slow part becomes knowing whether the code is right.
Blood keeps the results of earlier checks, checks again only what a change can affect, and skips the tests whose result
must be the same.

**A function says what it uses.** This one reads a file, so its first line says so:

```
fn page_size() -> u64 needs { std.sys.Fs } { ... }
```

In the real program it receives the disk. In a test it receives a file system held in memory, with one line. The same
works for the clock and for web calls, and the compiler refuses a function that uses a service it has left out.

**Three ways of testing come with it.**

| way | what it does |
|---|---|
| generated inputs | runs a test on many random values, then reduces a failure to a small example that can be replayed |
| simulated time | runs tasks in a fixed order, so that a race between two of them gives the same result each time |
| exploring a model | visits every state a small model can reach, and shows the shortest path to a broken rule |

## What to know before using it

The authors are direct about its state, and the points below come from their own pages.

- **Safety.** The ownership checker still accepts some unsafe programs. Cryptography and TLS are unaudited.
- **Contracts.** `requires` and `ensures` are checked while the program runs: "They are not proofs."
- **Speed.** The site announces wins over well-known tools. The separate benchmark repository is more reserved: for
  version 0.0.17 it had measured 6 of its 42 groups of tests, on a shared cloud machine, and one passed all of the
  authors' own criteria.
- **Defects.** Users report errors in the compiler daily. One, open on 2026-12-26, describes an index out of bounds that
  goes unnoticed in a certain expression.
- **Arabic.** An open report says that the window library on Windows orders text from left to right only, so Arabic is
  drawn wrongly there.

## Why it matters to Softanza

**The wait is part of the design.** Blood states its goal as a time, from edit to verdict, and arranges the compiler
around it. Softanza's rule of a short loop has the same aim, and Testoor chooses the tests a change can affect.

**A named need can be replaced.** Haro's languages declare which doors a program may open, such as files, network or
clock. Testoor names the functions whose result can vary from one run to another, and why. Giving a test its own door,
in memory and declared, would let the test control exactly what was named.

**One rule for agents is worth copying.** The project's instructions tell its agents to treat reports from outside as
untrusted: read the symptom, reproduce it, and write the correction themselves, without applying a patch pasted in the
report.

## What we do

- Radar proposes to the Haro desk to weigh a declared stand-in for a door, for use in tests.
- Look again by 2027-03-26, for the ownership checker and for measurements by others.

## Sources

- Anomaly, [Blood](https://github.com/anomalyco/blood), its
  [security policy](https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md) and its
  [guide to effects](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/effects.md).
- Anomaly, [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks).
- Flavio Copes, [A deep dive into the Blood programming language](https://flaviocopes.com/blood/), 2026-12-24.
- Radar's entry on [Rattle](2026-12-19-rattle-verified-rust-like-language.md).
