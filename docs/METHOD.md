# Method -- how an entry is made

Every signal on this site is made the same way: read at its source, judged from Softanza's point of view,
written once for people and for programs, then signed and published. This page follows that path step by step,
and says why the radar highlights only a few signals each week.

## How it flows

```mermaid
flowchart TD
  S["Sources<br/>papers, releases, advisories,<br/>practices, the owner's links"] --> A["The watch's agent<br/>reads each one at its source,<br/>judges it, writes it"]
  A --> E["One entry, one file<br/>a page for people and<br/>data for programs"]
  E --> D["The weekly digest<br/>the owner reads the week"]
  E --> F["The signed feed<br/>this site, the bar,<br/>programs and apps"]
  E --> P["Proposals<br/>to the project each one concerns"]
```

- **One source, read in full,** starts every entry.
- **One file per entry** is where everything a reader sees comes from.
- **One signed feed** is generated from those files, so a page, a program and a notice in an application all say the
  same thing.

## What is watched

Anything in AI and software engineering that can change what Softanza builds, how it builds it, or how it protects the people who use it:

- **projects**: new libraries, languages, runtimes, agents, tools;
- **papers**: results that change how we think about programming, learning, models or safety;
- **features**: what AI companies and tool makers ship;
- **practices**: how teams and companies work, sell, charge and govern with AI;
- **security**: vulnerabilities, attacks and fixes, in models, agents, tool protocols and supply chains;
- **regulation and standards** that reach software like Softanza;
- **ideas** the author brings, as a link or a sentence.

## Six steps from a link to an entry

1. **Read it at the source.** Never a headline. A second-hand account is marked `confidence: reported`; a vendor's
   figure about its own product, `confidence: claimed`.
2. **Say what happened, without judging.** That is the `summary`, two or three sentences.
3. **Take a stance.** **Learn**, **adopt**, **correct** or **defend**; **watch** with a date to look again; or
   **decline** with the reason, kept so that nobody analyses it twice.
4. **Weigh it.** `relevance` says how much it touches Softanza. `level` says how much it asks of the reader.
   `urgent` is kept for a security issue that affects Softanza's users now.
5. **Write one sentence per audience.** A developer, a user, a learner and a maintainer need different sentences,
   and some of them need none. Write only the ones that are owed.
6. **Propose the work.** Each action names the area it concerns and says, verb first, what is proposed. The project
   it lands in decides how to do it, and whether.

## The entry's page

````markdown
# <title>

```json
{ the data block: see docs/FEED.md }
```

## What happened
## Why it matters to Softanza
## What we do
## Sources
## Corrections          (only when the entry has been corrected)
````

The narrative may be longer than the data, never different from it.

## Corrections

- **In place.** An entry is corrected where it stands, and its `updated` field takes the day.
- **Never silently.** A line under **Corrections** says what changed and who found it.
- **Never deleted.** A wrong entry becomes `superseded` by its replacement.

## What never goes into this repository

This repository is public. So it never holds:

- a private person's name, a client, or anything about either;
- anything said in a private conversation, unless its author asked for it to be published;
- a key, a token, a password, or a path on the machine that runs the desk;
- a source that was not read, a date that was not checked, or a quotation longer than a short phrase;
- a vendor's figure presented as Softanza's own measurement.

## The week

- **Survey.** Once a week the desk reads its sources (`docs/SOURCES.md`) and the author's links (`inbox/LINKS.md`).
- **Write.** It writes the week's entries and a digest (`digests/YYYY-Www.md`), then regenerates the feed.
- **Follow one instruction.** `docs/WEEKLY.md` is the exact instruction a scheduled run follows.
- **Depth beats breadth.** Four entries read properly are worth more than twenty headlines.

## The monthly reading of AI jobs

Once a month the desk reads what employers ask for in AI jobs, and writes one entry, "AI jobs in the Gulf,
<month>".

- **Why.** Job ads show what companies need, in their own words. The reading lets Softanza name what it already
  builds in the words a buyer uses, and choose which courses its learning system, Zindara, offers next.
- **What it may change.** Words and courses. A change of direction is proposed to the author and decided by them.
- **The grid.** Five demands, first named by a practitioner reading Gulf AI ads in December 2026: engineers who work
  at the customer's site; serving large models at a known cost; GPU platforms with quotas and a cost per product;
  governance written as code; agents connected to company systems with declared tool permissions. One control:
  roles that ask only for writing prompts. A demand is added when the ads show a new one.
- **Where.** Saudi Arabia, the United Arab Emirates, and remote roles open to the region, read on job boards whose
  terms allow automated reading, chiefly employers' own career boards published as open data. A board whose terms
  forbid automated reading is read by a person, by hand.
- **How.** Each ad is counted once, under every demand its title and description name. The entry lists the boards,
  the dates, the count for each demand and the month before, and links a sample of the ads.
- **The tool.** `tools/jobs.haro` reads the boards listed in `tools/jobs-boards.txt` and prints the counts; the
  postings it reads stay beside the desk and are never published.
- **Three questions close every reading.** What Softanza already does, in the market's words. What it learns while
  keeping its own direction. What it teaches next.

## The radar shows every signal and highlights a few

- **A signal stands in the slice of the part that acts on it:** the layer of the area its actions name, and the
  layer of its first project when it carries no action.
- **Every signal of the week is drawn.** The dots shrink as the week fills, so that none touches another.
- **Seven stand out at first,** set by `watch.radar_limit` in `radar.yaml`; a field beside the radar's title lets the reader
  type any number, and the browser remembers it. The others stay in place, faded.
- **Chosen in a fixed order:** what a signal asks of its reader (to do now, to do, to consider, to know), then how
  much it touches Softanza, then the newest.
- **Nothing is hidden.** Every signal of the week stays in the list beside the radar, in All signals, in the digest
  and in the feed.
- **The reason is attention.** A few bright dots say where to look first; the faded ones show how much else the
  week held, each in its place.