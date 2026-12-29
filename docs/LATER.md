# The ideas kept for later

An entry often says what a development prepares for later. An idea written there helps only if someone meets it again at the right
moment. So each one is also written in [`later/ideas.json`](../later/ideas.json), with **the moment when it becomes useful**, and two paths bring it back.

## How an idea comes back

1. **Radar brings it.** The weekly run reads what the projects started since the last one, and compares it with the signs of each idea:

       haro tools/later.haro scan since 2026-12-28 except "| stzradar |" <file> ...

   `since` leaves out the lines dated earlier. `except` leaves out the watch's own lines.
2. **A project looks for it.** Before new work starts, one command gives the ideas kept for the subject:

       haro tools/later.haro find sensor board

`haro tools/later.haro list` shows every kept idea. None of these commands writes anything.

A match is a reason to read the idea, and a person or an agent then decides whether its moment has come.

## What an idea says

| field | what it is |
|---|---|
| `id` | a short name, used once |
| `idea` | the idea in one full sentence, understandable alone |
| `for` | the projects it is for, by their names on the map |
| `when` | the moment: an event that one can see, such as "a new case is drawn". "One day" is refused |
| `signs` | words that a text would use when the moment comes. The words of one sign stand close together, in any order; "case" also finds "cases" |
| `from` | the entry it comes from |
| `state` | `kept`, then `sent`, `used` or `dropped` |
| `since`, `look_by` | the day it was kept, and the day to weigh it again even if its moment has stayed away |
| `closed`, `reason` | for an idea sent, used or dropped: the day and the reason |

## The rules

- **An entry that speaks of the future leaves an idea here.** When it has a section "What it prepares for later", at least one idea names it in `from`,
  or `nothing_kept` names the entry with the reason: `{"entry": "<id>", "why": "<reason>"}`.
- **The list stays short**: 40 kept ideas at most. Keep the ones that would change a decision.
- **An idea leaves by a decision.** It is sent to a project, used, or dropped, each with a date and a reason. The line stays in the file.

`haro tools/feed.haro` checks these rules each time the feed is written, and stops when one is broken. `haro tools/guard.haro` shows that each refusal works.
A watch that keeps no `later/ideas.json` skips all of this.
