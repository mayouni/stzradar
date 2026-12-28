# llm.asm runs the small AI model Qwen3-0.6B from 17,252 lines of x86-64 assembly, as a 14.7 KB Linux program with no libc and as a 24 KB kernel that starts the computer by itself; it states faster text generation than llama.cpp on the same processor

```json
{
  "id": "2026-11-26-llm-asm-bare-metal",
  "date": "2026-11-26",
  "updated": "2026-12-28",
  "title": "llm.asm runs the small AI model Qwen3-0.6B from 17,252 lines of x86-64 assembly, as a 14.7 KB Linux program with no libc and as a 24 KB kernel that starts the computer by itself; it states faster text generation than llama.cpp on the same processor",
  "kind": "release",
  "summary": "llm.asm (MIT licence, published by alesha-pro on November 25, 2026) runs Qwen3-0.6B, a small AI language model, in assembly, the programming language closest to the processor's own instructions. It carries every computing step the model takes to produce one word, in all its 28 layers, and the tokenizer that cuts text into the pieces the model reads. It comes in two forms. The first is a Linux program of 14,712 bytes that calls the operating system directly and uses no libc, the standard library most programs rely on. The second is a kernel of 24,252 bytes, a program that runs the computer with no operating system beneath it; GRUB, the program that starts a computer, loads it, and it starts in 74 to 94 ms. A Python script converts the published model once into a file of 613.66 MiB in Q8_0, a format that stores each number in 8 bits. On an AMD EPYC 7642 processor the author measures 20.70 tokens (pieces of text) generated per second on one thread and 125.86 on 40. He states 18 to 36% faster generation than llama.cpp, a widely used program for running models, in the same format. llm.asm reads the prompt one token at a time, where llama.cpp reads it in groups. The kernel reaches 134.9 tokens per second in a virtual machine. Its output matches PyTorch, a reference library for AI models, on 64 of 64 tokens. The figures are the author's own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A small model needs very little software beneath it: the computing steps of the model, a tokenizer, threads and memory. The program around the model's numbers (its weights) can be a few kilobytes; the weights stay hundreds of megabytes. A speed comparison holds only when both programs read the prompt the same way.",
    "maintainer": "Harobanda, Softanza's operating system, declares the machine an application runs on. llm.asm shows how small that machine can be when its one job is a model of 0.6 billion parameters: 24 KB of kernel, and under a tenth of a second to start. That gives Harobanda a smallest size to measure its own system image against."
  },
  "areas": ["harobanda", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "sovereignty", "cost"],
  "actions": [
    {"area": "harobanda", "do": "take llm.asm's figures as the smallest reference for a machine that only runs a small model: build a Harobanda system image that runs Qwen3-0.6B in Q8_0 and measure, on the same virtual machine, the image's size without the model's weights, its time from start to the first token, and its generation speed on one core and on every core, beside llm.asm's kernel", "state": "routed", "dates": {"proposed": "2026-11-26", "routed": "2026-11-26"}}
  ],
  "status": "routed",
  "confidence": "reported",
  "sources": [
    {"title": "llm.asm", "url": "https://github.com/alesha-pro/llm.asm", "by": "alesha-pro", "read": "2026-11-26"},
    {"title": "Tiny assembly LLM runs without Linux or libraries", "url": "https://digitalqazaqstan.com/tiny-assembly-llm-runs-without-linux-or-libraries/", "by": "Alexandr Pavlenko, Digital Qazaqstan", "read": "2026-11-26"}
  ],
  "review_by": "2027-02-26",
  "tags": ["assembly", "bare-metal", "inference", "qwen3", "quantization", "small-models", "unikernel"]
}
```

## What happened

A developer publishing as alesha-pro released llm.asm on GitHub on November 25, 2026, under the MIT licence, which
lets anyone use and change the code. It is 17,252 lines of x86-64 assembly. x86-64 is the instruction set of most
desktop and server processors, and assembly is the programming language that maps almost directly to those
instructions. The code is built with NASM and ld, an assembler and a linker that turn it into a program. It runs
Qwen3-0.6B, a small language model published by Qwen, a team at the Chinese company Alibaba. It carries every
computing step the model takes to produce one word (its forward pass) through all 28 layers, with the named parts of
the model's design: grouped-query attention, QK-Norm, RoPE and SwiGLU. It also carries its own BPE tokenizer, the
part that cuts text into the pieces, called tokens, that the model reads.

- **On Linux, with no libraries.** A program of 14,712 bytes calls the operating system directly, with `clone()` and
  `futex()` for its threads. It uses no libc, the standard C library most programs rely on.
- **With no operating system.** A kernel of 24,252 bytes runs the computer by itself. GRUB, the program that starts a
  computer, loads it through Multiboot, a standard way to hand a kernel the files it needs. The kernel prepares the
  processor's memory and its 64-bit mode and fast vector instructions (paging, long mode and AVX2). It shows text on
  the screen in 80 columns by 25 lines (VGA text), reads a PS/2 keyboard and talks through the COM1 serial port, an old
  and simple connector for text. The model's weights are loaded as Multiboot modules. It starts in 74 to 94 ms. It was
  tested in virtual machines, programs that imitate a whole computer: QEMU with KVM, and Proxmox.
- **The weights.** A Python script converts the model as published on Hugging Face, a site that hosts AI models, once
  into a Q8_0 file of 613.66 MiB. Q8_0 stores each of the model's numbers in 8 bits, in blocks that share one scale.
- **A trainer.** A third program of 32,944 bytes trains a small GPT, a model of the same family as Qwen, from the
  start on TinyShakespeare, a small collection of Shakespeare's text.

The author's measures, on an AMD EPYC 7642 processor, a prompt of 34 tokens and 64 generated tokens, averaged over
three runs:

| run | tokens per second |
|---|---|
| Linux program, 1 thread | 20.70 |
| Linux program, 40 threads | 125.86 |
| kernel in a virtual machine under KVM | 134.9 |
| kernel in a Proxmox virtual machine, Xeon E5-2670 v3 | 55.4 |

The README, the project's front page, states 18 to 36% faster generation (decoding) than llama.cpp on the processor in
Q8_0. llama.cpp is a widely used program for running models on ordinary computers. The README notes that llama.cpp
reads the prompt in groups of tokens, where llm.asm reads it one token at a time. The author compared llm.asm with
PyTorch, a reference library for AI models, at full 32-bit precision. The scores the two give to each possible next
token (logits) agree at a cosine of 0.9996517, where 1 would mean the same. When each always takes its highest-scored
token, the two produce the same 64 of 64 tokens.

**Update, 28 December 2026.** The project now drives an NVIDIA card, and its licence changed on December 19, 2026: read
[the new entry](2026-12-28-llm-asm-writes-its-own-apps.md). The MIT licence named above is the one of the first versions.

## Why it matters to Softanza

Harobanda is Softanza's operating system: it declares the machine an application runs on, and runs Softanza's small
models on the machine that holds the data. llm.asm sets a clear smallest size for a machine whose single job is one
small model: a kernel of 24 KB, a start in under a tenth of a second, and a generation speed measured against
llama.cpp on the same processor. The weights stay the large part, at more than 600 MiB, and that is where a small
machine's memory goes. The numbers give Harobanda a reference to measure its own system image against, on the same
virtual machine.

## What we do

- Route to Harobanda: a Harobanda system image that runs Qwen3-0.6B in Q8_0, measured beside llm.asm's kernel for
  image size without the weights, time from start to the first token, and generation speed on one core and on all.
- Look again by 2027-02-26.

## Sources

- alesha-pro, [llm.asm](https://github.com/alesha-pro/llm.asm), its README and commits, read 2026-11-26.
- Alexandr Pavlenko, [Tiny assembly LLM runs without Linux or libraries](https://digitalqazaqstan.com/tiny-assembly-llm-runs-without-linux-or-libraries/),
  Digital Qazaqstan, November 26, 2026, read 2026-11-26. Both were read through a summarising reader. All figures are
  the author's own.
