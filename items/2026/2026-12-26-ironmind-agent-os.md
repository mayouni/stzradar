# IronMind: an operating system where an agent's changes wait for your yes

```json
{
  "id": "2026-12-26-ironmind-agent-os",
  "date": "2026-12-26",
  "title": "IronMind: an operating system where an agent's changes wait for your yes",
  "kind": "release",
  "summary": "IronMind is a young open operating system written in Rust by Youssef A. Mehanna, in Egypt. It starts on its own kernel, without Linux, and runs up to 32 AI agents on one copy of a language model. Its most useful idea concerns files: what a program changes is kept apart, a person reviews it, and accepting applies every change in one step. In the author's tests on one laptop, a chat keeps 98% of its speed beside four busy programs, against 51% on Linux with its usual settings; with one Linux priority setting, both reach the same speed. The project publishes its losses and its own weaknesses beside its wins, and states that it is for virtual machines at this stage.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Harobanda already says what each program may reach. Changes held for a yes add the next question: of what the program did there, what do we keep? On Linux, an existing layered file system can give it.",
    "developer": "Let an agent write to a copy, show the differences, and apply them all together or leave them. If somebody changed the same file meanwhile, refuse and name the file.",
    "user": "Try IronMind only in a virtual machine, as its author asks. Keep it away from a computer you depend on and from anything secret.",
    "learner": "An operating system decides which program runs, and what it may touch. IronMind is small enough to read, and its documents explain each choice with a measurement."
  },
  "areas": ["harobanda", "softanza"],
  "domains": ["agents", "devices", "security"],
  "concerns": ["trust", "sovereignty", "speed"],
  "actions": [
    {"area": "harobanda", "do": "weigh held changes for a declared program: its writes go to a layer above the declared folder, the differences are listed, and a person's yes applies them together or drops them, with a refusal that names a file changed meanwhile; and measure a model's speed beside programs that flood the processor and the memory", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "IronMind, the repository", "url": "https://github.com/youssefmohana/IronMind", "by": "Youssef A. Mehanna", "read": "2026-12-26"},
    {"title": "Security and AI benchmarks", "url": "https://github.com/youssefmohana/IronMind/blob/main/docs/security-and-ai-benchmarks.md", "by": "IronMind", "read": "2026-12-26"},
    {"title": "Roadmap and limits", "url": "https://github.com/youssefmohana/IronMind/blob/main/docs/roadmap.md", "by": "IronMind", "read": "2026-12-26"},
    {"title": "The code of held changes", "url": "https://github.com/youssefmohana/IronMind/blob/main/fs/src/held.rs", "by": "IronMind", "read": "2026-12-26"}
  ],
  "review_by": "2027-03-26",
  "tags": ["operating-systems", "ai-agents", "rust", "human-approval", "isolation", "benchmarks"]
}
```

## What happened

IronMind was opened on GitHub on 19 December 2026 and reached version 0.6 a week later. The author gives its size as about
49,000 lines of Rust and one file of 5.4 MB, with its own kernel, file system, desktop and language-model engine. It
is free under the MIT or Apache 2.0 licence, and its desktop and part of its documents exist in Arabic.

Four ideas shape it.

| idea | how it works |
|---|---|
| Changes wait for a yes | a program works on a second table of the files; accepting applies all its changes at once |
| One model, many agents | the model is loaded once, and up to 8 agents move forward together, 32 in turns |
| The screen sets the priority | each agent is a card; a larger card receives more of the model |
| Programs are kept apart | each one sees only its own memory, with a limit fixed at the start |

## What the measurements say

They were made by the project on one laptop, in a virtual machine, with a small model.

| test | IronMind | Linux |
|---|---|---|
| a chat beside 4 busy programs | 41.3 tokens a second | 23.0 as it comes, 41.5 with a priority setting |
| 8 agents | 122 tokens a second | 42 as separate programs, 118 as one program |
| one chat alone | 38.8 tokens a second | 41.1 |
| start a program kept apart | 2.1 ms | 6.2 ms with bubblewrap |

A token is a piece of a word. The table shows where the gain comes from: **sharing one model and giving the chat
priority**. A well-arranged Linux obtains nearly the same speed.

On security, the project ran 30 kinds of attack, 30 times each, and reports that all 900 ended with only the attacking
program stopped. Its report also lists six attacks that worked before they were repaired. The reviewer was an AI
model, Claude, which also contributed to the interface, so the review is the project's own. The report says plainly
that a review by other people is still to come.

## Why it matters to Softanza

**Permission has two moments.** Harobanda, Softanza's operating system, declares before the start what each program may
reach. IronMind adds a moment after the work: here is what the program changed; do you keep it? An agent that is allowed
to write in a folder can still write something wrong there, and this second question catches it.

**The code settles three details well.** A power cut leaves all of the changes or none. The original files stay
readable during the review. A file that someone else changed meanwhile is recognised, and the acceptance is refused with
its name.

**A new measure is worth taking.** How fast does a model answer while other programs try to slow the machine? IronMind
found its chat falling to 13% of its speed when programs flooded the memory, repaired it, and now reports 78%.

## What we do

- Radar proposes to Harobanda to weigh held changes, and to take that measure on its own machine.
- Look again by 2027-03-26, for a start on a real computer and a review by others.

## Sources

- Youssef A. Mehanna, [IronMind](https://github.com/youssefmohana/IronMind), its
  [benchmarks](https://github.com/youssefmohana/IronMind/blob/main/docs/security-and-ai-benchmarks.md), its
  [roadmap](https://github.com/youssefmohana/IronMind/blob/main/docs/roadmap.md) and
  [the code of held changes](https://github.com/youssefmohana/IronMind/blob/main/fs/src/held.rs).
- Radar's entry on [ModelOS](2026-11-29-modelos-bare-metal-model-os.md), another kernel written for models.
