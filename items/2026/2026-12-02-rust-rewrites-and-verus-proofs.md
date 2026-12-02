# Rewriting curl in Rust with agents, and proving the arithmetic with Verus: what memory safety covers and what it leaves

```json
{
  "id": "2026-12-02-rust-rewrites-and-verus-proofs",
  "date": "2026-12-02",
  "title": "Rewriting curl in Rust with agents, and proving the arithmetic with Verus: what memory safety covers and what it leaves",
  "kind": "practice",
  "summary": "Two readings of the same question. Daniel Stenberg, curl's maintainer, reports that AI agents rewrote curl's 185,000 lines of C into 340,000 lines of Rust in about three weeks, one of them for 8,600 dollars; in those same weeks curl merged over 300 commits, a little over 200 of them bug fixes, and of the 81 vulnerabilities confirmed in curl in 2026, 14 (17.3%) came from mistakes a memory-safe language would most likely have avoided. Microsoft Edge's team shows that Rust stops memory errors but leaves arithmetic and logic errors: with the Verus verifier they wrote contracts for three historical Brotli bugs, among them an unsigned subtraction done before checking that enough bytes were buffered, and Verus rejected each buggy version and accepted each fix, for every input of the modelled range. They now build a JPEG 2000 decoder with its contracts in the production code, and use AI to draft proofs that the verifier then checks.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza's engine is Zig built in ReleaseSafe mode, the same level of protection as Rust's checked builds: a wrapped subtraction or an index past a buffer stops at run time. Edge's lesson is the next level, a proof at authoring time that the subtraction happens only when the bytes are there, and Softanza already vendors the Z3 prover. curl's lesson is about time: the vendored curl is 8.22.0, and curl 8.23.0 fixed 21 flaws that affect it.",
    "learner": "A memory-safe language stops a program from reading or writing memory it does not own, but it does not stop a wrong calculation. A formal proof states a property, such as 'we never subtract more bytes than are available', and a verifier checks that it holds for every input in its stated range, where a test checks only the inputs it runs."
  },
  "areas": ["softanza"],
  "domains": ["code", "security"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "stzlib.security", "do": "move the engine's vendored curl from 8.22.0 to 8.23.0, which fixes 21 flaws affecting 8.22.0, one rated High (a use-after-free in HTTP/2 uploads, and the engine builds nghttp2); and check each vendored library's version against its upstream advisories on the weekly security sweep", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "testoor", "do": "add a guard kind that proves a length calculation instead of sampling it: a small verification twin of one length computation from the engine's readers of outside data, with its contract checked by the vendored Z3 through the logic module, rejecting the unchecked form and accepting the guarded one, as Edge did for Brotli", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "stzlib", "do": "Haroport: for each module already moved to Haro, list the commits that changed its original file after the port date and carry each fix into the moved file, since a rewrite stays behind a living project by every fix made during the move", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Actual curl rewrites in rust", "url": "https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/", "by": "Daniel Stenberg", "read": "2026-12-02"},
    {"title": "From Bug Hunting to Bug Prevention with Rust and Verus", "url": "https://microsoftedge.github.io/edgevr/posts/From-Bug-Hunting-to-Bug-Prevention-with-Rust-and-Verus/", "by": "Microsoft Edge", "read": "2026-12-02"},
    {"title": "curl vulnerability table (vuln.json)", "url": "https://curl.se/docs/vuln.json", "by": "curl project", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["rust", "verus", "formal-verification", "curl", "memory-safety", "rewrites", "ai-agents"]
}
```

## What happened

**curl, rewritten by agents.** Daniel Stenberg, who leads curl, reports two rewrites of curl and libcurl in Rust made
with AI agents this autumn, one of them stating a cost of 8,600 dollars. He counted 185,000 lines of C turned into
340,000 lines of Rust in a little over three weeks. In the same weeks the real curl merged over 300 commits, a little
over 200 of them bug fixes, and a few vulnerability fixes, at about 11 commits a day. His two figures:

| curl in 2026 | count |
|---|---|
| vulnerabilities confirmed | 81 |
| from mistakes a memory-safe language would most likely have avoided | 14 (17.3%) |
| that a Rust version would still have had | 67 |

His conclusion: the code was easy to convert because curl is documented, tested by thousands of cases and present in
every model's training data; what keeps a project ahead is its constant fixing and the community that does it, not
its language.

**Edge, from bug hunting to bug prevention.** Microsoft Edge's security team converts codecs and parsers to Rust, and
notes that Rust prevents memory errors but not arithmetic or logic errors. With Microsoft Research they use Verus, a
tool that lets a Rust function carry a contract: a `requires` clause (what holds when it is called) and an `ensures`
clause (what holds when it returns), which Verus checks by automated reasoning for every input the contract covers.

They tested it on three historical Brotli bugs, each through a verification twin, a small Rust copy of the one
calculation, with its contract:

| bug | what the contract says | buggy code | fixed code |
|---|---|---|---|
| a truncated 4-byte header needs 5 bytes: `4 - 5` on unsigned numbers | subtract only when enough bytes are buffered | rejected | verified |
| an allocation size multiplied by 8 can overflow | the byte count equals the size times 8, or the call refuses | rejected | verified |
| a remaining-byte count turned negative by a signed conversion, escaping the clamps | the copy length is the minimum of the three limits | rejected | verified |

They now write a JPEG 2000 decoder with Verus contracts in the production code itself, drawn from the standard. AI
drafts the model and the proofs, Verus checks them, and engineers review what each contract means. Their layers:
safe Rust for memory, Verus for the stated properties, tests for known cases, fuzzing for the unexpected.

## Why it matters to Softanza

**The first bug is the one usb2shell had.** Edge's first Brotli bug is an unsigned subtraction before a check that the
bytes exist, the same shape as the Linux USB flaw read the same day. Softanza's engine is written in Zig and built in
ReleaseSafe mode, which gives the protection of Rust's checked builds: that subtraction stops with a clean error
instead of wrapping. A proof goes one step earlier, at writing time, and Softanza's engine already vendors the Z3
prover, which its logic module drives. A verification twin of one length calculation, checked by Z3, works in Zig as
it does in Rust.

**A rewrite is measured by the fixes it keeps.** curl's figures apply in two places.

| where | what applies |
|---|---|
| the engine's vendored curl, 8.22.0 | curl 8.23.0, out on 2026-10-14, fixes 21 flaws that affect 8.22.0, one rated High: a use-after-free in HTTP/2 uploads |
| the move of Softanza's library to Haro | every fix made to an original file after its module was moved is carried into the moved file |

Modular's MAX License, read the same day, answers AI rewrites with a licence clause. Softanza's library is MIT and
free inside; its answer is the one curl gives: keep fixing, faster than a copy can follow.

## What we do

- Send to Softanza's security desk: move the vendored curl to 8.23.0, and check each vendored library against its
  upstream advisories on the weekly sweep.
- Send to Testoor: a guard kind that proves one length calculation with Z3, rejecting the unchecked form and
  accepting the guarded one.
- Send to the Haro port: for each moved module, carry the fixes made to its original file after the port date.
- Look again by 2027-03-01.

## Sources

- Daniel Stenberg, [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/),
  2026-11-17.
- Microsoft Edge, [From Bug Hunting to Bug Prevention with Rust and Verus](https://microsoftedge.github.io/edgevr/posts/From-Bug-Hunting-to-Bug-Prevention-with-Rust-and-Verus/),
  2026-11-09.
- curl, [vulnerability table](https://curl.se/docs/vuln.json), read on 2026-12-02 for the flaws affecting 8.22.0.
