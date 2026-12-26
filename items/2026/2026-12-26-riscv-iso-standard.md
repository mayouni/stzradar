# RISC-V, the open processor language, is approved as an international standard

```json
{
  "id": "2026-12-26-riscv-iso-standard",
  "date": "2026-12-26",
  "title": "RISC-V, the open processor language, is approved as an international standard",
  "kind": "release",
  "summary": "The countries that vote in ISO/IEC JTC 1, the international committee for computing standards, approved the two RISC-V manuals without an objection. RISC-V International announced it on 11 December 2026 and says that both will soon be published as ISO/IEC 26791, free to read. RISC-V is an instruction set: the list of basic orders that a processor understands, and that every program is finally translated into. Anyone may build a processor that follows it. The approval changes the papers and leaves the processors as they are: a public buyer can now ask for RISC-V by the name of an international standard.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Harobanda's machine file already accepts RISC-V, and a declared RISC-V core was proven in simulation. A declaration can now cite an international standard and its edition.",
    "developer": "Your code and your compiler stay the same. For a public tender or a long-lived device, note which edition of the manuals and which extensions your chip follows.",
    "user": "An open instruction set means that several makers can build processors for the same programs. The standard makes this choice easier to ask for in a contract.",
    "learner": "An instruction set is an agreement between those who make processors and those who write programs. The RISC-V manuals are free, so you can read the whole agreement."
  },
  "areas": ["harobanda", "harobanda-edge"],
  "domains": ["devices", "society"],
  "concerns": ["sovereignty", "trust"],
  "actions": [
    {"area": "harobanda", "do": "weigh, for a declared RISC-V processor, one clause that names the edition of the manuals it follows, so that the ISO/IEC number can be cited once the two parts are published", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards", "url": "https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/", "by": "RISC-V International", "read": "2026-12-26"},
    {"title": "IEEE 1754-1994, a 32-bit microprocessor architecture", "url": "https://standards.ieee.org/ieee/1754/2327/", "by": "IEEE", "read": "2026-12-26"}
  ],
  "review_by": "2027-06-26",
  "tags": ["risc-v", "standards", "open-hardware", "procurement", "instruction-set"]
}
```

## What happened

A processor understands a fixed list of basic orders: add two numbers, read a value from memory, jump to another place in
the program. This list is its **instruction set**. Most computers use one that belongs to a company. RISC-V began at a
university, and anyone may build a processor that follows it.

The two RISC-V manuals went to a vote in ISO/IEC JTC 1, where each country has one vote. Both were approved by all, without
comments. They will carry these names:

| number | what it describes | who uses it |
|---|---|---|
| ISO/IEC 26791-1 | the orders open to every program | compilers and ordinary programs |
| ISO/IEC 26791-2 | the orders kept for the system | operating systems |

RISC-V International says that publication will follow soon, and that the manuals stay free to read.

## What it changes

- **For a buyer.** Rules for public purchases often require an international standard. A tender can now name one.
- **For long-lived machines.** A car, a train or a medical device is maintained for 10 to 30 years. A numbered text gives all
  makers the same reference for that time.
- **For a programmer.** Processors, compilers and programs work as before.

A standard describes the orders. The tested compilers, the certified operating systems and the proof that a chip follows the
text are separate work, done by others.

**An older case is worth knowing.** RISC-V International calls it the only instruction set approved as an international
standard. In 1994, IEEE, the engineers' association, approved a standard for a 32-bit processor architecture, based on
SPARC, and withdrew it in 2001. A standard helps an instruction set when people continue to build with it.

## Why it matters to Softanza

**Choice below the operating system.** Softanza lets an owner hold the whole solution, down to Harobanda, its operating
system. An open instruction set continues this one level lower: the same program can run on processors from several
makers.

**A declaration can cite it.** In Harobanda, a machine is described in a text file, and RISC-V is one of the processors that
file accepts. Softanza's hardware study also described a small RISC-V core in such a file, built it in simulation, and saw
the core report itself as declared. Naming the edition of the manual would tell a reader, and a buyer, exactly which text
the core follows.

## What we do

- Radar proposes to Harobanda one clause for the edition of the manuals.
- Look again by 2027-06-26, when the two parts should be in ISO's catalogue.

## Sources

- RISC-V International,
  [RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards](https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/).
- IEEE, [Standard 1754-1994](https://standards.ieee.org/ieee/1754/2327/), withdrawn.
