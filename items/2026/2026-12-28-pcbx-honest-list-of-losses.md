# A converter for circuit boards that tells you what each conversion loses

```json
{
  "id": "2026-12-28-pcbx-honest-list-of-losses",
  "date": "2026-12-28",
  "title": "A converter for circuit boards that tells you what each conversion loses",
  "kind": "release",
  "summary": "pcbx.tools, by a Lithuanian company, opens the design files of electronic circuit boards in the browser and converts them from 50 formats to 33. It is free, and it needs no installation. Its builders say they tested it on 200,000 projects found on the internet. Three of its ideas serve any software that reads and writes files: one precise model in the middle, a list of losses shown before the download, and a proof by return trip, where the result is opened in the other program, saved, read again and compared with the original. The post announces 1,650 routes; the service's own list marks 1,362 of them as available. Files travel to the company's server, so confidential boards deserve another way.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "user", "maintainer", "learner"],
  "notice": {
    "user": "Handy for an old board or a public project. Your file goes to a server for up to 7 days, and anyone who holds the link of your job can open it. Keep a client's confidential board on your own machine.",
    "developer": "When your program exports a file, say in the same breath what stays behind. Then read your own export again and compare it with the source.",
    "maintainer": "Softanza writes tables, graphs and diagrams in many formats. Each writer could carry its list of losses and its return trip test.",
    "learner": "Converting a file is like translating a text. Some words exist in one language only. A good translator tells you which ones."
  },
  "areas": ["softanza", "testoor", "studio"],
  "domains": ["data", "devices"],
  "concerns": ["trust", "correctness", "sovereignty"],
  "actions": [
    {"area": "softanza", "do": "weigh a list of losses for each writer of tables, graphs and diagrams, and a return trip test: write, read again, compare with the source", "state": "routed", "dates": {"proposed": "2026-12-28", "routed": "2026-12-28"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "pcbx.tools", "url": "https://pcbx.tools/", "by": "UAB DANNIE LT", "read": "2026-12-28"},
    {"title": "How pcbx.tools recognizes PCB formats and verifies conversions on real CAD tools", "url": "https://pcbx.tools/guides/how-pcbx-recognizes-and-verifies-pcb-designs", "by": "UAB DANNIE LT", "read": "2026-12-28"},
    {"title": "Conversion capabilities, the list read by programs", "url": "https://pcbx.tools/capabilities.json", "by": "UAB DANNIE LT", "read": "2026-12-28"},
    {"title": "Privacy", "url": "https://pcbx.tools/privacy", "by": "UAB DANNIE LT", "read": "2026-12-28"}
  ],
  "review_by": "2027-06-28",
  "tags": ["file-formats", "conversion", "round-trip", "electronics", "pcb", "kicad", "interoperability"]
}
```

## What happened

A **PCB** is the green board that carries the parts of an electronic device. Engineers draw it with programs such as KiCad,
Altium or Allegro, and each program keeps its own file format. A board drawn in one is hard to open in another.

Sergey Zorin presents **pcbx.tools**, a free website that reads 50 of these formats and writes 33. You drop a file, see the
drawing, and download it for your own program. The team says it tested the tool on 200,000 projects downloaded from the
internet.

## Three ideas worth keeping

**1. One model in the middle.** Connecting 50 formats to 33 one by one would need 1,650 converters. The team wrote 50 readers
and 33 writers around one common model. Lengths are kept there as whole numbers, so that a line and its neighbour still touch
after the conversion.

**2. An honest list of losses.** Beside each output format, the site says what will stay behind. For KiCad to Gerber, the
format of factories, the schematic sheets, the design rules and the freedom to edit stay behind. The person decides with open
eyes.

**3. The proof by return trip.** The guide describes a loop: the converted board is opened in the other program, saved by that
program, read again, and compared pin by pin with the original. Each difference becomes a permanent test. The guide gives the
reason in one sentence: a converter that checks itself only with its own reader can hide its faults for years.

## Reading the numbers

- **1,650 routes** is 50 multiplied by 33. The list that the site publishes for programs marks 1,362 as available and 288 as
  unavailable.
- **"Every program on earth"** is enthusiasm. Fifty formats is already remarkable.
- **The 200,000 projects** come from the internet. The post leaves open under which licences they were gathered, and a reader
  asked about it.
- Radar read the site and its published lists, and sent no file.

## Your files, and where they go

The site's privacy page is clear, and worth reading before the first upload:

- the file is sent to the company's server, and deleted after 7 days, or earlier at your request;
- a job link works like a key: whoever holds it can open your files;
- choosing a translation sends the notes of all sheets to an outside AI service, including the sheets you left out of the
  printing.

Several engineers asked for a version that runs on their own machine. KiCad, which is free, opens Altium files by itself on
your computer.

## Why it matters to Softanza

Softanza writes the same table as CSV, JSON or HTML, and the same diagram for several tools. A colour, a direction or a type
may stay behind on the way. Two habits from this tool would make these writers more trustworthy:

- each writer **names what it leaves behind**, in a form that a person reads and a program can test;
- each writer has its **return trip test**, with difficult cases: a separator inside a cell, a line break, an empty cell, a
  number that is really a code, such as 007.

Softanza's maps already do the first: they count the names they could not place on the drawing.

## What it prepares for later

- **Leaving a program freely.** People trust a tool more easily when they know how to take their work out of it, whole. This
  matters for a school, a company or an administration that keeps its files for twenty years.
- **Agents that convert files.** An agent that receives a list of losses can warn its user before acting.
- **Boards for our own devices.** When a small machine is designed with partners who use other programs, a common model and a
  check of every connection avoid costly mistakes at the factory.

## What we do

The list of losses and the return trip test go to the library's general desk as a proposal.

## Sources

- [pcbx.tools](https://pcbx.tools/), UAB DANNIE LT
- [How it recognizes formats and verifies conversions](https://pcbx.tools/guides/how-pcbx-recognizes-and-verifies-pcb-designs)
- [The published list of routes](https://pcbx.tools/capabilities.json)
- [Privacy](https://pcbx.tools/privacy)
- [The post of Sergey Zorin](https://www.linkedin.com/posts/sfzorin_we-downloaded-200000-pcb-projects-from-the-share-7543060167832141824-aUNE/), 27 December 2026
