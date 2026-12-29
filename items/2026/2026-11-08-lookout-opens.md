# Radar opens: a public watch on AI, read from Softanza's point of view

```json
{
  "id": "2026-11-08-lookout-opens",
  "date": "2026-11-08",
  "updated": "2026-12-29",
  "title": "Radar opens: a public watch on AI, read from Softanza's point of view",
  "kind": "idea",
  "summary": "Softanza opened Radar, a public repository that reads developments in AI at their source and judges each one against what Softanza builds. Every entry is written twice in one file, as a page for people and as data for programs, and a feed, a data file that other programs can fetch and read, is generated from the data.",
  "stance": "adopt",
  "relevance": "high",
  "level": "info",
  "audiences": [
    "developer",
    "learner",
    "maintainer"
  ],
  "notice": {
    "developer": "Softanza now keeps a public watch on AI developments. Read it on GitHub, or fetch feed/index.json to show its notices in your own tools.",
    "learner": "There is now one place that explains, in plain words, what changes in AI mean for what you learn with Softanza.",
    "maintainer": "Radar is open. Send it the AI developments that touch your project, and expect the tasks it proposes to reach you through Bangalo, the system that coordinates Softanza's projects."
  },
  "areas": [
    "softanza"
  , "radar"],
  "domains": ["learning", "models", "agents"],
  "concerns": ["clarity"],
  "actions": [
    {
      "area": "softanza",
      "do": "run the first weekly survey of AI developments and publish its digest, the weekly summary",
      "state": "done", "dates": { "proposed": "2026-11-08", "done": "2026-11-08" }
    },
    {
      "area": "stzlib",
      "do": "propose a command that reads this feed and selects the notices for its user's audience and level",
      "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-12-29" }
    }
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    {
      "title": "Radar's README",
      "url": "https://github.com/mayouni/stzradar",
      "by": "Softanza",
      "read": "2026-11-08"
    },
    {
      "title": "The feed contract, version 1",
      "url": "https://github.com/mayouni/stzradar/blob/main/docs/FEED.md",
      "by": "Softanza",
      "read": "2026-11-08"
    }
  ],
  "review_by": "2027-05-08",
  "tags": [
    "watch",
    "feed",
    "notices"
  ]
}
```

## What happened

The author of Softanza had long been reading about changes in AI and relating them to Softanza's work, during
working sessions given to other tasks. On 2026-11-08 that work got its own repository and its own desk, a working
session given to this one task. It was made public, so that the reading is useful to anyone and not only to
Softanza.

## Why it matters to Softanza

Softanza is a platform for building software, and the tools and models it depends on change every week. A watch that
lived only in conversations was lost when the conversation ended. Here it is kept: each development is read once,
judged once, and handed to the part of Softanza it concerns.

The second reason is the notices. One day an assistant that is part of Softanza, such as Aicha, should be able to
say: *something changed in the world that you should know about, and here is what it means for
you.* The feed is the first form of that feature. Because the feed is open, any program can do the same today.

## What we do

- The desk runs a survey once a week and writes a digest, a weekly summary (`docs/WEEKLY.md`).
- The feed contract, the document that sets the rules of the feed, is at version 1 (`docs/FEED.md`). Applications
  that show notices follow its rules.
- A Softanza command that reads the feed is proposed to stzlib, Softanza's library, in `docs/READER.md`.

## Sources

- [Radar's README](https://github.com/mayouni/stzradar), read 2026-11-08.
- [The feed contract, version 1](https://github.com/mayouni/stzradar/blob/main/docs/FEED.md), read 2026-11-08.

## Corrections

- 2026-11-08: the repository was renamed on the day it opened, before the feed had any reader, so that its name is
  plain English like the rest of Softanza's internal names. This entry's id and addresses changed with it.
- 2026-11-09: the paragraph on Softanza now says what holds and what is proposed, in affirmative sentences; the facts are unchanged.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches and Radar among its areas; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
- 2026-11-09: the tool was renamed from Lookout to Radar, and its repository from `lookout` to `stzradar`; the names, addresses and signature names in this entry follow. Decided by the author.
