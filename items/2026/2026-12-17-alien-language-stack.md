# Alien: one S-expression language for systems, web, mobile, databases and machine learning, with proofs extracted to Lean

```json
{
  "id": "2026-12-17-alien-language-stack",
  "date": "2026-12-17",
  "title": "Alien: one S-expression language for systems, web, mobile, databases and machine learning, with proofs extracted to Lean",
  "kind": "release",
  "summary": "Yariv Sadan opened Alien (MIT or Apache 2.0, created on GitHub 2026-12-02) as a language and a whole software stack written in it, compiler included. Alien source is S-expressions (`.aln` files), compiled without libc through its own intermediate form to ten targets (x86-64, AArch64, wasm32). From pure code the compiler extracts Lean 4 contracts, and the repository adds hand-written Lean models of protocols and state machines, kept at zero unproved steps. For human review, any source file can be rendered in nine familiar syntaxes. Around the language sit a standard library, an ML stack, a web stack, a database, a column warehouse, a mobile UI engine, a game kit, an operating system and a browser. Its README claims each part beats a common baseline, for example compiles 19 times faster than C and 1.21 to 1.32 times GCC's speed on 11 of 14 benchmarks; these are its author's measurements. On 2026-12-21 its author published a comparison with Anthropic's Rattle on 63 measures: Alien leads on 39, ties on 2 and trails on 22, each trailing row shown with its cause. The project also credits Rattle by name for ten ideas.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Alien makes the bets Haro makes, from the other side: a language meant for agents to write, with proofs drawn from the code. Two of its mechanisms are worth reading for Haro: Lean contracts extracted by the compiler from pure code, and one source shown to reviewers in the syntax they read best.",
    "developer": "A language can keep one internal form, here S-expressions, and still meet each reader in the syntax that reader knows: Alien renders the same file in nine syntaxes. The claim that each of nine products beats its baseline rests on the author's own benchmarks."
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
    "clarity"
  ],
  "actions": [
    {
      "area": "haro",
      "do": "read how Alien extracts Lean 4 contracts from pure code (alien --verify, alien-lean) and how it renders one source in nine syntaxes for review, against HARO-PROOF-01 and Haro's readers; take what Haro can use, with no change to Haro's own syntax",
      "state": "done",
      "dates": {
        "proposed": "2026-12-17",
        "routed": "2026-12-17",
        "done": "2026-12-19"
      }
    }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    {
      "title": "alienlang/alien",
      "url": "https://github.com/alienlang/alien",
      "by": "Yariv Sadan",
      "read": "2026-12-17"
    },
    {
      "title": "Why formal verification, and real bugs caught",
      "url": "https://github.com/alienlang/alien/blob/main/docs/verification-and-security.md",
      "by": "Yariv Sadan",
      "read": "2026-12-17"
    },
    {
      "title": "Alien vs. Rattle Benchmark Suite",
      "url": "https://github.com/alienlang/alien/blob/main/bench/rattle/README.md",
      "by": "Yariv Sadan",
      "read": "2026-12-23"
    },
    {
      "title": "Alien Translation Validation",
      "url": "https://github.com/alienlang/alien/blob/main/docs/translation-validation.md",
      "by": "Yariv Sadan",
      "read": "2026-12-23"
    },
    {
      "title": "Dual-Body Verified Hardware Leaves",
      "url": "https://github.com/alienlang/alien/blob/main/docs/verified-hardware-leaves.md",
      "by": "Yariv Sadan",
      "read": "2026-12-23"
    }
  ],
  "review_by": "2027-03-23",
  "tags": [
    "programming-languages",
    "lean4",
    "formal-verification",
    "agents",
    "s-expressions",
    "benchmarks",
    "rattle"
  ],
  "updated": "2026-12-23"
}
```

## What it is

**Alien** ("Agent Language: Immutable, Effect-safe, Native") is a programming language and a stack of software
written in it, opened on GitHub by Yariv Sadan under the MIT licence (since 2026-12-20, MIT or
Apache 2.0). Its source is written as S-expressions, the
parenthesised form of Lisp, in `.aln` files; GitHub's language count shows them as Lisp. The compiler is itself written
in Alien and needs a C compiler once, to start from nothing; after that the toolchain depends on nothing else.

Three ideas carry it:

- **Proofs drawn from the code.** From pure Alien code the compiler extracts contracts in **Lean 4**, a language for
  machine-checked proofs, and the repository adds hand-written Lean models of its protocols and state machines. The
  project keeps them at zero unproved steps and counts the public proofs per product, from 150 to over 3,000.
- **One source, many syntaxes.** Any `.aln` file can be rendered in nine common syntaxes, so a reviewer reads the code
  in the form they know while agents write the compact one.
- **One language for every layer**: a standard library, machine learning with GPU kernels, a web server and framework,
  a database from phone to cluster, a column warehouse, a mobile UI engine, a game kit, an operating system and a
  browser.

## What it claims

The README gives a figure for each layer, all measured by its author: a compile in 57.9 ms, 19 times faster than C;
1.21 to 1.32 times GCC's speed on 11 of 14 benchmarks; up to 4.32 times PyTorch on Llama 3 on an A100; 1.6 times
Postgres on a durable TPC-B. Its author's post adds "safe, and verifiable (more than Rust)" and "faster than
Erlang". Radar reads them as claims: each comes with a benchmark folder to rerun.

## Update of 2026-12-23: measured against Rattle

Anthropic released [Rattle](2026-12-19-rattle-verified-rust-like-language.md), another language made for speed and
proof, on 2026-12-17. On 2026-12-21 Alien's author published a comparison of the two on one Linux server, with C and
Rust beside them.

| result against Rattle, 63 measures | count |
|---|---|
| Alien leads | 39 |
| tie | 2 |
| Alien trails | 22 |

On a set of 14 common small benchmarks, Alien is 1.6 times faster on average. It trails on compressing and
decompressing text (the zlib format), on Rattle's own ray tracer, and on compiling larger programs: 14.5 seconds for 14
benchmarks built one by one, against 0.7 seconds for Rattle, which builds them as one program from a prepared library.

These are the author's own measurements of his own language, on one machine. Three habits make them easier to check:

- **losses are shown**: each trailing row is marked as work in progress, with the cause the author found;
- **answers are compared before times**: each program must give the same output in every language first;
- **the other side is given its best**: Rattle runs with its strongest settings, and the faster of its two forms counts.

One detail for readers of the tables: in the refreshed zlib rows, Alien's times are new and Rattle's are those recorded
in the earlier round.

**Ideas credited by name.** The project lists ten features inspired by Rattle, rewritten without copying code. Two
matter here:

- **each compile checked by itself**: with `--verify-compile`, a proof made in Lean must show that the program produced
  keeps the meaning of its source, or no file is written. The compiler itself stays outside what is trusted;
- **two bodies for each fast routine**: a plain portable version, a version using special processor instructions, a
  switch between them, and a test that both give the same answer.

**For Softanza.** The Haro desk read Alien and Rattle on 2026-12-19 and adapted both into its proof design, where
checking a result instead of its producer is already a rule. The two-body practice is already in Softanza's engine: its
SHA-256 and its statistics loops each have a plain version and a fast one, chosen by the processor, with a test that
compares them.

## Why it matters to Softanza

Haro is a language meant to be written by agents and read by people, with proofs on the way (HARO-PROOF-01). Alien
makes the same bets with other choices: S-expressions as the one internal form, Lean as the proof language, nine
renderings for the reader. The two mechanisms worth reading are the extraction of Lean contracts from pure code and
the rendering of one source in the syntax a reviewer reads. Radar's entry of 2026-12-03 on languages written by agents
and the Eidic entry of 2026-12-16 describe the same direction.

## What we do

- The Haro desk read Alien's Lean extraction and its renderings: on 2026-12-19 it took the extraction as rules for its
  own export to Lean, and set the renderings aside, since Haro is read in one form.
- Look again by 2027-03-23.

## Sources

- Yariv Sadan, [alienlang/alien](https://github.com/alienlang/alien), README and AGENTS.md, read 2026-12-17.
- [Why formal verification](https://github.com/alienlang/alien/blob/main/docs/verification-and-security.md).
- Yariv Sadan, LinkedIn post of 2026-12-16.
- Yariv Sadan, [Alien vs. Rattle](https://github.com/alienlang/alien/blob/main/bench/rattle/README.md),
  [translation validation](https://github.com/alienlang/alien/blob/main/docs/translation-validation.md) and
  [verified hardware leaves](https://github.com/alienlang/alien/blob/main/docs/verified-hardware-leaves.md), read
  2026-12-23; LinkedIn post of 2026-12-21.
