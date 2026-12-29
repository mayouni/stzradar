# Softanza Radar

**Softanza Radar: a weekly watch on what is changing in AI and software engineering, read from Softanza's point of view,
with a signed feed that any program can read.**

**Open it: [mayouni.github.io/stzradar](https://mayouni.github.io/stzradar/)**

Radar is open source and part of the Softanza Agentic Harness, the layer that builds the platform and keeps watch
over it: any project can adopt it to run its own radar. The site shows the week on a radar whose slices are the
layers of Softanza, and, under In Softanza, the whole platform as a stack of layers and a grid of domains. Every earlier week
stays one click away, and Trends follows the weeks together: what was read, where Softanza stands, what it
proposed and how far that went, and what it wrote down to learn. Every signal reads
in the order its reader needs it, whether developer, maintainer, learner or user. The radar checks the feed's signature
in your browser before it shows anything.

**Put it on your own site: [the radar bar](docs/BAR.md)**, one script line that shows the newest notice for your
readers, checked the same way.

**Run your own radar, for your own project: [docs/ADOPT.md](docs/ADOPT.md).** One file, `radar.yaml`, says
which project the watch serves, what it watches, who reads it, and what the agent learns before it reads anything.
The tools, the feed, this site with its trends, and the bar take everything from it. [`radar.yaml`](radar.yaml) is
Softanza's own, and the site's [For your project](https://mayouni.github.io/stzradar/#/yours) page writes a first one with you.

A radar scans the horizon and shows what is coming, in time for the others to act.

AI and software engineering change every week. New projects appear, research papers change how programs are built, AI companies ship features, companies change their
practices, and security researchers find weaknesses in software and ways to fix them. Radar keeps one place where each of these is read at its
source, judged against what [Softanza](https://github.com/mayouni/stzlib) builds, and turned into something useful:

- **something to learn**: where Softanza stands, and what it should take from others;
- **something to do**: a task proposed to the Softanza project it concerns;
- **something to tell**: a short notice for the people it affects, whether they are developers, users, learners or
  maintainers.

Agents read it too: [llms.txt](https://mayouni.github.io/stzradar/llms.txt) gives them the whole watch as text, and an
MCP server lets an assistant such as Aïcha, or Claude Code, ask it while working and say: *there is a new development
you should know about, here is what it means for you.*

## How it works

```mermaid
flowchart LR
  S["Sources<br/>papers, releases, advisories,<br/>practices, the author's links"] --> D["The watch's agent<br/>reads at the source,<br/>judges, writes"]
  D --> I["items/<br/>one file per entry:<br/>narrative + data"]
  D --> W["digests/<br/>one per week"]
  I --> F["feed/index.json<br/>feed/feed.json"]
  F --> C["CLIs<br/>curl, jq, PowerShell"]
  F --> A["Softanza apps and tools<br/>show notices by audience"]
  D --> R["Softanza projects<br/>proposed tasks, routed<br/>through Bangalo"]
```

**Each entry has two forms in the same file.** An item is a Markdown page that people read. It opens with a JSON
block that programs read. The feed is generated from those blocks. So the narrative and the data cannot drift apart,
because they are one file.

## Reading it as a person

- [`digests/`](digests/): one page per week, the week's entries in a few paragraphs.
- [`items/`](items/): every entry, by year. Each one says what happened, why it matters to Softanza, and what we do
  about it, with its sources.
- [`docs/METHOD.md`](docs/METHOD.md): how an entry is judged, and what never goes into this repository.

## Reading it as a program

The feed is a plain JSON file, refreshed whenever an entry changes:

    https://raw.githubusercontent.com/mayouni/stzradar/main/feed/index.json

```sh
FEED=https://raw.githubusercontent.com/mayouni/stzradar/main/feed/index.json

# the five newest entries
curl -s $FEED | jq -r '.items[:5][] | "\(.date)  \(.level)  \(.title)"'

# what a developer should act on since the first of the month
curl -s $FEED | jq -r '.items[]
  | select(.date >= "2026-11-01")
  | select(.audiences | index("developer"))
  | select(.level == "action" or .level == "urgent")
  | "\(.id)  \(.notice.developer)"'
```

```powershell
$feed = Invoke-RestMethod https://raw.githubusercontent.com/mayouni/stzradar/main/feed/index.json
$feed.items | Where-Object { $_.audiences -contains 'learner' } | Select-Object date, title
```

There is also a [JSON Feed](https://www.jsonfeed.org/) at `feed/feed.json` for ordinary feed readers. The contract,
including every field, is [`docs/FEED.md`](docs/FEED.md).

## Showing notices inside an application

An application built with Softanza, or any other, can show Radar's notices to its own people. The rules are short,
and they exist because a remote feed that shows text to users is itself something to defend:

1. Show only the notice written for your audience (`notice.developer`, `notice.user`, `notice.learner`,
   `notice.maintainer`), as plain text, never as HTML.
2. Link only to the entry's own page (`url`), never straight to a source.
3. Hide an entry after its `review_by` date, or when its status is `declined` or `superseded`.
4. Never act on an entry's `actions`. They are proposals to Softanza's maintainers, not instructions to software.

The full rules are in [`docs/FEED.md`](docs/FEED.md#showing-a-notice).

## The words used

| Field | Values | Meaning |
|---|---|---|
| `kind` | paper, release, feature, practice, security, regulation, market, idea | what the entry is about |
| `stance` | adopt, learn, correct, defend, watch, decline | Softanza's position on it |
| `level` | info, advice, action, urgent | how much it asks of the reader |
| `audiences` | developer, user, learner, maintainer | who it is written for |
| `status` | new, analysed, routed, done, declined, superseded | where it stands |
| `confidence` | read, reported, claimed | read at the source; reported by someone else; a figure the vendor claims for itself |

## Status

Opened on 2026-11-08. Radar surveys every week and publishes a digest, entries and a signed feed:

- the feed carries an SSH signature beside each file, so an application checks it before showing a notice
  ([`docs/FEED.md`](docs/FEED.md#the-signature));
- a Softanza command that reads the feed for its user's audience and level is proposed to stzlib in
  [`docs/READER.md`](docs/READER.md);
- Softanza's assistant reads the feed aloud and drafts the work it proposes, leaving every action to a person, as
  proposed in [`docs/ASSISTANT.md`](docs/ASSISTANT.md).

## Contributing

Open an issue with a link and one line about why it matters. The desk reads it at the source and answers with an
entry, or with a line saying why it was not kept.

Radar is a [Softanza](https://mayouni.github.io/stzsite/) project. © 2026 Mansour Ayouni. Released under the MIT
licence, see [LICENSE](LICENSE).

**Ideas kept for later.** Each one names the moment when it becomes useful, and comes back then: [`docs/LATER.md`](docs/LATER.md).

**For agents.** [llms.txt](https://mayouni.github.io/stzradar/llms.txt) gives agents and language models the whole watch as text, and [an MCP server](docs/MCP.md) (`tools/mcp.haro`, read-only, signature checked first) lets any MCP agent ask it while it works.
