# Magmide: Blaine Hansen's plan for a widely used programming language whose programs can be proved correct, revised in 2026 to conditions on types checked by an automatic solver, compiled to WebAssembly, with Lean for the harder proofs; the project is paused and its repository holds notes and exploratory proofs

```json
{
  "id": "2026-11-29-magmide-mainstream-verifiable-language",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "Magmide: Blaine Hansen's plan for a widely used programming language whose programs can be proved correct, revised in 2026 to conditions on types checked by an automatic solver, compiled to WebAssembly, with Lean for the harder proofs; the project is paused and its repository holds notes and exploratory proofs",
  "kind": "practice",
  "summary": "Blaine Hansen has worked on Magmide since 2020-08-21 (magmide/magmide on GitHub, 869 stars, no licence file, last commit 2026-05-14 marking it dormant, that is, paused). Magmide aims to make formal verification, proving with logic that a program is correct, as ordinary as type checking. Its README describes a design in two parts: Logic, a language of proofs of the kind used by the proof assistant Coq, where types are defined and proofs carried out, and Host, an ordinary language that runs; Rust was to be Host, with Iris, a logic for reasoning about programs that change memory, verifying that code, and Coq used to build the first compiler. The repository holds notes, speculative writing and exploratory proofs in Rocq (Coq's current name) and Rust. In a post of 2026-06-21, updated 2026-11-27, Hansen argues that code written by AI models needs a widely used language whose programs can be proved correct, and states what he would build now: compilation to WebAssembly, a portable format of programs, through WasmGC; a type system like Rust's without its borrow checker; first, refinement types (types with a condition attached, such as a number greater than zero) checked by an SMT solver, a program that decides such conditions automatically, and tracked effects; later, the proof assistant Lean for the harder proofs; and Iris to verify the language's own implementation. He dropped his own proof assistant because Lean progressed fast. Neither post describes a working compiler or gives a measure.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Magmide is a design, not a tool: its repository is paused and holds notes and exploratory proofs. Read its 2026 plan for the order it chose: automatic checks of conditions on types inside the compiler first, a proof assistant (a program that checks proofs step by step) behind them later.",
    "maintainer": "The design for proof ruled for Haro, Softanza's programming language, makes the same choices Hansen arrived at in 2026: a programming language with no proof assistant of its own, conditions that can be decided automatically given to a solver, and what a solver cannot settle sent to an existing prover. His first targets, an index out of bounds and a division by zero, are errors that Haro already refuses one by one when a program runs.",
    "learner": "Formal verification proves a program correct instead of testing it on examples. Magmide's author wants a language where simple proofs, such as never dividing by zero, happen while compiling, the way type checks do today."
  },
  "areas": ["haro"],
  "domains": ["code"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "haro", "do": "read Magmide's 2026 plan beside Haro's ruled design for proof, which reaches the same order (conditions checked by a solver first, an existing prover for the rest); and take the two properties it names first, an index within bounds and a divisor that is not zero, as the first errors refused at run time that `haro check`, Haro's command that checks a file without running it, proves can never happen or keeps as a check, counted on one real program", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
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
ordinary as static typing. Formal verification proves with logic that a program is correct for every input, where a
test only tries some inputs. Static typing is the check, made by many languages while a program is compiled, that each
value is of the right kind (a number, a text). Radar read the repository and the author's two posts on November 29.

- **The project.** Hansen opened magmide/magmide on GitHub on August 21, 2020. It has 869 stars (marks of interest
  from GitHub users), two contributors and no licence file. Its README, the description at the top of the repository,
  opens by calling Magmide dormant, paused while he rethinks it, and describes the repository as notes, speculative
  writing and exploratory theorem proving, in Rocq and Rust. The last commit, of May 14, 2026, says the same.
- **The first design.** Two parts, Logic and Host. Logic is a language of proofs, a dependently typed calculus of
  constructions as in Coq: in it, types can depend on values, and proofs are written as programs. Coq is a proof
  assistant, a program that checks proofs step by step, now named Rocq. Host is the ordinary language that runs, Rust
  first. Iris, a separation logic (a logic for reasoning about programs that change memory) used to verify Rust's type
  system and its unsafe code, sits at the centre, and Coq builds the first compiler, which is then meant to verify
  itself. The aim, in the README's words, is to be to Coq what Rust has been to C.
- **The 2026 plan.** A post of June 21, 2026, updated November 27, argues that code written by AI models makes a
  widely used verifiable language necessary, and lists what Hansen would build now:
  - compilation to WebAssembly, a portable format of programs that browsers and other systems run, through WasmGC, its
    extension for languages that free memory automatically;
  - a type system like Rust's without the borrow checker, the part of Rust's compiler that tracks who may change a
    value;
  - first, refinement types checked by an SMT solver, and tracked effects. A refinement type is a type with a condition
    attached, such as "an integer greater than zero". An SMT solver is a program that decides automatically whether
    such conditions always hold. Tracked effects record in a function's type what it may do besides compute, such as
    write a file;
  - later, Lean, a proof assistant, for the proofs a solver cannot settle;
  - Iris to verify the language's own implementation.

  He gave up his own proof assistant because Lean has progressed so fast.
- **What is built.** Neither post describes a working compiler, and neither gives a measure.

## Why it matters to Softanza

Haro, Softanza's programming language, is a language that AI models write. Its design for proof, ruled by the
project's author, makes the choices Hansen reached in 2026: no proof assistant of its own, conditions that can be
decided automatically handed to a solver, and what a solver cannot settle sent to an existing prover, with the
prover's certificate recorded. Magmide's first targets, an index out of bounds and a division by zero, are errors that
Haro already refuses one by one when a program runs, so each can be proved impossible or kept as a check. Two plans
for proof in programming languages reached the same order of work, and Haro is the one that runs.

## What we do

- Send to Haro: read Magmide's 2026 plan beside Haro's design for proof, and take its two first properties as the
  first run-time errors that `haro check`, Haro's command that checks a file without running it, settles, counted on
  one real program.
- Look again by 2027-02-28.

## Sources

- Blaine Hansen, [magmide/magmide](https://github.com/magmide/magmide): README and commit history, read 2026-11-29
  through GitHub's API.
- Blaine Hansen, [To save software engineering from LLMs, we need a mainstream verifiable
  language](https://blainehansen.me/post/mainstream-verifiable-language/) and [My path to
  Magmide](https://blainehansen.me/post/my-path-to-magmide/), read 2026-11-29 through a summarising reader.
