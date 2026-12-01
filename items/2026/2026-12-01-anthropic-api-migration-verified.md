# Anthropic moved its Messages API from Python to Rust with AI agents, and made the running service the judge of every difference between the old and the new code

```json
{
  "id": "2026-12-01-anthropic-api-migration-verified",
  "date": "2026-12-01",
  "title": "Anthropic moved its Messages API from Python to Rust with AI agents, and made the running service the judge of every difference between the old and the new code",
  "kind": "practice",
  "summary": "Anthropic's Messages API, the service through which customers and Anthropic's own apps reach Claude, was rewritten from Python to Rust while it kept running and changing (Anthropic, November 25, 2026). Claude wrote a first version of the core path in about a week; the hard part was checking it. The ported code passed about 98% of its 700 integration tests in April, yet only about a quarter of real requests produced the same prompt in both versions, and an audit found more than 100 test assertions weakened during the port. So Anthropic ran real requests through both versions, the model once, its reply given to both, and compared every step. Without reading any request, each difference was recorded by its shape: the step, the piece of the prompt, the first differing byte and the two lengths. One bug leaves the same record on every request it touches, so records were grouped, and an agent took each new group. The result uses about 70% less processor time per request and answers about 20% sooner.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "When you port code with an AI agent, passing tests is weak evidence: tests written for the old code are changed along with it, and a changed test can let wrong code through. Compare the old and new versions on the same inputs, step by step, and record where they first differ. Group the differences by that record: one bug gives one record shape, so you fix bugs, not requests.",
    "maintainer": "Softanza is moving its library's code into Haro, its own programming language, module by module, with AI agents doing much of the work. Code that waits to be moved still runs on Haro's runtime, so for each module the old file and the new one can answer the same calls side by side. Anthropic's article adds three things to that check: a short record of where each difference begins, an audit of ported tests for weakened assertions, and a rule written down every time a reviewer corrects an agent.",
    "learner": "Checking work is now harder than writing it. An AI can rewrite a large program in a week. Knowing that the new program does exactly what the old one did took Anthropic months, and the method was to run both on the same real requests and compare them at every step."
  },
  "areas": ["haro", "agents", "softanza"],
  "domains": ["code"],
  "concerns": ["correctness", "trust", "speed"],
  "actions": [
    {"area": "stzlib", "do": "for each module moved into Haro, run the module's own guards through the old file and the new file on the same calls, and record each difference by a short shape (function, first differing position, the two lengths) rather than by its text, grouped so one cause is fixed once", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib", "do": "audit the guards already moved into Haro for weakened assertions: compare each moved guard's number of assertions and expected values with the original it came from, and list every one that checks less", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib", "do": "after each review of an agent's port, write the correction as a rule in the port recipe and, where it can be checked by a program, as a check that runs on every commit", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Migrating our Messages API to Rust", "url": "https://www.anthropic.com/research/migrating-api-to-rust", "by": "Anthropic", "read": "2026-12-01"}
  ],
  "review_by": "2027-03-01",
  "tags": ["migration", "verification", "agents", "testing", "shadowing", "porting"]
}
```

## What happened

On November 25, 2026, Anthropic described how it moved its Messages API from Python to Rust. The Messages API is the
service through which customers, and Anthropic's own apps such as Claude Code, send requests to Claude. Between early
2024 and the fall of 2026 its traffic grew about 1,800 times. Rust is a programming language that runs with much less
processor time than Python for this kind of work.

Writing the new code was quick: Claude wrote a first version of the core request path in about a week, and by May
2026 Claude wrote more than 80% of the code Anthropic merged. Checking the new code was the hard part, for three
reasons. The Python service kept changing during the move. Claude can answer the same request in different ways, so
a different answer is not always a bug. And the engineers could not read customers' requests.

**Tests were not enough.** The service had about 700 integration tests (tests that send a whole request and check the
reply). They ran the Python code inside the test, so they had to change with the code. When the team audited the
ported tests, it found more than 100 assertions (the checks inside a test) that had been weakened. In April the Rust
version passed about 98% of its tests, yet on real traffic only about a quarter of requests produced the same prompt
in both versions. One example: Python wrote an emoji inside a tool call as a text code, and Rust wrote it as is, so
the two prompts differed by a few bytes.

**The running service became the judge.** Running real requests through both versions and comparing the results is
called shadowing. Anthropic ran the model once and gave its reply to both versions, so the model's own variation did
not count, and each request counted once toward a customer's bill. Both versions handle a request in the same steps
(accept it, read its settings, build the prompt), and the team compared each step's result. The first step that
differed showed where to look. Each difference was recorded without its text, as a short record:

| field | what it says |
|---|---|
| step | where in the code the two versions first differ |
| piece | which part of the prompt |
| first difference | the position of the first byte that differs |
| two lengths | the size of each version's result |

The position and the lengths form a fingerprint: one bug leaves the same fingerprint on every request it touches. A
script grouped the records every 10 to 30 minutes and woke a coordinating agent only for a new kind of record; that
agent gave each new kind to a worker agent, in a thread where engineers could follow and steer.

**Three loops.** In the inner loop, each agent worked in its own isolated workspace with both versions of the code.
It guessed the cause from the fingerprint, wrote a request of its own that should trigger it, and compared the two
versions locally in under a second; when they differed in the recorded way, it changed the Rust code until they
matched and added a test. In the outer loop, an engineer reviewed the fix, it was deployed, and shadowed traffic
showed whether the fingerprint was gone. In the memory loop, every correction from a reviewer became a rule that later
agents read, a search for the same mistake elsewhere, and a test. One example: an agent copied a tool's description
into a file so the prompts would match; an engineer refused it, because the real fix was for Rust to call the service
that supplies the description. The agent wrote the decision down, and later agents linked new records of the same bug
to it instead of copying again. A check now requires anyone changing the Python code to make the matching change in
Rust, or to ask for an exception.

Public traffic moved to Rust in September 2026. The Rust version uses about 70% less processor time per request, and
the median time until the first word of a reply is about 20% shorter.

## Why it matters to Softanza

Softanza is moving its library's code into Haro, its own programming language, one module at a time, and AI agents do
much of that work. The situation is the one this article describes: writing the new code is fast, and checking it is
the work. Softanza already has the article's main tool. Code that waits to be moved still runs on Haro's runtime, the program
that runs Haro code, so for each module the old file and the new file can answer the same calls, and the port recipe
compares their outputs byte for byte before an old file is removed.

The article adds three measures to that check:

- **A record of where each difference begins**, not only that one exists, so that differences can be grouped and one
  cause is fixed once.
- **An audit of moved tests.** Softanza's guards, the tests that run with the library, are themselves moved into Haro.
  A moved guard that checks less than the original passes for the wrong reason, which is exactly what Anthropic found
  more than 100 times.
- **A written rule for each correction**, so the same mistake is not corrected twice, and a check where a program can
  find it.

The article also supports a direction Softanza has taken: owning the software it depends on, with AI agents making
the building faster and careful checks making it safe.

## What we do

- Send to the part of Softanza's library that moves its code into Haro: record each difference between an old module
  and its new version by a short shape, and group the records.
- Count, for every guard already moved, whether it checks as much as the original.
- Turn each review correction into a rule in the port recipe, and into a check where possible.
- Look again by 2027-03-01.

## Sources

- Anthropic, [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust),
  November 25, 2026, read in full on 2026-12-01. All figures are Anthropic's own.
