# Rattle: a Rust-like language whose programs are proved correct down to the bytes the processor runs

```json
{
  "id": "2026-12-19-rattle-verified-rust-like-language",
  "date": "2026-12-19",
  "title": "Rattle: a Rust-like language whose programs are proved correct down to the bytes the processor runs",
  "kind": "release",
  "summary": "Anthropic published Rattle on 2026-12-17 (Apache 2.0) as a research preview: a Rust-like, dependently typed language in which each function carries `requires` and `ensures` contracts, lifted into proof obligations over the compiler's intermediate form (MIR) and checked by AnTT, a new proof assistant shipped with it. The compiler's backends are themselves proved to preserve each program's meaning down to an x86-64 Linux executable, against a formal model of the x86 processor and of Linux that boots Linux on four processors and runs GCC, Python, nginx and Doom. Its demonstrations include a verified compiler whose theorem is one line, a verified zlib whose decompression runs about 1.5 times as fast as libdeflate in a first benchmark, a ray tracer proved from the physics down to floating point, and nearly all of Lean's Mathlib translated into AnTT. Its threat model lists what is trusted (the AnTT kernel, the front end, the machine model, the build) and its known holes. It is written to be worked on with AI models, with two Agent Skills included.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer",
    "learner"
  ],
  "notice": {
    "maintainer": "Haro aims at programs written by agents and proved (HARO-PROOF-01), and Testoor's evidence ladder has formal proof as its top rung. Rattle is a complete worked case of that top rung: contracts in the code, proofs checked by a small kernel, and a page that names every trusted part.",
    "developer": "A function whose caller must prove `index < length` needs no bounds check, and the proof costs nothing at run time. The rest of what Rattle guarantees is bounded by its threat model: no undefined behaviour and the contract of main, assuming the trusted base and the machine model are right.",
    "learner": "A proof of a program says nothing beyond its trusted base. Rattle lists that base by name, and that list is the first thing to read about any verified system."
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
      "do": "read Rattle as the reference for HARO-PROOF-01: how requires and ensures contracts become proof obligations over an intermediate form, how its threat model names the trusted base and the known holes, and how its two Agent Skills guide a model through proofs; take what Haro can use, with no change to Haro's own syntax",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "anthropics/rattle",
      "url": "https://github.com/anthropics/rattle",
      "by": "Anthropic",
      "read": "2026-12-19"
    },
    {
      "title": "Rattle threat model",
      "url": "https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md",
      "by": "Anthropic",
      "read": "2026-12-19"
    },
    {
      "title": "A verified zlib in Rattle",
      "url": "https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md",
      "by": "Anthropic",
      "read": "2026-12-19"
    }
  ],
  "review_by": "2027-03-19",
  "tags": [
    "formal-verification",
    "programming-languages",
    "proof-assistant",
    "verified-compiler",
    "x86-model",
    "agents"
  ]
}
```

## What it is

**Rattle** is a programming language published by Anthropic on GitHub on 2026-12-17, under Apache 2.0, as a research
preview that is published as is and takes no outside contributions. Its syntax, type system and standard library
follow Rust's. What it adds is **proof**: each function can carry contracts, `requires` for what a caller must
guarantee and `ensures` for what the function promises, and the build checks that the code meets them.

```rattle
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
```

Here the accessor skips the bounds check at run time, because every caller proves that its index is in bounds.

The repository holds three parts:

| part | what it is |
|---|---|
| `rattle/` | the language: compiler, program logic, standard library, examples |
| `antt/` | **AnTT**, a new proof assistant (a cubical dependent type theory) in which contracts and proofs are written |
| `x86-model/` | a formal model of x86 processors and of Linux processes, in Lean and in AnTT |

Contracts become proof obligations over the compiler's intermediate form, **MIR**, whose meaning is defined formally.
The backends that turn MIR into an x86-64 Linux executable are themselves proved to keep each program's meaning, so a
proof reaches the bytes the processor runs. The x86 model is complete enough to boot Linux on four processors and to
run GCC, Python, Java with its compiler, nginx and Doom.

## What it shows

- **A verified compiler** for a small expression language, whose theorem is one line: when Linux runs the bytes it
  emits, they print what the interpreter returns.
- **A verified zlib**: three implementations, one of them with AVX-512 assembly that is also proved, meet one
  specification of about 500 lines; its decompression runs about 1.5 times as fast as libdeflate in a first benchmark.
- **A verified ray tracer**, proved from the physics over real numbers down to floating point, SIMD and threads.
- **Nearly all of Lean's Mathlib** translated into AnTT, over 230,000 theorems, and a Lean proof of the Generalized
  Riemann Hypothesis checked after translation (a proof awaiting review by peers, as the README says).

Two Agent Skills come with it, one for Rattle and one for AnTT, so that an AI model can write programs and proofs. Its
authors write that formal verification is "a critical technology" once language models write most code.

## What it guarantees, and on what

Its **threat model** is a short page that every verified system should have. A verified executable is free of undefined
behaviour for any input or thread schedule and meets the contract of `main`, **assuming** a correct trusted base:
the AnTT kernel and elaborator, the front end that turns source into MIR, the definitions of MIR and of the program
logic, the x86 and Linux models (tested against real systems, not proved to match them), the driver and the build.
It names its known holes: stale proof caches that once accepted false statements, contracts that say less than they
seem, a front end that can miscompile some programs. Rattle and AnTT are research artifacts for experiments, and the
repository says to keep them away from production.

## Why it matters to Softanza

Haro is meant to be written by agents and read by people, with proofs on its road (HARO-PROOF-01); Testoor's evidence
ladder puts formal proof at its top rung. Rattle is a complete worked case of that rung, with three parts Softanza can
read without adopting the language: contracts written beside the code they bind, obligations stated over one
intermediate form, and a threat model that names every trusted part. The Alien entry of 2026-12-17 and the Eidic
entry of 2026-12-16 point the same way: languages for agents now ship their proofs with them.

## What we do

- Send to the Haro desk: read Rattle as the reference for HARO-PROOF-01, its contracts, its obligations over MIR, its
  threat model and its two skills, with no change to Haro's own syntax.
- Look again by 2027-03-19.

## Sources

- Anthropic, [Rattle](https://github.com/anthropics/rattle), README, read 2026-12-19.
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) and
  [the verified zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md).
