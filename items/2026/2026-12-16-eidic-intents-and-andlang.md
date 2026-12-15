# Eidic and andlang: a comment that states a rule is tied to the code it covers, and the build names it when that code changes

```json
{
  "id": "2026-12-16-eidic-intents-and-andlang",
  "date": "2026-12-16",
  "title": "Eidic and andlang: a comment that states a rule is tied to the code it covers, and the build names it when that code changes",
  "kind": "idea",
  "summary": "Keith Ballinger, formerly of GitHub and Google Cloud, announced Eidic on 2026-12-15, a systems language for code that agents write and review, which he will open-source and offers in early builds. Its compiler checks ownership with no garbage collector, proves contracts with Z3 and shows the input of each counterexample, translates a core subset to Lean, and gives agents diagnostics as text or JSON with fixes they can apply. Its intents tie a comment that states a rule, such as never calling a function while a lock is held, to a fingerprint of the code it covers: when that code changes, the build names the intent to review again. Ballinger reports that agents porting parts of widely used C libraries to Eidic found real bugs in the originals. The same day, the andlang language (github.com/acoliver/andlang, pre-alpha) opened an issue to add the same case to its protected intent, a hashed set of a package's contracts judged at the merge base, where a change cannot edit it; its lead accepted it as advice only, after its version 0.2.",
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
    }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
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
    "languages"
  ]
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

## Why it matters to Softanza

Radar read on 2026-12-03 the languages built for code agents write; Haro took from them a rewrite in every refusal
and proofs beside a package. Intents add one thing those did not: a rule written in plain words is tied to the code
it governs, and a change to that code brings it back to a reviewer. Softanza's sources carry such rules, in comments
and in the CLAUDE.md files its sessions read. A rule that names its code can be checked at each build.

## What we do

- Send to the Haro desk: weigh intents in `haro check`, advice kept apart from the proof design's verdicts, the scope
  andlang accepted.
- Read Eidic's intents and its ported libraries when its source opens.
- Look again by 2027-03-16.

## Sources

- Ballinger, Eidic announcement, LinkedIn post, 2026-12-15, read as pasted in full.
- acoliver, [andlang](https://github.com/acoliver/andlang), and [issue 223](https://github.com/acoliver/andlang/issues/223), 2026-12-15.
