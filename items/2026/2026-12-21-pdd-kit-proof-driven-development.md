# PDD Kit: coding agents write a specification with the user, test it, prove the code against it, and keep the proof in the build

```json
{
  "id": "2026-12-21-pdd-kit-proof-driven-development",
  "date": "2026-12-21",
  "title": "PDD Kit: coding agents write a specification with the user, test it, prove the code against it, and keep the proof in the build",
  "kind": "release",
  "summary": "Microsoft Research and GitHub Next published the Proof-Driven Development Kit (PDD Kit), MIT licence, at release 0.0.14 on 2026-12-20. It gives a coding agent (Claude Code, Codex, Copilot, Gemini and others) the skills and tools to verify code formally. The agent asks the user plain questions about intent, writes the specification (spec) in the proof language that matches the code, and tests the spec itself: that it is neither too strict nor too loose and agrees with the existing tests. Two reviewer agents check the spec before the user approves it; two adversary agents look for counterexamples during the proof, and a spec that turns out wrong is revised for the user's approval, never weakened. The proof runs on the code in place: Lean, Verus for Rust, LemmaScript for TypeScript, Pulse for C and C#, and TLA+ models for protocols. It lists the external functions the proof relies on (the trusted code base), suggests specs for them and tests them. The proof check goes into the build and CI, and a report labels each property Proven, Tested, Trusted or Not applicable.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "PDD Kit puts the person's only job in the spec and gives three checks on it: tested against examples to be neither too strict nor too loose, reviewed by two agents, attacked by two adversaries, and never weakened without the person's approval. Haro's proof work and Testoor's ladder can take all three.",
    "developer": "A proof covers only what the spec says. In PDD Kit's own example, tests at $49.99 and $50.01 passed while $50 was charged shipping, and a correct shipping function was still fed the total before the coupon: both were found by checking the spec, not the code."
  },
  "areas": ["haro", "testoor"],
  "domains": ["code", "agents"],
  "concerns": ["correctness", "trust"],
  "actions": [
    { "area": "haro", "do": "take PDD Kit's spec checks into HARO-PROOF-01: test each contract against example inputs so that it is neither too strict nor too loose and agrees with the existing tests, have the contract reviewed before a proof starts, and let a failed proof revise the contract only with the person's approval, never weaken it", "state": "routed", "dates": { "proposed": "2026-12-21", "routed": "2026-12-21" } },
    { "area": "testoor", "do": "add PDD Kit's four labels to Testoor's report (Proven, Tested, Trusted, Not applicable), and for each Trusted item, an external function a proof relies on, record its assumed behaviour and run tests that check it", "state": "routed", "dates": { "proposed": "2026-12-21", "routed": "2026-12-21" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "githubnext/pdd-kit (README)", "url": "https://github.com/githubnext/pdd-kit", "by": "Microsoft Research and GitHub Next", "read": "2026-12-21" }
  ],
  "review_by": "2027-03-21",
  "tags": ["formal-verification", "agents", "lean", "verus", "lemmascript", "pulse", "tla-plus", "github-next", "microsoft-research"]
}
```

## What happened

Microsoft Research and GitHub Next published the Proof-Driven Development Kit (PDD Kit), an open-source research
prototype under the MIT licence. Its latest stable release, 0.0.14, is dated 2026-12-20. It installs into a coding
agent (Claude Code, Codex, Copilot, Gemini, Kiro, opencode and others) on macOS, Linux or Windows.

Formal verification proves that code satisfies a set of logical rules, the specification or spec, for every valid
input, where tests check only examples. PDD Kit says the person's only job is to make the spec right, and helps with
it:

- The agent finds the functions that need a spec, usually a small part of the code, reads the code, tests and
  documentation, and asks plain questions about intent ("A $10 coupon brings a $50 order to $40. Should shipping still
  be free?").
- It writes the spec in the proof language of the code: **Lean**; **Verus** for Rust; **LemmaScript** for TypeScript;
  **Pulse** for C and C#. Protocols and state machines get a **TLA+** model, compared with the code through tests.
- It **tests the spec**: neither too strict nor too loose, and in agreement with the existing tests. Two reviewer
  agents must both approve it before the person does.
- During the proof, **two adversary agents** look for counterexamples. A broken proof or code is repaired; a broken
  spec is revised for the person's approval and never weakened.
- It names the **trusted code base**, the external functions the proof relies on without proving them, suggests a spec
  for each and tests their actual behaviour against it.
- It adds the proof check to the **build and CI**, so a later change that breaks a rule fails the merge.

Its report labels each property **Proven** (for every input the spec covers), **Tested** (for given examples),
**Trusted** (an assumption the proof does not check) or **Not applicable** (outside the spec). PDD Kit is built and
verified with PDD Kit.

## Why it matters to Softanza

Haro aims at programs that agents write and that are proved (HARO-PROOF-01), and Radar has sent it Rattle as the
reference for contracts and proof obligations (2026-12-19). PDD Kit adds what comes before the proof: the checks on
the spec itself. A proof of a wrong spec is a confident wrong answer, and PDD Kit's three checks (examples, two
reviewers, two adversaries, with the person approving any change) are the guard against it.

Testoor ranks evidence on a ladder whose top rung is proof. PDD Kit's four labels say the same thing in a report a
person reads, and its "Trusted" label, with tests for each assumption, names exactly what a proof stands on.

## What we do

- Propose to Haro the spec checks for HARO-PROOF-01.
- Propose to Testoor the four labels and tests for each trusted assumption.
- Look again by 2027-03-21.

## Sources

- Microsoft Research and GitHub Next, [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) (MIT, main at
  6f0c5da20ac9, release 0.0.14), README read 2026-12-21.
- First seen in a LinkedIn post by Fernanda Graciolli, 2026-12-18, on LemmaScript's place in it.
