# Verus: contracts on Rust functions, proved by the Z3 solver for every input, now that Softanza's engine is moving to Rust

```json
{
  "id": "2026-12-22-verus-verified-rust",
  "date": "2026-12-22",
  "title": "Verus: contracts on Rust functions, proved by the Z3 solver for every input, now that Softanza's engine is moving to Rust",
  "kind": "release",
  "summary": "Verus, from the verus-lang project (MIT, started in 2021, about 4,400 GitHub stars), verifies Rust code: a function carries a specification, what holds when it is called and what holds when it returns, and Verus proves with an SMT solver, Z3, that the code meets it on every possible execution, with no check added at run time. It covers a subset of Rust, can also check code that handles raw pointers, has a guide for concurrent code, a browser playground and a formatter, and ships weekly releases for Windows, macOS and Linux (latest 0.2026.12.20, 2026-12-21; the Windows x86 build is 29.8 MB), each pinned to its own Rust toolchain (1.100.1). It is the tool Microsoft Edge used to reject three historical Brotli bugs and accept their fixes (Radar, 2026-12-02), and one of the five proof languages of PDD Kit (Radar, 2026-12-21). Softanza's engine is moving from Zig to Rust, with two of its switch waves passed, so a Verus contract can now sit beside the code it proves.",
  "stance": "learn",
  "relevance": "high",
  "level": "action",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "The engine's move to Rust makes Verus usable on the engine's own code. Start with a verification twin of one length calculation in a reader of outside data, proved by Verus, as Edge did for Brotli; Google's anneal, already weighed for the unsafe parts, stays the choice for undefined behaviour once it leaves alpha.",
    "developer": "A Verus contract is written beside the Rust function: `requires` says what the caller guarantees, `ensures` what the function guarantees back, and Verus refuses the build of the proof until every path meets it."
  },
  "areas": ["softanza"],
  "domains": ["code", "security"],
  "concerns": ["correctness", "trust"],
  "actions": [
    { "area": "softanza", "do": "Central, for the Rust desk: once the engine group that reads outside data has switched to Rust, prove one of its length calculations with Verus in a verification twin (a small crate holding a copy of that one calculation and its contract, built with Verus's own pinned toolchain), showing Verus rejecting the unchecked form and accepting the guarded one; keep anneal (RADAR-FORMALPAPERS-01 b) for the unsafe parts", "state": "routed", "dates": { "proposed": "2026-12-22", "routed": "2026-12-22" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "verus-lang/verus (README)", "url": "https://github.com/verus-lang/verus", "by": "verus-lang", "read": "2026-12-22" },
    { "title": "Verus installation instructions", "url": "https://github.com/verus-lang/verus/blob/main/INSTALL.md", "by": "verus-lang", "read": "2026-12-22" },
    { "title": "Release 0.2026.12.20.7c69201", "url": "https://github.com/verus-lang/verus/releases/tag/release/0.2026.12.20.7c69201", "by": "verus-lang", "read": "2026-12-22" }
  ],
  "review_by": "2027-03-22",
  "tags": ["verus", "rust", "formal-verification", "z3", "smt", "specification"]
}
```

## What happened

Verus is a tool that proves Rust code correct. The developer writes a specification beside each function: a
`requires` clause, what is true when the function is called, and an `ensures` clause, what is true when it returns.
Verus then proves, with the Z3 solver, that the code meets the specification on every possible execution. Nothing is
added to the program at run time; the proof is done before it runs.

- **What it covers.** A subset of Rust, which the project is widening. It can also check code that the ordinary Rust
  type system cannot, such as code that handles raw pointers, and it has a guide for proving concurrent code.
- **How to try it.** A playground in the browser, a VS Code setup, a formatter (verusfmt), a tutorial, the
  documentation of its standard library (vstd), and a list of papers and projects that use it.
- **How it ships.** Weekly releases for Windows, macOS and Linux, the latest on 2026-12-21; the Windows x86 build is
  29.8 MB. Each release pins its own Rust toolchain, 1.100.1 today, and brings its own Z3.
- **Licence.** MIT.

Radar has read Verus twice already: Microsoft Edge used it to reject three historical Brotli bugs and accept their
fixes (2026-12-02), and PDD Kit uses it as its proof language for Rust (2026-12-21).

## Why it matters to Softanza

On 2026-12-02 Radar proposed proving one length calculation of the engine with Z3, as Edge did with Verus, and the
engine was then Zig. Since then the engine has been ported to Rust, and two of its switch waves have passed. Verus
can now prove a calculation in the engine's own language, with the same Z3 the engine already vendors. Verus proves
that the safe code meets its contract; anneal, which Radar proposed on 2026-12-10, aims at undefined behaviour in
unsafe Rust. The two cover different parts of the engine.

## What we do

- Proposed to Central, for the Rust desk: once the engine group that reads outside data has switched to Rust, prove
  one of its length calculations with Verus in a small twin crate, showing the unchecked form rejected and the guarded
  one accepted.
- Look again by 2027-03-22.

## Sources

- verus-lang, [verus-lang/verus](https://github.com/verus-lang/verus), read 2026-12-22.
- verus-lang, [installation instructions](https://github.com/verus-lang/verus/blob/main/INSTALL.md), read 2026-12-22.
- verus-lang, [release 0.2026.12.20.7c69201](https://github.com/verus-lang/verus/releases/tag/release/0.2026.12.20.7c69201),
  read 2026-12-22.
