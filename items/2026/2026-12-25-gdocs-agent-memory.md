# gdocs-agent-memory: a coding agent keeps its memory in a Google Doc that its user can read and correct

```json
{
  "id": "2026-12-25-gdocs-agent-memory",
  "date": "2026-12-25",
  "title": "gdocs-agent-memory: a coding agent keeps its memory in a Google Doc that its user can read and correct",
  "kind": "release",
  "summary": "Alexandre Freire published gdocs-agent-memory 1.0.0 on 2026-12-23, under the Apache 2.0 licence. It gives a coding agent a memory that lasts from one conversation to the next, kept in a Google Doc of the user. One tab holds what the agent reads at the start of every conversation; the other keeps finished projects and replaced decisions. Once a week the agent sorts its new notes. A program refuses notes that contain a password or a key in a known format. The best idea is that a person can open the memory, read it and delete a line. Each note records its date and its category; where it came from is left out, and that is the part Softanza's own agent memory records.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["user", "developer", "maintainer"],
  "notice": {
    "user": "If your agent has a memory, open it from time to time. One wrong line is repeated in every later conversation, with full confidence, until someone deletes it.",
    "developer": "Record with each note where it came from: said by the person, read in a file, or found on the web. A sentence planted in a project's file can otherwise be saved, then read back as if the person had said it.",
    "maintainer": "Three choices are worth comparing with Softanza's agent memory: a short part read every time and a long part read on demand, replaced decisions kept apart instead of erased, and a line that tells the person each time something is saved."
  },
  "areas": ["agents", "aicha", "harobase"],
  "domains": ["agents", "data"],
  "concerns": ["trust", "clarity", "sovereignty"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "gdocs-agent-memory", "url": "https://github.com/alexandrefreire/gdocs-agent-memory", "by": "Alexandre Freire Kawakami", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["agent-memory", "google-docs", "skills", "provenance"]
}
```

## What happened

A coding agent usually starts each conversation knowing nothing of the last one. Alexandre Freire published a small
tool that gives it a lasting memory, kept in an ordinary Google Doc with two tabs:

| tab | what it holds | when the agent reads it |
|---|---|---|
| Active Memory | preferences, current projects, decisions, and new notes | at the start of every conversation |
| Dream Archive | finished projects, replaced decisions, a log of each weekly sorting | when it needs them |

During a conversation the agent adds a note, and tells the person "Saved to memory". Once a week it sorts the new
notes: it joins repeated ones, lets a newer correction replace an older statement, and moves old matter to the archive.

Before each note is written, a program looks for passwords and keys in about ten known formats, and refuses the note
if it finds one. This check is ordinary code, so it gives the same answer each time. The weekly sorting is done by the
language model, following written instructions.

## Why it matters to Softanza

**What is good.** The memory belongs to a person who can open it, read it and correct it with tools they know. Many agent
memories are lists of numbers that only a program can search.

**What it teaches by its gaps.** A note carries a date and a category, such as Preference or Decision. Its origin is left
out: said by the person, read in a file, or guessed by the model. Readers of the announcement raised the danger at once.
A sentence planted in a project's file could be saved as a memory, then read at the start of every later conversation.

Softanza's agent memory starts from the other end. It keeps facts in a graph, and each fact records its source and the
time it was learned. A person can ask where a belief came from, and remove it. What the Google Doc does better is the
reading: anyone can go through it without a program.

The place matters too. A Google Doc is easy to reach and its content is on Google's servers. Softanza keeps an agent's
memory in a file on the user's own computer.

## What we do

- Keep the three choices named above as a comparison for the agent memory: a short part and a long part, replaced
  decisions kept apart, and a visible line each time something is saved.
- Look again by 2027-06-25.

## Sources

- Alexandre Freire Kawakami, [gdocs-agent-memory](https://github.com/alexandrefreire/gdocs-agent-memory), version 1.0.0,
  2026-12-23. Radar read the description, the instructions and part of the program, and ran none of it.
- Radar's entry on [memories poisoned over time](2026-12-15-memory-poisoning-agents.md), 2026-12-15.
