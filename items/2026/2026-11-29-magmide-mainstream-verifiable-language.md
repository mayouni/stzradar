# Magmide: Blaine Hansen's plan for a mainstream verifiable language, revised in 2026 to SMT-checked refinement types on WebAssembly with Lean as the proof layer; the project is dormant and its repository holds notes and exploratory proofs

```json
{
  "id": "2026-11-29-magmide-mainstream-verifiable-language",
  "date": "2026-11-29",
  "title": "Magmide: Blaine Hansen's plan for a mainstream verifiable language, revised in 2026 to SMT-checked refinement types on WebAssembly with Lean as the proof layer; the project is dormant and its repository holds notes and exploratory proofs",
  "kind": "practice",
  "summary": "Blaine Hansen has worked on Magmide since 2020-08-21 (magmide/magmide, 869 stars, no licence file, last commit 2026-05-14 marking it dormant). Its README describes a split design: Logic, a dependently typed calculus of constructions like Coq's, where types are defined and proofs conducted, and Host, an imperative language that runs; Rust was to be Host, with Iris separation logic verifying imperative and unsafe code, and Coq bootstrapping the compiler. The repository holds notes, speculative writing and exploratory proofs in Rocq and Rust. In a post of 2026-06-21, updated 2026-11-27, Hansen argues that code written by models needs a mainstream verifiable language, and states what he would build now: WebAssembly through WasmGC, a Rust-like type system without a borrow checker, refinement types checked by an SMT solver and tracked effects first, Lean later as the proof layer, and Iris to verify the language's own implementation. He dropped his own proof assistant because Lean progressed fast. Neither post describes a working compiler or gives a measure.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Magmide is a design, not a tool: its repository is dormant and holds notes and exploratory proofs. Read its 2026 plan for the order it chose: automatic refinement checks in the compiler first, a proof assistant behind them later.",
    "maintainer": "Haro's ruled design for proof makes the same choices Hansen arrived at in 2026: a programming language with no proof assistant of its own, decidable checks given to a solver, and what a solver cannot settle exported to a prover that exists. His first targets, an index out of bounds and a division by zero, are run-time refusals Haro already names one by one.",
    "learner": "Formal verification proves a program correct instead of testing it on examples. Magmide's author wants a language where simple proofs, such as never dividing by zero, happen while compiling, the way type checks do today."
  },
  "areas": ["haro"],
  "domains": ["code"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "haro", "do": "read Magmide's 2026 plan beside Haro's ruled design for proof, which reaches the same order (solver-checked conditions first, an existing prover for the rest); and take the two properties it names first, an index within bounds and a divisor that is not zero, as the first run-time refusals that `haro check` proves unreachable or leaves as a check, counted on one real program", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "magmide/magmide", "url": "https://github.com/magmide/magmide", "by": "Blaine Hansen", "read": "2026-11-29"},
    {"title": "To save software engineering from LLMs, we need a mainstream verifiable language", "url": "https://blainehansen.me/post/mainstream-verifiable-language/", "by": "Blaine Hansen", "read": "2026-11-29"},
    {"title": "My path to Magmide", "url": "https://blainehansen.me/post/my-path-to-magmide/", "by": "Blaine Hansen", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["formal-verification", "programming-languages", "refinement-types", "smt", "lean", "rocq", "webassembly"]
}
```

## What happened

A LinkedIn post of November 28, 2026 presented Magmide, Blaine Hansen's language for making formal verification as
ordinary as static typing. Radar read the repository and the author's two posts on November 29.

- **The project.** Hansen opened magmide/magmide on August 21, 2020. It has 869 stars, two contributors and no
  licence file. Its README opens by calling Magmide dormant while he rethinks it, and describes the repository as
  notes, speculative writing and exploratory theorem proving, in Rocq and Rust. The last commit, of May 14, 2026,
  says the same.
- **The first design.** A split of Logic and Host. Logic is a dependently typed calculus of constructions, as in Coq,
  where types are defined and proofs conducted; Host is the imperative language that runs, Rust first. Iris, the
  separation logic used to verify Rust's type system and its unsafe code, sits at the centre, and Coq bootstraps a
  compiler meant to verify itself. The aim, in the README's words, is to be to Coq what Rust has been to C.
- **The 2026 plan.** A post of June 21, 2026, updated November 27, argues that code written by models makes a
  mainstream verifiable language necessary, and lists what Hansen would build now: compilation to WebAssembly through
  WasmGC; a type system like Rust's without the borrow checker; refinement types checked by an SMT solver and tracked
  effects first; Lean later as the proof layer; Iris to verify the language's own implementation. He gave up his own
  proof assistant because Lean has progressed so fast.
- **What is built.** Neither post describes a working compiler, and neither gives a measure.

## Why it matters to Softanza

Haro is a programming language that models write, and its ruled design for proof makes the choices Hansen reached in
2026: no proof assistant of its own, decidable conditions handed to a solver, and what a solver cannot settle exported
to a prover that exists, with its certificate recorded. Magmide's first targets, an index out of bounds and a division
by zero, are run-time refusals Haro already names one by one, so each can be proved unreachable or kept as a check.
Two readings of the same field reached the same order of work, and Haro is the one that runs.

## What we do

- Route to Haro: read Magmide's 2026 plan beside Haro's design for proof, and take its two first properties as the
  first run-time refusals `haro check` settles, counted on one real program.
- Look again by 2027-02-28.

## Sources

- Blaine Hansen, [magmide/magmide](https://github.com/magmide/magmide): README and commit history, read 2026-11-29
  through GitHub's API.
- Blaine Hansen, [To save software engineering from LLMs, we need a mainstream verifiable
  language](https://blainehansen.me/post/mainstream-verifiable-language/) and [My path to
  Magmide](https://blainehansen.me/post/my-path-to-magmide/), read 2026-11-29 through a summarising reader.
