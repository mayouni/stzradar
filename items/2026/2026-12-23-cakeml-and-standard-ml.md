# CakeML and Standard ML: a language with a written definition, and a compiler proved correct that compiled itself

```json
{
  "id": "2026-12-23-cakeml-and-standard-ml",
  "date": "2026-12-23",
  "title": "CakeML and Standard ML: a language with a written definition, and a compiler proved correct that compiled itself",
  "kind": "practice",
  "summary": "Standard ML is a programming language whose meaning was published as a formal definition in 1990 and revised in 1997; the SML Family site keeps both editions, the papers that list their mistakes, and HaMLet, an interpreter written as a direct translation of the definition. CakeML (BSD 3-Clause, version v3757 of 2026-12-10) takes a large part of that language and gives it a semantics in the HOL logic, with a parser, a type inferencer and a compiler proved correct against it, down to machine code for six kinds of processor. The compiler has compiled itself inside the logic, so the resulting program is proved to implement the compiler. Its founding paper received the Most Influential POPL Paper Award in 2024. Tools built on it include Candle, a verified version of the HOL Light prover, and cake_lpr and cake_lsr (updated 2026-12-15), which check the proofs that SAT solvers write. For Haro, the lessons are to write the meaning of its condition language once, before the encoder that depends on it, and to let a verified checker re-check a solver's answer.",
  "stance": "learn",
  "relevance": "medium",
  "level": "action",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Haro's proof design needs one meaning of the condition language, used by the encoder and by the VM. Standard ML shows the form: a short written definition that others can test, correct and turn directly into an interpreter.",
    "developer": "A solver that says a formula can never be satisfied can also write out why. A small separate program checks that text; cake_lsr is such a program, proved correct down to its machine code."
  },
  "areas": [
    "haro"
  ],
  "domains": [
    "code"
  ],
  "concerns": [
    "trust",
    "correctness"
  ],
  "actions": [
    {
      "area": "haro",
      "do": "in the proof design: (d) write the meaning of the provable part of the condition language once, as numbered clauses, before the encoder is built, and let the encoder, the enumerator and their fixtures cite the clause each one implements; (e) weigh cake_lsr as the independent checker of an obligation that reduces to true-or-false variables, with a SAT solver that writes its proof in the LRAT form, after confirming that it builds on Windows",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-23",
        "routed": "2026-12-23"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "CakeML",
      "url": "https://cakeml.org/",
      "by": "CakeML project",
      "read": "2026-12-23"
    },
    {
      "title": "CakeML/cakeml (releases, licence)",
      "url": "https://github.com/CakeML/cakeml",
      "by": "CakeML project",
      "read": "2026-12-23"
    },
    {
      "title": "Standard ML Family GitHub Project",
      "url": "https://smlfamily.github.io/",
      "by": "SMLFamily",
      "read": "2026-12-23"
    },
    {
      "title": "tanyongkiam/cake_lpr (README, licence)",
      "url": "https://github.com/tanyongkiam/cake_lpr",
      "by": "Heule, Myreen and Tan",
      "read": "2026-12-23"
    }
  ],
  "review_by": "2027-03-23",
  "tags": [
    "cakeml",
    "standard-ml",
    "compilers",
    "formal-verification",
    "language-definition",
    "sat",
    "hol"
  ]
}
```

## What happened

These are two long-standing projects, read together because Adam Chlipala's article on proof checkers, read the same
day, points to them.

**Standard ML: the definition comes first.** Robin Milner, Mads Tofte and Robert Harper published the language's
meaning as a formal definition in 1990; a revision with David MacQueen followed in 1997. The SML Family site keeps
both, and what a written definition made possible:

- **others could correct it**: papers by Stefan Kahrs and Andreas Rossberg list its mistakes and ambiguities;
- **an interpreter came straight from it**: HaMLet is a direct translation of the definition;
- **its safety was proved by machine**: Karl Crary and Robert Harper verified the type safety of a formal
  interpretation of the language;
- **about a dozen implementations** share one reference, among them SML/NJ, MLton, Poly/ML and MLKit.

**CakeML: the compiler is proved.** CakeML is a functional language based on a large part of Standard ML. Its meaning
is written in HOL, a logic checked by machine, and each part of the compiler is proved against it.

| part | what is proved |
|---|---|
| parser | it finds a correct reading of a program whenever the grammar allows one |
| type inferencer | if a program can be typed, it finds the most general type |
| compiler to machine code, six targets | the machine code behaves as the source program does |
| the compiler run on itself, inside the logic | the resulting program implements the compiler |

It is free software under the BSD 3-Clause licence; version v3757 came out on 2026-12-10. Its founding paper, of 2014,
received the Most Influential POPL Paper Award in January 2024.

**What is built with it.** Candle, a verified version of the HOL Light prover; Pancake, a verified compiler for a
systems language; PureCake, for a lazy functional one; and checkers for the proofs that SAT solvers write. A SAT solver
decides whether a formula over true-or-false variables can be satisfied. When it answers no, it can write out a proof,
and `cake_lpr` or its faster successor `cake_lsr` (updated 2026-12-15) checks that proof. They ship as assembly source
for x64 and ARMv8 processors.

## Why it matters to Softanza

Haro's proof design has two judges that must read a clause the same way: the encoder, which turns it into a question
for a solver, and the VM, which runs it. A single written meaning, in numbered clauses, gives both the same reference,
and gives a reader one short text to correct, as Kahrs and Rossberg did for Standard ML. It covers the condition
language only, which is small and closed by design.

The design also asks that a solver's proof be re-checked by an independent program. For obligations that come down to
true-or-false variables, cake_lsr is a candidate whose own correctness is proved.

## What we do

- Send to the Haro desk: write the meaning of the provable part once, before the encoder; weigh cake_lsr as the checker
  of a SAT solver's proof, its build on Windows to be confirmed first.
- Look again by 2027-03-23.

## Sources

- CakeML project, [cakeml.org](https://cakeml.org/) and [CakeML/cakeml](https://github.com/CakeML/cakeml), read
  2026-12-23.
- SMLFamily, [Standard ML Family GitHub Project](https://smlfamily.github.io/), read 2026-12-23.
- Marijn Heule, Magnus Myreen and Yong Kiam Tan, [cake_lpr and cake_lsr](https://github.com/tanyongkiam/cake_lpr),
  read 2026-12-23.
