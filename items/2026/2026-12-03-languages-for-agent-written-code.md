# Five languages for code that agents write: Truss, Declare, AILANG, Lightscale's AIL and wyrd, read beside Haro

```json
{
  "id": "2026-12-03-languages-for-agent-written-code",
  "date": "2026-12-03",
  "title": "Five languages for code that agents write: Truss, Declare, AILANG, Lightscale's AIL and wyrd, read beside Haro",
  "kind": "idea",
  "summary": "Over Thanksgiving Bret Taylor, co-founder of Sierra, published Truss, a prototype language for agent-written software in which every package is a contract with formally verified behaviour, implemented by providers that ship a proof beside their code; the compiler replays the proof instead of rebuilding it. Replies to his post pointed to four kindred projects: Declare, a language for user interfaces whose every compiler message names the broken rule and the valid rewrite; AILANG, near its 1.0, with effects in its types, capabilities granted at run time, contracts checked by Z3 and deterministic replay; Lightscale's AIL, where security and privacy are strict by default and the compiler questions the AI's choices and asks the owner before stored records are deleted; and wyrd, which checks a system's declared requirements while it runs, before each decision. All five share one premise: code is written by agents and read by fewer people, so the language and its checker must catch what review no longer does.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Haro is a language of the same kind, built for governed agents: nine doors through which every effect passes, outside text kept unjudged until a court accepts it, one form per construct, and a proof design ruled on 2026-11-13 in which every verdict is proved, refuted or checked when it runs. The five projects add four practices to weigh: proofs shipped beside a package and replayed by its users, a valid rewrite in every refusal, a stability promise that a soundness fix only rejects programs, and the owner asked before a change deletes stored data.",
    "learner": "A contract states what a function requires and what it guarantees; a proof shows mechanically that the code keeps the contract for every input. An effect is anything a function does beyond computing its result, such as reading a file or calling the network; a language that names effects in its types lets a checker refuse a function that does more than it declares."
  },
  "areas": ["haro", "zayn"],
  "domains": ["code", "agents"],
  "concerns": ["correctness", "trust", "clarity"],
  "actions": [
    {"area": "haro", "do": "weigh four practices for Haro: (a) a proof certificate kept beside a package and replayed by every program that uses it, as Truss does with package.proof, which fits the proved verdict of Haro's proof design; (b) every refusal of haro check naming the rule and a valid rewrite, as Declare does, measured as the share of refusals that carry one; (c) for Haro's 1.0, AILANG's promise that a soundness fix only rejects programs and never changes what an accepted one computes; (d) a trace per door, so a run can be replayed and a failure located by its effects", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "zayn", "do": "read Declare beside Zayn's interface law: its verifier's six steps from parsing to comparing screenshots, its Inspector that tells an agent why a live value is what it is, and its single-run comparison with React (1,279 against 2,666 lines, all eleven hidden checks passed against six)", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Truss: a programming language designed for agent-written software", "url": "https://github.com/finiteloop/truss", "by": "Bret Taylor", "read": "2026-12-03"},
    {"title": "Declare, a UI language for you and your AI", "url": "https://davidtemkin.github.io/declarelang/", "by": "David Temkin", "read": "2026-12-03"},
    {"title": "AILANG, the AI-first programming language", "url": "https://ailang.sunholo.com/", "by": "Sunholo", "read": "2026-12-03"},
    {"title": "wyrd: declare requirements, observe real behaviour, verify outcomes", "url": "https://github.com/bohmian-ai/wyrd", "by": "Bohmian", "read": "2026-12-03"},
    {"title": "Why LLMs need their own programming language", "url": "https://lightscale.ai/articles/why-llms-need-their-own-programming-language/", "by": "Luc Bläser, Lightscale AI", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["programming-languages", "agents", "formal-verification", "contracts", "effects", "haro"]
}
```

## What happened

On 2026-11-30 Bret Taylor, co-founder of Sierra, published **Truss**, a prototype language "designed for agent-written
software", and asked for a conversation about the platforms it needs. Within three days it had close to 700 stars, and
replies to his post pointed to four kindred projects. All five start from one premise: code is now written by agents
and read by fewer people, so the language and its checker must catch what human review no longer catches.

| project | what it is | its central idea |
|---|---|---|
| Truss (Bret Taylor) | a general language, in Rust, Apache 2.0 | a package is a **contract** with formally verified behaviour: what each function returns, what memory it touches, what state it changes; **providers** implement it and ship a **proof** beside their code |
| Declare (David Temkin) | a language for user interfaces, MIT | layout, motion, states and drawing are part of the language; every compiler message names the broken rule and the **valid rewrite** |
| AILANG (Sunholo) | a general language near its 1.0 | **effects** in the types (`! {IO}`), capabilities granted at run time, inline `requires`/`ensures` checked by Z3, **deterministic replay** with a trace per effect |
| AIL (Lightscale AI, Luc Bläser) | a language for business applications | persistence, security, privacy, workflows and the interface inside the language; nothing allowed unless granted, data sensitive unless declared |
| wyrd (Bohmian) | a verification system, Apache 2.0 | requirements declared, behaviour observed, a **verdict before each decision** while the system runs |

**Truss in more detail.** Its README contrasts two aims: traditional languages optimise for human editing and
convenience, Truss for human verification and correctness, spending tokens at writing time to buy lasting correctness.
A program that uses a `Map` contract is proved against the contract alone; binding it to a provider such as
`SortedMap` replays that provider's `package.proof`, which the README says can be an order of magnitude faster than
building the proof. Its standard library proves, for example, that a streaming SHA-256 digest covers exactly the bytes
accepted however they are split, and that an HTTP parser finds the end of the headers even when the final blank line
is split across reads.

**Declare's evidence.** The same agent built a ticket-buying app twice from the same brief: 1,279 lines in Declare
against 2,666 in React, and the first Declare build that ran passed all eleven hidden checks, against six for React.
Its author calls these single runs, with every run in the repository.

**AIL's compiler questions the AI.** If the AI makes a field public that need not be, the compiler sends it back; if
a change would delete stored records, the compiler challenges the AI, and if the AI keeps the change, the owner is
asked.

**AILANG's stability promise.** For its 1.0: a program written against the stable surface keeps checking and
computing the same result across every 1.x release, and a soundness fix only rejects programs, never changes what an
accepted program computes.

## Why it matters to Softanza

Haro is a language of this kind, written for governed agents, and these projects confirm its direction:

| idea | in Haro |
|---|---|
| effects named and constrained | nine **doors** (filesystem, process, network, environment, dynamic loading, GPIO, threads, clock, inference) through which every effect passes |
| outside data distrusted | text that came through a door is **unjudged** until a court accepts it, and is never run as code |
| one way to write each thing | one form per construct, and case-exact names |
| proof as a grade of evidence | the proof design ruled on 2026-11-13: every verdict is **proved** with a certificate, **refuted** with the breaking inputs, or **checked when it runs** |
| a model proposes, a checker judges | `haro check`, and Softanza's courts before every action |

Four practices from the five are worth weighing for Haro:

1. **A proof travels with its package.** Truss keeps `package.proof` beside the code and lets every user replay it.
   Haro's proved verdict comes with a certificate; kept beside the package, every program using it checks the
   certificate instead of proving again.
2. **Every refusal carries its rewrite.** Declare's messages name the rule and the valid form. An agent corrects a
   program fastest from the exact rewrite.
3. **A stability promise in AILANG's words.** A soundness fix only rejects programs and never changes what an accepted
   program computes.
4. **A trace per door.** AILANG replays a run and slices its trace by effect; a trace per door lets a Haro run be
   replayed and its failure located the same way.

Declare is also a direct comparison for Zayn, Softanza's law for interfaces: its verifier checks an app in six steps,
from parsing to comparing screenshots, and its Inspector tells an agent why a live value is what it is.

## What we do

- Send to Haro: weigh the four practices: proofs kept beside a package, a rewrite in every refusal, a soundness-only
  stability promise for 1.0, and a trace per door.
- Send to Zayn: read Declare's verifier, its Inspector and its comparison with React beside Zayn's law.
- Look again by 2027-03-01.

## Sources

- Bret Taylor, [Truss](https://github.com/finiteloop/truss), README read on 2026-12-03.
- David Temkin, [Declare](https://davidtemkin.github.io/declarelang/).
- Sunholo, [AILANG](https://ailang.sunholo.com/).
- Bohmian, [wyrd](https://github.com/bohmian-ai/wyrd).
- Luc Bläser, Lightscale AI, [Why LLMs need their own programming language](https://lightscale.ai/articles/why-llms-need-their-own-programming-language/).
