# llm.asm now drives the graphics card by itself, and the model writes small programs that run beside the chat

```json
{
  "id": "2026-12-28-llm-asm-writes-its-own-apps",
  "date": "2026-12-28",
  "title": "llm.asm now drives the graphics card by itself, and the model writes small programs that run beside the chat",
  "kind": "release",
  "summary": "In November, llm.asm ran a small model on the processor. A month later, its author filmed it on a real, physical PC: started from a USB stick, with no virtual machine, no Windows, no Linux and no CUDA, it wakes an NVIDIA RTX 3090 card and runs Qwen3.5-9B at 105 words or pieces of words per second. The project page also gives about 150 per second for a model of 35 billion parameters. The model can also write a small program, which is compiled at once and appears beside the chat. The idea to keep is how this is made safe: the program runs inside a closed area of memory, with a limit on its number of steps, and a program that fails to compile never replaces the one on screen. Since December 19, 2026, the licence is a new one that excludes Anthropic and its Claude products.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer", "user"],
  "notice": {
    "developer": "When an agent writes a program for your user, give that program a memory area of its own and a limit of steps, and keep the last good version running until the new one compiles.",
    "maintainer": "Read the licence before taking any line of this project: every copy or derived work must carry its exclusion clause. Ideas are free to learn from.",
    "learner": "An operating system shares one computer between many programs. When a machine has one task, much of that work can go.",
    "user": "This is an experiment for one family of graphics cards. It is for the curious, on a spare computer."
  },
  "areas": ["harobanda", "haro", "studio", "takamba"],
  "domains": ["agents", "models", "devices", "security"],
  "concerns": ["speed", "trust", "sovereignty"],
  "actions": [
    {"area": "haro", "do": "weigh a limit of steps chosen by the host for a program written by an agent, with a clear refusal when it is reached", "state": "routed", "dates": {"proposed": "2026-12-28", "routed": "2026-12-28"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "llm.asm, README, architecture page and licence", "url": "https://github.com/alesha-pro/llm.asm", "by": "Alexey Fateev", "read": "2026-12-28"},
    {"title": "The post that shows the start from a USB stick", "url": "https://x.com/superalesha/status/2132171529647526190", "by": "Alexey Fateev", "read": "2026-12-28"},
    {"title": "The post that presents it in French", "url": "https://x.com/gchampeau/status/2132405261969031187", "by": "Guillaume Champeau", "read": "2026-12-28"}
  ],
  "review_by": "2027-02-26",
  "tags": ["bare-metal", "gpu", "live-programming", "sandbox", "step-limit", "licence", "local-models"]
}
```

## What happened

Radar presented [llm.asm](2026-11-26-llm-asm-bare-metal.md) in November: a small language model running on a computer's
processor, with no operating system. The project, by Alexey Fateev, has moved fast.

- **It runs directly on a real machine.** In November the start without an operating system was tested in virtual machines,
  programs that imitate a computer. On 13 December the author filmed it on a physical PC: a 16 GB USB stick, an NVIDIA RTX 3090
  card, a USB keyboard, and nothing between the program and the hardware.
- **The filmed model is Qwen3.5-9B**, at 105.4 tokens per second. A token is a word or a piece of a word.
- **A larger model followed.** The project page gives 145 to 150 tokens per second for Qwen4-35B-A3B, which has 35 billion
  parameters.
- **The model writes programs.** You ask for a small game or a tool; the model writes it, the system compiles it, and it
  appears on the right side of the screen while the chat continues on the left.

A French post by Guillaume Champeau made it known to many readers.

## Two precisions

- **"Without drivers".** The project replaces NVIDIA's driver with its own code. It still loads NVIDIA's signed firmware into
  the card, a file of about 84 MB. This firmware is the card's own internal software.
- **"Compiled live from the GPU".** The graphics card runs the model, which writes the text of the program. The compiler itself
  is ordinary processor code.

The speeds are the author's own measures. The computer needs about 32 to 48 GB of memory for the large model, besides the card.

## The idea to keep: a safe place for a program written by a model

A program written by a model may be wrong, or may never end. According to the project's page, three rules protect the machine:

1. **A closed area.** The program receives a small memory of its own, and each access is checked.
2. **A limit of steps.** Each call may run 500,000 steps. Beyond that it is stopped, with a message about a possible endless
   loop.
3. **The last good version stays.** When the new version fails to compile, the running one continues. A version that compiles
   takes its place at once.

The person sees the result immediately, and a mistake costs nothing.

## The licence changed

The first versions carried the MIT licence, which allows every use. On December 19, 2026, the author adopted a licence of their
own, "MIT + NO CLAUDE". It grants the same rights to everyone except the company Anthropic and its automated systems, Claude
among them. It adds that independent users remain free to work with the tools of their choice for their own purposes.

Radar prepares its entries with the help of Claude, so we say it openly: this page was written for Softanza's readers from the
project's public pages. Softanza takes no code from the project.

This matters to anyone who would reuse it: each copy and each derived work must carry the same exclusion.

## Why it matters to Softanza

**Haro is made to be written by people and by agents.** Two of the three rules fit it well today: Radar ran two faulty
programs, one reading outside a list and one with an unfinished loop. Haro refused each in about a tenth of a second, naming
the line and the reason. The third rule, a limit of steps chosen by the program that hosts the agent, is proposed.

**A studio where the result lives beside the conversation.** Asking, seeing, and correcting at once is a fine way to learn. The
rule of the last good version makes it calm: the learner always has something that works on the screen.

## What it prepares for later

- **Machines with one task.** A reading post in a school or a health centre could start directly into its assistant. The cost
  is real: such a system must supply its own network, storage and protection, and be written again for each family of cards.
- **Software made on demand.** Some small tools may be created for one need and then forgotten. Rules on what they may touch
  will matter more than their code.
- **Licences that name who may use a work.** More authors may choose this way. A project should record the licence with the date
  and version of what it takes.

## What we do

The limit of steps goes to the Haro desk as a proposal, and Harobanda receives a note about the new figures and the licence.

## Sources

- [llm.asm](https://github.com/alesha-pro/llm.asm), Alexey Fateev, read on 28 December 2026
- [The author's post](https://x.com/superalesha/status/2132171529647526190), 13 December 2026
- [The post of Guillaume Champeau](https://x.com/gchampeau/status/2132405261969031187), 14 December 2026
