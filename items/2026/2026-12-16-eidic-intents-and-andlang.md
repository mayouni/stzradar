# Eidic and andlang: a comment that states a rule is tied to the code it covers, and the build names it when that code changes

```json
{
  "id": "2026-12-16-eidic-intents-and-andlang",
  "date": "2026-12-16",
  "title": "Eidic and andlang: a comment that states a rule is tied to the code it covers, and the build names it when that code changes",
  "kind": "idea",
  "summary": "Keith Ballinger, formerly of GitHub and Google Cloud, announced Eidic on 2026-12-15, a systems language for code that agents write and review, which he will open-source and offers in early builds. Its compiler checks ownership with no garbage collector, proves contracts with Z3 and shows the input of each counterexample, translates a core subset to Lean, and gives agents diagnostics as text or JSON with fixes they can apply. Its intents tie a comment that states a rule, such as never calling a function while a lock is held, to a fingerprint of the code it covers: when that code changes, the build names the intent to review again. Ballinger reports that agents porting parts of widely used C libraries to Eidic found real bugs in the originals. The same day, the andlang language (github.com/acoliver/andlang, pre-alpha) opened an issue to add the same case to its protected intent, a hashed set of a package's contracts judged at the merge base, where a change cannot edit it; its lead accepted it as advice only, after its version 0.2. Eidic's launch article (2026-12-21) and its public documentation add the figures: a port of a parser of untrusted input found 13 bugs that years of fuzzing had missed; ports of nine C libraries found 78 confirmed defects, about half caught by the solver before any fuzzing; an Eidic sds library passes all 200 Redis test files behind sds's own C header; an Eidic WebP decoder beat libwebp on 8 of 9 workloads with every check left on, its Huffman table builder proved in Lean 4. Against proofs that only look strong, Eidic extracts Lean from the compiled source, tests every safety check against planted broken copies, counts and caps axioms in CI, and writes a proof card in plain English for each proved module.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "A comment that states a rule goes stale when the code under it changes and nothing tells the reviewer. A fingerprint of the covered code, checked at each build, turns that into a named item to review, without claiming the rule holds or fails.",
    "developer": "An intent is a comment with a scope: the build records what code it covers and reports the intent again when that code changes. It is advice for a reviewer, kept apart from what the prover proves."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "code",
    "agents"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "haro",
      "do": "weigh intents in haro check: a comment stating a rule names the functions it covers, the check records a fingerprint of their code, and a later change to that code reports the intent for review, as advice kept apart from the proof design's three verdicts; andlang's lead accepted the same scope, advice only, and Eidic extends it to Lean and TLA+ files referenced by the intent",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    },
    {
      "area": "haro",
      "do": "add to the proof design two of Eidic's guards against proofs that only look strong: count the assumptions a proof rests on (DeepMind's megatheorems, RADAR-FORMALPAPERS-01 a) and cap that count in the check, so it cannot rise unseen; and give each proved module a proof card that says in plain words what was proved",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-22",
        "routed": "2026-12-22"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "A language optimized for agents: introducing Eidic",
      "url": "https://blog.eidic.com/introducing-eidic/",
      "by": "Keith Ballinger",
      "read": "2026-12-22"
    },
    {
      "title": "Eidic docs: contracts and annotations",
      "url": "https://developer.eidic.com/contracts/",
      "by": "Impossible Computing",
      "read": "2026-12-22"
    },
    {
      "title": "Eidic docs: verify a component",
      "url": "https://developer.eidic.com/verification/",
      "by": "Impossible Computing",
      "read": "2026-12-22"
    },
    {
      "title": "andlang",
      "url": "https://github.com/acoliver/andlang",
      "by": "acoliver",
      "read": "2026-12-16"
    },
    {
      "title": "[RFC] Should informal design intents go stale when the code they cover changes?",
      "url": "https://github.com/acoliver/andlang/issues/223",
      "by": "acoliver",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "agent-written-code",
    "contracts",
    "z3",
    "lean",
    "intents",
    "languages",
    "formal-methods-theater",
    "mutation",
    "proof-cards"
  ],
  "updated": "2026-12-22"
}
```

## What happened

**Eidic.** Keith Ballinger, formerly vice president at Google Cloud and senior vice president of engineering at
GitHub, announced on 2026-12-15 a language he calls Eidic. He will open-source it and offers early builds to people
who write systems software or work with coding agents. He built it for code that agents write and review, where "it
compiles" says little. Its compiler, as he describes it:

- checks **ownership** at compile time, with moves and borrows written out so a diff shows them, and no garbage
  collector;
- proves **contracts** with the Z3 solver: an index always in bounds, an addition that cannot overflow, and the
  preconditions, postconditions and invariants the author writes; a counterexample comes with the input that breaks it;
- translates a **core subset to Lean**, so proofs are written about the code itself, with no separate model to keep
  in step;
- ships an **agent kit**: instructions for agents, diagnostics as text or JSON, and fixes an agent applies as given.

Its **intents** are the new part. A comment such as "never call this while holding the lock" becomes an intent tied
to a fingerprint of the code it covers. When that code changes, the build names the intent to review again. The
comment proves nothing, and it cannot go stale unseen. An intent can also point to a Lean or TLA+ file.

Ballinger reports that agents ported parts of several widely used C libraries to Eidic and found real bugs in the
originals, some found by the verifier before any test ran. The post names neither the libraries nor the bugs.

**andlang.** The same day, andlang, a pre-alpha systems language with a compiler written in itself, opened an issue
to add Eidic's case to its own **protected intent**: a hash of each package's contracts, requirements and protocols,
judged at the merge base, where the change under review cannot edit it. The issue keeps a stale intent apart from
what a solver or a proof says. Its lead's decision, the same day: kept for after version 0.2, as advice only.

## The launch, 2026-12-21

Ballinger's launch article, on Eidic's own blog, opens a private preview and gives the figures his first post left
out. Eidic is made by Impossible Computing, and its documentation is public at developer.eidic.com.

- **How it proves.** `@pre`, `@post` and `@invariant` are part of the syntax. With `--verify`, the compiler turns
  them, and every implicit safety check (integer overflow, division by zero, an index out of bounds), into proof
  obligations for Z3. The build fails on the first one that does not hold, with the obligation and a counterexample.
  No model is called during verification. Its example is the binary-search midpoint `(lo + hi) / 2`, which overflows
  when both bounds are large: Z3 rejects it at once, and `lo + (hi - lo) / 2` passes.
- **What the ports found.** A port of a widely used parser of untrusted input found 13 bugs that years of fuzzing had
  missed. Ports of nine widely used C libraries found 78 confirmed defects, one of them an out-of-bounds heap write,
  about half caught by the solver before any fuzzing ran.
- **Drop-in replacements.** An Eidic sds (Redis's string library) sits behind sds's own C header, gives byte-identical
  output on the upstream tests, and Redis 8.12.2 linked against it passes all 200 of its test files. A port of
  linenoise passes its 102 upstream tests and links into redis-cli.
- **Speed.** An Eidic WebP decoder beat the libwebp shipped in the Ladybird browser on 8 of 9 workloads with every
  bounds and overflow check left on; its Huffman table builder, the code behind libwebp's 2023 CVE, is proved correct
  in Lean 4. Against Go's net/http, Eidic matched or beat throughput at 5 of 6 load points, with p99 latency 0.12 to
  0.40 times Go's.
- **Against proofs that only look strong.** The article answers Hillel Wayne's warning about "formal methods
  theater" with four guards: Lean is extracted mechanically from the source that is compiled, never translated by
  hand; every safety check is tested against deliberately broken copies of the code (`eidic prove --mutate` is being
  built into the toolchain); axioms are counted and capped in CI; and each proved module gets a proof card in plain
  English. The verification report counts intents too, for example "1 intents, 0 stale".
- **Where it is used.** Parsers, storage and network internals, financial logic, cryptography, and a microkernel for
  running agents in high-security settings, its core properties proved in Lean and TLA+.

## Why it matters to Softanza

Radar read on 2026-12-03 the languages built for code agents write; Haro took from them a rewrite in every refusal
and proofs beside a package. Intents add one thing those did not: a rule written in plain words is tied to the code
it governs, and a change to that code brings it back to a reviewer. Softanza's sources carry such rules, in comments
and in the CLAUDE.md files its sessions read. A rule that names its code can be checked at each build.

## What we do

- Send to the Haro desk: weigh intents in `haro check`, advice kept apart from the proof design's verdicts, the scope
  andlang accepted.
- Send to the Haro desk, after the launch: a cap on the count of assumptions a proof rests on, and a proof card in
  plain words for each proved module.
- Look again by 2027-03-16.

## Sources

- Keith Ballinger, [A language optimized for agents: introducing Eidic](https://blog.eidic.com/introducing-eidic/),
  2026-12-21, read 2026-12-22.
- Impossible Computing, Eidic docs: [contracts and annotations](https://developer.eidic.com/contracts/) and
  [verify a component](https://developer.eidic.com/verification/), read 2026-12-22.
- Ballinger, Eidic announcement, LinkedIn post, 2026-12-15, read as pasted in full.
- acoliver, [andlang](https://github.com/acoliver/andlang), and [issue 223](https://github.com/acoliver/andlang/issues/223), 2026-12-15.

## Corrections

- 2026-12-22: the entry was first written from the LinkedIn post alone, which named neither the libraries nor the
  bugs. It now reads Eidic's launch article, which names three of the ported libraries and gives the counts, and its
  documentation; its confidence is "read".
