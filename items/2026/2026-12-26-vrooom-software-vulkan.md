# VROOOM: Google's Vulkan driver that runs on the processor

```json
{
  "id": "2026-12-26-vrooom-software-vulkan",
  "date": "2026-12-26",
  "title": "VROOOM: Google's Vulkan driver that runs on the processor",
  "kind": "release",
  "summary": "Google has published VROOOM, a driver written in Rust that carries out Vulkan graphics and computing work on the ordinary processor, with no graphics card. Vulkan is the common language programs use to give work to a graphics card. The driver targets 64-bit Linux and Android, covers a wide part of Vulkan 1.4, ray queries and geometry shaders included, and draws pictures of up to 8192 by 8192 points. The repository was opened on 2026-12-12 and changes every day. Official certification by Khronos, the body behind Vulkan, is on its list of next steps, and until then the driver reports its certified version as 0.0.0.0. Its main use for Softanza is in tests: a driver of this kind lets a machine without a graphics card run the same graphics programs and compare their answers.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza's GPU tests check the path without a graphics card on machines that lack one. A software driver would let those machines run the graphics programs themselves, and would open the Linux part of the platform tests without buying hardware.",
    "developer": "Use a software driver to check that answers are right, and a real graphics card to measure speed. When your program lists the devices, read the type of each one, so that a software driver is chosen on purpose.",
    "learner": "A graphics card and a processor can carry out the same instructions. The card is faster because it does thousands of small operations at once; the processor gives the same kind of answer, more slowly."
  },
  "areas": ["gpu", "softanza", "testoor"],
  "domains": ["code", "devices"],
  "concerns": ["correctness", "cost", "speed"],
  "actions": [
    {"area": "stzlib.gpu", "do": "weigh a software Vulkan driver under Linux as one more machine for the GPU guards, and name a device of software type as such, so that it is chosen on purpose and never timed as a graphics card", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "VROOOM, the repository", "url": "https://github.com/google/vrooom", "by": "Google", "read": "2026-12-26"},
    {"title": "VROOOM, Architecture and Design Document", "url": "https://github.com/google/vrooom/blob/main/docs/DESIGN.md", "by": "Google", "read": "2026-12-26"}
  ],
  "review_by": "2027-03-26",
  "tags": ["vulkan", "software-rendering", "rust", "gpu", "testing"]
}
```

## What happened

A program that draws in three dimensions, or computes on a graphics card, usually speaks to the card through a common
language such as **Vulkan**. A **driver** receives these orders and has them carried out. VROOOM is a driver whose
worker is the ordinary processor. A program that uses Vulkan can run on it unchanged.

It translates each small graphics program, called a **shader**, into instructions for the processor while the
application runs, and shares the picture among the processor's cores in small squares.

| point | what the documents say |
|---|---|
| systems | 64-bit Linux and Android |
| language | Rust, with a little C for the connection to the screen |
| coverage | a wide part of Vulkan 1.4, with geometry shaders and ray queries; pictures up to 8192 by 8192 |
| certification | planned; the driver reports version 0.0.0.0 until Khronos certifies it |
| licence | Apache 2.0 |

**It joins an existing family.** SwiftShader, also from Google, and Lavapipe, from the Mesa project, already run Vulkan
on the processor. VROOOM's own scripts compare it with Lavapipe. The benchmark scripts are in the repository, and
publishing results is among the next steps the authors list.

**Two security modes.** The usual build is made for programs you trust. A second build, named `hardened`, adds checks on
memory and on endless loops, for shaders that come from strangers.

## Why it matters to Softanza

**Right answers can be tested without a graphics card.** Softanza's GPU programs also have a reader on the processor,
which serves as the reference. A software driver adds an independent witness: the same shader, translated by other
people's code. Where the two disagree, one of them has an error to find.

**Speed is measured on real cards.** A software driver says how long the processor takes. Softanza decides between card
and processor from measured times, so the two kinds of device must keep separate names.

**A software driver may already be present.** Linux systems often install one with their graphics packages. A program
that takes the first device in the list can receive it unknowingly.

## What we do

- Radar proposes to the GPU desk a trial on Linux with a software driver, starting with an established one, and a clear
  name for devices of this type.
- Look again by 2027-03-26, for certification and published measurements.

## Sources

- Google, [VROOOM](https://github.com/google/vrooom), with its
  [design document](https://github.com/google/vrooom/blob/main/docs/DESIGN.md), read on 2026-12-26.
