# Jon's Arm Reference, a searchable website listing the instructions and system registers of 64-bit Arm processors, closes on December 4, 2026 at the request of Arm; a reference a project depends on is safest taken from the maker's own published documents

```json
{
  "id": "2026-11-28-arm-reference-takedown",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "Jon's Arm Reference, a searchable website listing the instructions and system registers of 64-bit Arm processors, closes on December 4, 2026 at the request of Arm; a reference a project depends on is safest taken from the maker's own published documents",
  "kind": "practice",
  "summary": "Jon's Arm Reference (arm.jonpalmisc.com) is a website that lets programmers search the documentation of Arm processors: every instruction of AArch64, their 64-bit instruction set (the basic instructions and the groups SIMD, SVE and SME, which compute on many numbers at once), and the system registers, the processor's own settings, of the Armv8-A and Armv9-A generations, in both 64-bit and 32-bit mode. Its author announces that it will close on December 4, 2026, after the lawyers of Arm, the company that designs these processors, asked for it to be taken down. He is looking for a way to keep its links working. The site states neither a licence nor where its data comes from.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A reference that someone else builds from a company's documentation can disappear when the company asks. In code and in documents, link the company's own pages, and save a copy of the version you used.",
    "maintainer": "Softanza's machines run on processors of two families, x86-64 and arm64, and its tools cite the documents that describe those processors. Citing the maker's own published documents, with their version, keeps a citation valid when a copy on another website closes."
  },
  "areas": ["harobanda", "softanza"],
  "domains": ["code", "society"],
  "concerns": ["sovereignty", "clarity"],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Jon's Arm Reference", "url": "https://arm.jonpalmisc.com/", "by": "Jon (jonpalmisc.com)", "read": "2026-11-28"}
  ],
  "review_by": "2026-12-05",
  "tags": ["arm", "aarch64", "documentation", "licensing", "references"]
}
```

## What happened

Arm is a company that designs processors used in most phones and in many computers. Every processor understands a
fixed list of instructions, its instruction set; AArch64 is the 64-bit instruction set of Arm processors. A processor
also has system registers: small storage places that hold its settings and report its state.

Jon's Arm Reference, at arm.jonpalmisc.com, is a website that lets a programmer search these for the Armv8-A and
Armv9-A generations of Arm processors. It lists all the instructions, in four groups: the basic ones, and SIMD, SVE and
SME, which compute on many numbers at once. It lists the system registers in both 64-bit mode (AArch64) and 32-bit mode
(AArch32), and every page has a search box. Its front page now announces that the site will close on December 4, 2026,
after Arm's lawyers asked for it to be taken down. Its author is looking for a way to keep saved links and other
websites' links to it working. The page states neither a licence nor where its data comes from.

## Why it matters to Softanza

Softanza's machines run on processors of two families, x86-64 (most desktop and server processors) and arm64 (Arm's
64-bit processors). Its engine and tools are checked against the documents that describe those processors. A copy of
a company's documentation, kept on another person's website for convenience, can close when the company asks, and
every link to it stops working at the same time. Softanza cites the company's own published documents, with the
version it read, so that a citation stays valid whatever happens to a copy.

## What we do

- Learn; check on 2026-12-05 whether the site closed and whether its links were kept.

## Sources

- Jon, [Jon's Arm Reference](https://arm.jonpalmisc.com/), its front page read 2026-11-28.
