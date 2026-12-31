# binCFI: a guard added to a finished Linux program, and what it costs

```json
{
  "id": "2026-12-31-bincfi-guard-for-finished-programs",
  "date": "2026-12-31",
  "title": "binCFI: a guard added to a finished Linux program, and what it costs",
  "kind": "security",
  "summary": "binCFI, by Mingwei Zhang, takes a finished Linux program and makes a protected copy of it, without the source code. In the copy, every jump whose destination is decided while the program runs is checked first, so an attacker who has damaged the memory finds it much harder to lead the program elsewhere. It covers the whole process: the program, its libraries, and the code that loads them. It is open source under BSD 2-Clause, and its documentation calls it a research prototype. The price is measured by its author: almost nothing for openssl, 1.2 times the time for gzip, 4.4 times for a mix of Python work, 4.5 times for SQLite. The same idea, built in by the compiler or the processor, costs much less, so a team that has its source code starts there.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Before you release a program, read which protections its file declares: random addresses, data that cannot run, checked jumps, a second stack for returns. The first two are usually on; the other two are often an option you must ask for.",
    "maintainer": "Keep binCFI in mind for one case: an old Linux program that you must run and cannot rebuild. Measure its speed first, and wait for its hardening stage before you rely on it.",
    "learner": "An attack on memory often adds no new code. It makes the program run its own pieces in a wrong order. Checking each jump makes this much harder."
  },
  "areas": ["softanza", "haro", "security"],
  "domains": ["security", "code"],
  "concerns": ["trust", "speed", "cost"],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Add to the release check a reading of the protections each program file declares, and weigh checked jumps and the processor's second stack for the engine, with their cost measured.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "binCFI", "url": "https://bincfi.dev/", "by": "binCFI contributors", "read": "2026-12-31"},
    {"title": "binCFI, design and measurements", "url": "https://github.com/bincfi/binCFI/blob/main/docs/design.md", "by": "binCFI contributors", "read": "2026-12-31"},
    {"title": "binCFI, system calls and self-protection", "url": "https://github.com/bincfi/binCFI/blob/main/docs/syscalls.md", "by": "binCFI contributors", "read": "2026-12-31"},
    {"title": "Stitching the Gadgets", "url": "https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/davi", "by": "Davi, Sadeghi, Lehmann, Monrose (USENIX Security 2014)", "read": "2026-12-31"},
    {"title": "/CETCOMPAT", "url": "https://learn.microsoft.com/en-us/cpp/build/reference/cetcompat", "by": "Microsoft", "read": "2026-12-31"},
    {"title": "Codegen options: control-flow-guard", "url": "https://doc.rust-lang.org/rustc/codegen-options/index.html", "by": "The Rust project", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["control-flow-integrity", "linux", "binary-rewriting", "shadow-stack", "hardening", "release"]
}
```

## What happened

In 2013, Mingwei Zhang and R. Sekar published a method to protect programs that exist only as finished files, without their source code. At the end of December 2026, Zhang
published a new version, written from the start for today's 64-bit Linux computers. According to its author, Nginx, Redis, Python, PHP and Node.js run under it.

## The idea in plain words

A program jumps all the time from one place of its code to another. Many of these jumps go to an address read from memory while the program runs. If an attacker manages to
damage that memory, they can choose the address. The program then runs its own pieces in an order that nobody intended.

**Control-flow integrity** means that each of these jumps is checked before it happens. binCFI does it in two ways:

- **When a function ends,** the program must return exactly to the place that called it. binCFI keeps a second list of these places, called a **shadow stack**, and compares.
- **For the other jumps,** the destination must be a place where a jump may land, such as the start of a function. This check is wider: it accepts any valid landing place, and
  not only the right one.

The original file stays as it is. binCFI writes protected copies of the program, of its libraries and of the system's loader, in a folder apart.

## What it costs

These are the author's own measurements, of December 24, on one computer. The number says how many times longer the protected program takes:

| program | time, compared with the original |
|---|---|
| openssl, a checksum | 1.0 |
| gzip | 1.2 |
| xz | 1.9 |
| sorting a million lines | 3.0 |
| Python, mixed work | 4.4 |
| SQLite | 4.5 |

A program that spends its time in long calculations pays almost nothing. A program that jumps often, like an interpreter or a database, pays a lot.

## How to read the announcement

- **"Helps protect" is the right word.** The project's own pages call it a research prototype. They explain that an attacker who already controls the memory and makes only
  permitted jumps can today switch the checks off, and list the repairs planned for the next stage. This openness is a good sign.
- **The wider check has a known history.** In 2014, researchers showed that methods of this family, the 2013 version among them, could be passed. The new
  version answers a part of this with its exact check of returns.
- **The project is very young.** Its repository opened on December 20, 2026.

## What to do when you have the source code

binCFI is for programs that nobody can rebuild. For your own programs, the same family of protections comes from the tools, at a much lower price:

- **On Windows, checked jumps:** the Rust compiler has an option named `control-flow-guard`, and it is off until you ask for it.
- **On Windows, a shadow stack kept by the processor:** a program file declares that it accepts it, with the linker's option `/CETCOMPAT`.
- **On every system, first of all, a language that prevents most memory errors.** These guards are a second wall behind it.

A program file says which protections it accepts, in a few bytes near its beginning. A script of 30 lines reads them, so a release can check them every time.

## Why it matters to Softanza

- **Haro and the engine arrive on other people's computers as finished files.** What these files declare is a part of their quality, and a machine can check it.
- **The engine opens files made by strangers:** pictures, sounds, documents, models. This is where a memory error is most often attacked.
- **Moving the engine to Rust is the main protection.** Checked jumps matter most for the C and C++ libraries that stay beside it.

## What it prepares for later

An organisation often depends on one old program whose maker has disappeared. Today the only answers are a closed room around it or a replacement. A mature binCFI would add
a third one: a guarded copy. Its price in speed is acceptable for a program that waits for people most of the day.

## What we do

- RADAR-FILEGUARD-01, to the security desk and the Haro desk: read the declared protections at each release, then weigh checked jumps and the shadow stack with a measurement.
- Look again by 2027-06-30, for the project's hardening stage.

## Sources

- [binCFI](https://bincfi.dev/), release 0.4.0, repository read at c7e4624: [design](https://github.com/bincfi/binCFI/blob/main/docs/design.md) and
  [system calls](https://github.com/bincfi/binCFI/blob/main/docs/syscalls.md). Radar read the documents; the times are the author's.
- Davi and others, [Stitching the Gadgets](https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/davi), USENIX Security 2014.
- Microsoft, [/CETCOMPAT](https://learn.microsoft.com/en-us/cpp/build/reference/cetcompat); the Rust project,
  [code generation options](https://doc.rust-lang.org/rustc/codegen-options/index.html).
