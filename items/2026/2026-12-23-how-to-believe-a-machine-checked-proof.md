# How to believe a machine-checked proof: a false proof passed two independent checkers, and what a person still has to read

```json
{
  "id": "2026-12-23-how-to-believe-a-machine-checked-proof",
  "date": "2026-12-23",
  "title": "How to believe a machine-checked proof: a false proof passed two independent checkers, and what a person still has to read",
  "kind": "idea",
  "summary": "Adam Chlipala (MIT) asks on 2026-12-22 how much confidence a proof too long for a person to read deserves, and returns to Robert Pollack's 1997 paper, which splits the question in two: is it a proof (a small checker answers) and is it a proof of what is claimed (a person answers, by reading the statement, its assumptions and the definitions it uses). The case behind the article is Lean bug 14576 of July 2026: an AI-assisted false disproof of the Collatz conjecture was accepted by Lean's kernel and by a week-old version of nanoda, an independent checker written in Rust, through two unrelated bugs. Chlipala names three risks that several checkers can share: being proved in the logic they check, resting on the same assumed theory, and long proofs about compilers in which an error can hide. He proposes bounties and contests in which people plant faults in checkers and others find them. His article of May 2026 adds that when all the layers of a system are proved together in one proof system, only the top and bottom specifications have to be trusted. Haro's proof design already asks two solvers of different make to agree; these readings say what the two still share.",
  "stance": "learn",
  "relevance": "high",
  "level": "action",
  "audiences": [
    "maintainer",
    "learner"
  ],
  "notice": {
    "maintainer": "Two judges that agree protect against a fault in one judge. They do not protect against a fault in what both are given: in Haro's design, the encoder that writes the obligation. Name what the judges share, and plant faults there to measure what is caught.",
    "learner": "A proof checker answers whether each step follows from the rules. Whether the statement proved is the one you care about stays a person's question, and it takes far less reading than the proof: the statement, its assumptions and the definitions it uses."
  },
  "areas": [
    "haro",
    "testoor"
  ],
  "domains": [
    "code",
    "security"
  ],
  "concerns": [
    "trust",
    "correctness"
  ],
  "actions": [
    {
      "area": "haro",
      "do": "in the proof design: (a) let doc/THREAT.md name what the two solvers share (the encoder, the meaning given to the condition language, the SMT-LIB form), since their agreement says nothing about a fault there; (b) keep a set of false obligations that every judge must refuse, plant faults in the encoder and count those caught, and withdraw a certificate whose solver version is later found unsound; (c) let the proof card print what a person has to read: the clause, the definitions it uses all the way down, and the unproved clauses it rests on",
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
      "title": "How to Believe Formal Proofs (Productive Signaling)",
      "url": "https://stng.substack.com/p/how-to-believe-formal-proofs-productive",
      "by": "Adam Chlipala",
      "read": "2026-12-23"
    },
    {
      "title": "How to Believe a Machine-Checked Proof (BRICS RS-97-18)",
      "url": "https://www.brics.dk/RS/97/18/BRICS-RS-97-18.pdf",
      "by": "Robert Pollack",
      "read": "2026-12-23"
    },
    {
      "title": "Simplifying Alignment by Expanding Scope",
      "url": "https://stng.substack.com/p/simplifying-alignment-by-expanding",
      "by": "Adam Chlipala",
      "read": "2026-12-23"
    },
    {
      "title": "Postmortem for Kernel Soundness Bug #14576",
      "url": "https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/",
      "by": "Leonardo de Moura",
      "read": "2026-12-23"
    },
    {
      "title": "The Lean Kernel Arena",
      "url": "https://arena.lean-lang.org/",
      "by": "Lean",
      "read": "2026-12-23"
    }
  ],
  "review_by": "2027-03-23",
  "tags": [
    "formal-verification",
    "proof-checkers",
    "lean",
    "soundness",
    "specification",
    "mutation"
  ]
}
```

## What happened

**The question.** AI systems now publish proofs too long for a person to read. A program, the proof checker, verifies
each step. On 2026-12-22 Adam Chlipala, who works on verified systems at MIT, asked what that check is worth when the
author of the proof is itself a powerful search that is rewarded for convincing us.

**The answer of 1997.** Robert Pollack's paper splits belief in a proof into two questions.

| question | who answers | what it takes |
|---|---|---|
| Is this a proof, by the rules of the logic? | a machine | a checker small enough for a person to read and understand; other checkers for the same logic add confidence |
| Is it a proof of what is claimed? | a person | reading the statement, the assumptions it rests on, and every definition the statement uses |

The proof itself is never read. Pollack adds a detail often passed over: the person reads text, and the checker works
on its own internal form, so the step from one to the other has to be simple and trusted too. He also shows that
verifying the checker leads back to the start, since that verification is one more long proof that needs a checker.

**The case of 2026.** On 25 July, Ramana Kumar published a disproof of the Collatz conjecture, made with AI
assistance, that Lean accepted. It was false. The Lean kernel skipped one check on nested types. The surprise was the
second checker: nanoda, written separately in Rust, also accepted it in a version one week old, because of an unrelated
bug of its own, already fixed by then. Lean4Lean, a checker written in order to be proved correct, had the same bug as
Lean, because that part was a port of Lean's code. Lean was fixed an hour after the report. A further search with an AI
model found more programming mistakes in the kernel, all of them caught by nanoda.

**What several checkers can share.** Chlipala counts about five verified checkers for Lean, and names three risks:

- a checker proved correct inside the logic it checks: four of the five;
- a proof that assumes the same theory as the others: four of the five assume the same set theory;
- a proof that goes down to machine code: it removes the compiler from what is trusted, and adds a long proof in which
  an error can hide.

**What he proposes.** Pay for faults found in widely used checkers, and hold contests with two tracks: finding faults,
and writing a readable checker with a fault hidden in it, so that people learn to find them. The Lean Kernel Arena is
a start. It runs each checker on invalid proofs it must refuse and valid proofs it must accept, 228 and 255 in the
downloadable set, and ranks the checkers first by how many invalid proofs they accepted.

**The article of May.** A system has layers: application, language, compiler, processor. Each boundary has a
specification that can be wrong. When all the layers are proved together in one proof system, a mistake in a middle
specification makes one of the two neighbouring proofs fail, if it matters to the final result. Only the top and bottom
specifications are then left to trust. Two layers proved in separate tools, each with its own copy of the boundary,
lose that protection.

## Why it matters to Softanza

Haro's proof design asks two solvers of different make to agree before a clause counts as proved. That protects against
a fault in one solver. Both solvers receive the same text, written by one encoder from one reading of the condition
language, and a fault there reaches both. The design has two protections on that side: small domains are tried value by
value with no solver, and the checked build keeps testing what was proved. These readings add three steps: name the
shared part, measure it with planted faults, and date the solvers, since a verdict is as good as the version that gave
it.

Pollack's list of what a person must read gives the proof card, proposed to Haro on 2026-12-22, its exact content.

## What we do

- Send to the Haro desk: name what the two judges share; keep false obligations and planted encoder faults as a test,
  and withdraw certificates given by a version later found unsound; print on the proof card the clause, its definitions
  and what it rests on.
- Look again by 2027-03-23.

## Sources

- Adam Chlipala, [How to Believe Formal Proofs](https://stng.substack.com/p/how-to-believe-formal-proofs-productive),
  2026-12-22, and [Simplifying Alignment by Expanding Scope](https://stng.substack.com/p/simplifying-alignment-by-expanding),
  2026-05-26.
- Robert Pollack, [How to Believe a Machine-Checked Proof](https://www.brics.dk/RS/97/18/BRICS-RS-97-18.pdf), BRICS
  RS-97-18, July 1997.
- Leonardo de Moura, [Postmortem for Kernel Soundness Bug #14576](https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/),
  2026-08-01.
- Lean, [The Lean Kernel Arena](https://arena.lean-lang.org/), read 2026-12-23.
