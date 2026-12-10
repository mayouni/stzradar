# AI-written Lean proofs: DeepMind formalizes 3,559 papers of 2023, and Google's anneal verifies unsafe Rust

```json
{
  "id": "2026-12-10-formal-papers-and-anneal",
  "date": "2026-12-10",
  "title": "AI-written Lean proofs: DeepMind formalizes 3,559 papers of 2023, and Google's anneal verifies unsafe Rust",
  "kind": "paper",
  "summary": "Google DeepMind published formal-papers-2023, AI-generated Lean 4 formalizations of 3,559 mathematical and computer-science papers from 2023, on a shared library called PaperLib, under Apache 2.0. Every proof is checked by Lean's kernel with no unproved step, and well-known results that would need missing theory are stated as 'megatheorems', tagged axioms. The project states that it expects mistakes, since a definition or statement can diverge from the paper, and that its goal is reusable libraries, 'not to audit the mathematical literature'. Google's anneal, an alpha Apache project, is a Lean 4 verifier aimed at proving unsafe Rust free of undefined behaviour.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Two lessons for Softanza. DeepMind's megatheorems are the honest form of an assumption: an unproved statement, named and tagged, which everything depending on it inherits visibly, the same idea as Haro's 'checked when it runs' verdict. And anneal targets unsafe Rust, the part of Softanza's engine move to Rust that the compiler does not check.",
    "learner": "A formalization restates a mathematical text in a language a computer checks, such as Lean. A proof that passes the checker is correct for the statement as written, which may still differ from what the author meant."
  },
  "areas": ["softanza", "haro"],
  "domains": ["code", "learning"],
  "concerns": ["correctness"],
  "actions": [
    {"area": "haro", "do": "weigh DeepMind's megatheorem form for Haro's proof design: an unproved assumption written as a named, tagged statement, so every result that depends on it carries it visibly, beside the three verdicts proved, refuted and checked when it runs", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}},
    {"area": "softanza", "do": "Central, for the Rust desk: weigh Google's anneal to verify the unsafe Rust of the engine as it moves from Zig, once anneal leaves alpha", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "formal-papers-2023", "url": "https://github.com/google-deepmind/formal-papers-2023", "by": "Google DeepMind", "read": "2026-12-10"},
    {"title": "formal-papers (root repository and accuracy notes)", "url": "https://github.com/google-deepmind/formal-papers", "by": "Google DeepMind", "read": "2026-12-10"},
    {"title": "anneal", "url": "https://github.com/google/anneal", "by": "Google", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["formal-verification", "lean", "mathematics", "rust", "ai-proofs"]
}
```

## What happened

**DeepMind, formal-papers-2023.** AI-generated Lean 4 formalizations of 3,559 papers of 2023, in mathematics and
computer science, on a shared library called PaperLib, under Apache 2.0. Every proof passes Lean's kernel with no
unproved step. A well-known theorem whose proof would need theory the libraries lack is stated as a
**megatheorem**: a tagged declaration backed by an axiom, visible in everything that depends on it. The project's own
words: "we expect there to be mistakes", since definitions and statements "can still misstate, oversimplify,
specialize, or otherwise diverge" from the paper, and "our goal is to build reusable Lean libraries, not to audit the
mathematical literature". Posts presenting it as AI finding errors in published papers go beyond what it claims.

**Google, anneal.** A Lean 4 verifier for Rust, Apache 2.0, created 2026-11-24 and described as alpha quality, aimed
at proving unsafe Rust free of undefined behaviour.

## Why it matters to Softanza

Haro's proof design gives every verdict one of three values: proved, refuted, or checked when it runs. DeepMind's
megatheorems add a fourth honest form for what is assumed: an unproved statement, named and tagged, carried visibly
by every result that depends on it. And Softanza's engine is moving from Zig to Rust; the part of Rust its compiler
does not check, unsafe code, is exactly what anneal targets.

## What we do

- Send to Haro: weigh tagged, named assumptions beside the three verdicts of its proof design.
- Send to Central, for the Rust desk: weigh anneal for the engine's unsafe Rust once it leaves alpha.
- Look again by 2027-03-10.

## Sources

- Google DeepMind, [formal-papers-2023](https://github.com/google-deepmind/formal-papers-2023) and the
  [root repository](https://github.com/google-deepmind/formal-papers) with its accuracy notes, read on 2026-12-10.
- Google, [anneal](https://github.com/google/anneal), README.
