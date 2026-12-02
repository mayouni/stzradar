# Modular opens the whole MAX source under two licences: what Softanza learns from the code and from the licence

```json
{
  "id": "2026-12-02-modular-max-source-available",
  "date": "2026-12-02",
  "title": "Modular opens the whole MAX source under two licences: what Softanza learns from the code and from the licence",
  "kind": "release",
  "summary": "Modular, now part of Qualcomm, published the rest of MAX, its stack for running AI models on CPUs and GPUs: the graph compiler, the runtime and the hardware backends for NVIDIA, AMD, Apple Silicon and CPUs. Release 26.7 adds an eager mode, in which an operation declared once runs immediately for development or inside a compiled model for production, through the same code; on a slice of Gemma 4 31B the first token comes in about 30 seconds eagerly against 110 seconds compiled. Moving operations that went through the CPU onto the GPU made prefill 2.6 times faster for Qwen and GLM models. The kernels, models, serving code and Python interfaces stay under Apache 2.0; the compiler, runtime and backends come under a new MAX License that allows free commercial use, limits the publication of modified source to forks that contribute back, asks commercial hosted services to show a Modular Accelerated mark, and forbids feeding MAX to an AI system to produce a replacement for it, while allowing AI tools to read, analyse and explain it.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Two lessons. In technology: one operation declared once and run two ways, the count of trips through the CPU, the model file mapped into memory, and a short file of rules for agents in each part of the code. In business: MAX sets each file's licence in its header, opened its stack in five announced steps over three years, and gives partners a voice in the project in exchange for engineering, compute or models. Softanza stays free inside, under MIT, as ruled on 2026-10-24; these levers serve the products built on it, in their own repositories.",
    "learner": "Source available means the code can be read, but its licence sets conditions an open source licence does not, here on publishing modified copies. A graph compiler turns a model's operations into optimised code for a given chip; the runtime executes it. Eager mode runs each operation as soon as it is called, which is slower but quicker to test."
  },
  "areas": ["softanza"],
  "domains": ["code", "models"],
  "concerns": ["sovereignty", "speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "count the trips through the CPU in one prefill and one decoded token of the neural GPU path (the class of change that gave MAX 2.6 times faster prefill), and measure the model loader with the file mapped into memory against the file read whole, keeping the hash check", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "haro", "do": "weigh three forms from Mojo 1.2 for Haro: a match statement whose compiler checks that every case is handled, the same match at compile time over types, and a constraint that states its own message when it fails", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "softanza", "do": "Central: weigh, for the estate, a short rules file for agents in each part of a repository, naming the invariants to preserve and the review guide to cite, as MAX does for its compiler and runtime; and the reading rule for MAX: Softanza's agents read, analyse and explain the MAX-License files, take reusable code only from the Apache 2.0 files with their notice, and write no Softanza part that replaces MAX from them", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "stz-business", "do": "write how the products built on Softanza can use the licence levers MAX uses: a licence named in each file's header, an opening in announced steps, a mark shown by commercial hosted services, and a partner programme where engineering, compute or models earn a voice in the roadmap; and weigh a conformance mark, earned by passing Softanza's guards, as the way an MIT project keeps one compatible version without restricting its code", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "MAX is now source available and open to everyone", "url": "https://www.modular.com/blog/max-license", "by": "Modular", "read": "2026-12-02"},
    {"title": "Modular 26.7: Opening up MAX", "url": "https://www.modular.com/blog/26-7", "by": "Modular", "read": "2026-12-02"},
    {"title": "modular/modular, the MAX source", "url": "https://github.com/modular/modular/tree/main/max", "by": "Modular", "read": "2026-12-02"},
    {"title": "MAX License (Licenses/MAX_LICENSE, last modified 2026-10-21)", "url": "https://github.com/modular/modular/blob/main/Licenses/MAX_LICENSE", "by": "Modular", "read": "2026-12-02"},
    {"title": "Modular AI Tool Use Policy", "url": "https://github.com/modular/modular/blob/main/AI_TOOL_POLICY.md", "by": "Modular", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["modular", "max", "mojo", "licensing", "source-available", "graph-compiler", "business"]
}
```

## What happened

Modular, a company now part of Qualcomm, published on 2026-10-22 the rest of the source of MAX, its software for
running AI models on processors and graphics cards. The new parts are the graph compiler, which turns a model's
operations into optimised code for a given chip, the runtime, which executes that code, and the hardware backends for
NVIDIA, AMD, Apple Silicon and CPUs. The kernels, models, serving code and Python interfaces were already open under
Apache 2.0, and the Mojo compiler since August 2026. The source carries the code of every layer, from the language to
the hardware.

**Release 26.7, the same day:**

- **Eager mode.** An operation is declared once. Called directly on a tensor it runs at once; placed inside a model it
  is compiled with the rest. Both go through the same code, so what is tested is what ships. On a slice of Gemma 4 31B
  the first token comes in about 30 seconds eagerly, against about 110 seconds compiled.
- **Faster prefill.** Prefill is the model's reading of the prompt before it writes. Several operations that went
  through the CPU now stay on the GPU, which made prefill 2.6 times faster for Qwen and GLM models.
- **Decision models**, small models that classify a request in one pass, served on their own endpoints.
- **Mojo 1.2** adds a match statement whose compiler checks that every case is handled, the same match at compile
  time over types, and constraints that state their own message when they fail.

**The code is written for agents too.** Each large part, the compiler, the runtime, the scheduler, carries a short
file of rules for coding agents: the invariants to preserve (for example, that freed GPU memory waits for the stream
still reading it), the skill to call before an edit, and a review guide that cites those rules. The project's AI
policy asks for a human who reviews every change, a trailer naming AI help, and changes under about 100 lines.

**Two licences, set file by file.** Each source file names its licence in its header.

| part | licence | what it allows |
|---|---|---|
| kernels, models, serving, Python interfaces, Mojo | Apache 2.0 with LLVM exception | use, change and redistribute freely, with the notice |
| graph compiler, runtime, hardware backends, the distributed binaries | MAX License | free commercial use and products of any licence on top; modified source published only in a fork that contributes back; distribution in compiled form |

The MAX License adds three conditions. A company selling a hosted training or inference service built on MAX shows the
Modular Accelerated mark, with Modular's written approval. MAX may collect usage data, which Modular owns. And no part
of MAX may serve as training data or input to an AI system that produces a replacement for MAX; reading, analysing,
improving or explaining MAX with AI tools stays allowed. Modular gives fragmentation, many incompatible versions of
one platform, as the reason for choosing this licence over Apache 2.0 alone, and names LLVM as the model: many
companies building on one shared code base.

**A partner programme.** Hardware makers, model labs and data centres that contribute engineers, compute or early
models get a voice in governance and conformance, input into the roadmap, priority for their contributions, ownership
of their hardware backend, and more permissive licence terms.

## Why it matters to Softanza

**In technology.** Softanza's engine runs models on the GPU of any vendor, and its kernels already have a reference
that runs on the processor. Four lessons apply:

| MAX does | Softanza applies it to |
|---|---|
| one operation, run eagerly or compiled, through the same code | the reference and the GPU kernel kept as one declaration with two runs |
| keeps operations on the GPU to avoid trips through the CPU | a count of those trips in each prefill and each decoded token |
| maps its executable format into memory and versions it | the model loader, measured mapped against read whole, keeping the hash check |
| a rules file for agents in each part of the code | the estate's own agent notes, one per part, naming what to preserve |

**In business.** Softanza is free inside, under MIT, as the author ruled on 2026-10-24, and the products built on it
live in their own repositories under their own licences. MAX shows the levers a company uses around an open core: the
licence named in each file, an opening in announced steps (the standard library in 2024, kernels and serving in 2025,
the compiler and the runtime in 2026), a mark that credits the platform in every commercial hosted service, and a
partner programme that trades a voice in the project for engineering, compute or models. For an MIT project the same
goal, one compatible version, is reached through a name: a conformance mark that a version earns by passing
Softanza's guards, while the code stays free.

**The reading rule.** Softanza's agents read, analyse and explain the MAX-License files, which the licence allows.
Reusable code comes only from the Apache 2.0 files, with their notice. No Softanza part that replaces MAX is written
from the MAX-License files.

## What we do

- Send to the intelligence part of Softanza's library: count the CPU trips in prefill and decoding, and measure the
  model loader with the file mapped into memory.
- Send to Haro: weigh the checked match, the compile-time match and the constraint with its own message.
- Send to Central: weigh a rules file for agents in each part of a repository, and record the reading rule for MAX.
- Send to Softanza's business desk: write how the products built on Softanza can use these licence levers, and weigh
  a conformance mark for Softanza itself.
- Look again by 2027-03-01.

## Sources

- Modular, [MAX is now source available and open to everyone](https://www.modular.com/blog/max-license), 2026-10-22.
- Modular, [Modular 26.7: Opening up MAX](https://www.modular.com/blog/26-7), 2026-10-22.
- Modular, [the MAX source](https://github.com/modular/modular/tree/main/max), with the
  [MAX License](https://github.com/modular/modular/blob/main/Licenses/MAX_LICENSE) and the
  [AI Tool Use Policy](https://github.com/modular/modular/blob/main/AI_TOOL_POLICY.md), read on 2026-12-02.
