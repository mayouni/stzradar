# Learning to write compute kernels, and sharing them like models

```json
{
  "id": "2026-12-27-sharing-compute-kernels",
  "date": "2026-12-27",
  "title": "Learning to write compute kernels, and sharing them like models",
  "kind": "practice",
  "summary": "A compute kernel is the small program that a graphics card runs thousands of times at once. A short reading list gathers four places to start: Stanford's course on parallel computing, two pages of Hugging Face on writing and using shared kernels, and a guide to Helion, which writes the fast version from a simple one. The new idea is the sharing: a kernel is published once, and other programs load it by its name. Its security page is worth reading by everyone, because a shared kernel is code from somebody else that runs on your machine. Softanza describes a kernel in a few lines of plain text, which its engine reads and checks before running, and this is a good base for sharing.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "learner": "Start with the first weeks of the Stanford course: why work in parallel, how a processor does it, then the graphics card. Its 2023 lectures are free on YouTube. Softanza's kernel puzzles run in a browser.",
    "developer": "When you load a shared kernel, name the exact version you tested, and keep the default that blocks unknown publishers. The option trust_remote_code runs their code on your machine.",
    "maintainer": "A kernel described as plain text can be read, checked and signed before it runs. It is a safer thing to share than a compiled file."
  },
  "areas": ["gpu", "softanza", "zindara"],
  "domains": ["code", "learning", "security"],
  "concerns": ["speed", "trust"],
  "actions": [
    {"area": "stzlib.gpu", "do": "weigh a shareable form of a kernel description: its text, its version, its test inputs with their answers, the devices it was measured on, and a signature", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "CS149, Parallel Computing, Fall 2025", "url": "https://gfxcourses.stanford.edu/cs149/fall25", "by": "Stanford University", "read": "2026-12-27"},
    {"title": "Write kernels", "url": "https://huggingface.co/docs/kernels/builder/writing-kernels", "by": "Hugging Face", "read": "2026-12-27"},
    {"title": "Kernels quickstart", "url": "https://huggingface.co/docs/kernels/basic-usage", "by": "Hugging Face", "read": "2026-12-27"},
    {"title": "Kernels security", "url": "https://huggingface.co/docs/kernels/security", "by": "Hugging Face", "read": "2026-12-27"},
    {"title": "Shipping Kernels with Hugging Face Kernels", "url": "https://helionlang.com/hf_kernels.html", "by": "Helion", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["gpu", "kernels", "learning", "supply-chain", "signatures", "webgpu"]
}
```

## What happened

A **compute kernel** is a small program that a graphics card runs thousands of times at the same moment, once for each
element of the data. Adding two lists of a million numbers is a kernel of one line. The speed of a language model depends on
a few dozen of them.

Aritra Roy Gosthipaty published a short list for beginners.

| the resource | what it gives |
|---|---|
| CS149, Stanford | the principles: why parallel work is hard, how processors and graphics cards do it, and five programming assignments. The lectures of 2023 are on YouTube |
| Writing kernels, Hugging Face | the shape of a kernel project, and the tool that builds it for many versions of the software around it |
| Using kernels, Hugging Face | how a program loads a shared kernel by its name and version |
| Helion | a kernel written as a simple loop over tiles of data; the tool tries hundreds of versions and keeps the fastest |

The course teaches ideas that stay true on any machine. The three others follow today's tools, mostly for NVIDIA cards under
Python.

## The page to read first: security

A shared kernel is a program by someone else, and loading it runs it. The security page of Hugging Face says it openly, and
gives a good set of defences:

- **Unknown publishers are blocked** unless the user accepts one by name.
- **A version can be locked**, so a later change by an attacker stays outside.
- **The build says where it comes from**, so anyone can build it again and compare.
- **The files are signed.** Today a wrong signature gives a warning, and the check needs an extra package; the page announces
  that it will become mandatory. Until then, locking the version is the stronger protection.

## Why it matters to Softanza

In Softanza a kernel is a short description. This one adds two lists:

```
in a
in b
out c
body { @c = @a + @b }
```

The engine reads this text, writes the program for the card, and also computes the answer on the processor, to compare the
two. Radar ran it on 2026-12-27 in both ways of reading, then sent descriptions that a stranger could send: a call to the
operating system, a second instruction, a line that loads a file. The engine refused each one and named the word at fault.

So a shared Softanza kernel can be a text that a person reads in a minute, where the usual one is a compiled file. Three
things would make it ready to travel: a signature, a strict limit on the work that a description can ask for, and test inputs
with their expected answers.

## What it prepares for later

- **A small library of kernels**, each with its text, its proof and the cards on which its speed was measured.
- **A clear reason for each refusal.** Hugging Face can list the versions of a kernel and say why each one does not suit
  the machine. It is a good model for any program that chooses among several versions.
- **A path for learners** from Softanza's puzzles, in a browser, to the Stanford course.

## What we do

- Send to the GPU desk: the shareable form of a description, with Radar's test results.
- Look again by 2027-06-27, for the mandatory signatures.

## Sources

- [CS149, Fall 2025](https://gfxcourses.stanford.edu/cs149/fall25), Stanford University.
- Hugging Face, [Write kernels](https://huggingface.co/docs/kernels/builder/writing-kernels),
  [Quickstart](https://huggingface.co/docs/kernels/basic-usage) and
  [Kernels security](https://huggingface.co/docs/kernels/security).
- Helion, [Shipping Kernels with Hugging Face Kernels](https://helionlang.com/hf_kernels.html).
- First seen in a LinkedIn post by Aritra Roy Gosthipaty, 2026-12-24.
