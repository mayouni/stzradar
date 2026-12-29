# The weekly survey -- what a scheduled run does

This is the instruction a scheduled, unattended run of the Radar desk follows. An attended session follows it too
when the author says "run the week". It is [`docs/AGENT.md`](AGENT.md), the brief any watch's agent follows, with what
Softanza's own desk adds: the memo to Central, the cost line, and the estate's rules. Everything that belongs to the
project is in `radar.yaml`, which the run reads first.

## Before anything

- You are an **unattended run**. Everything you write stays inside this repository. Your memo goes into
  `.central/outbox.md` and Central relays it. You message no other session.
- Read `radar.yaml`, then `CLAUDE.md`, `docs/AGENT.md`, `docs/METHOD.md` and `docs/FEED.md`.
- Read the clock. The run is on Sunday evening and surveys the ISO week that ends that night, Monday to Sunday
  (`docs/SCHEDULE.md`). Write it `YYYY-Www`. A run that starts late, on a Monday, surveys the week that ended the
  night before and writes into the new week's digest.
- Read `.central/surveyed.txt`. A week listed there is complete: write a short memo and stop. A digest that exists
  for a week absent from that file was opened by entries from the author's links; you add to it.
- Read `feed/index.json` and the latest file in `digests/`, so that you never write an entry twice.

## The survey

1. Take every new line in `inbox/LINKS.md` first. They are the author's.
2. Then go through `agent.sources` in `radar.yaml` (with the notes in `docs/SOURCES.md`), newest first, looking
   back to the last digest's date.
3. For each candidate, read it at the source. Keep it only if it can change what Softanza builds, how it builds it, or
   how it protects the people who use it.
4. Keep **at most twelve** entries in a week, and prefer fewer that are read properly. A security issue that affects
   Softanza's users is always kept, whatever the count.
5. Write each entry as `items/<year>/<id>.md`, following `docs/METHOD.md`, and place it on the estate map
   (`map/estate.json`): `areas` names the projects it touches (Harobanda, Haro, Softanza, HaroBase, HaroServ,
   HaroScript, Aïcha, Zayn, and the others the map lists), `domains` what it is about, `concerns` what is at stake.
   `haro tools/feed.haro` refuses a name the map does not list. Each action carries `dates`, the day it reached each
   stage; when Central reports that a proposal moved, set its new `state`, date that stage, and move `updated`.
6. Mark each line of `inbox/LINKS.md` you handled with the entry's id, or with `declined: <reason>`.

## The ideas kept for later

[`docs/LATER.md`](LATER.md) explains the list. Do this in every run, also in a week with no new entry.

1. Read what the projects started since the last run. `<last run>` is the day of the previous survey, and `%CENTRAL%` is in `.central/PATHS.local.md`:
   `haro tools/later.haro scan since <last run> except "| stzradar |" %CENTRAL%/dashboard/CONCLUSIONS.md %CENTRAL%/prompts/QUEUE.md`
   A file it names as `NOT READ` goes into the memo.
2. Read each match and judge it. When the moment has come, propose the idea in the memo as an action for its project, then set its `state` to `sent`,
   with `closed` and `reason`. When it has not, leave the idea as it is.
3. For each idea under `WEIGH AGAIN`, choose a new `look_by`, better signs, or `dropped` with the reason.
4. In the memo, give three numbers: matches read, ideas sent, ideas kept. A run with no match says so.

## The outputs

1. Write `digests/<YYYY-Www>.md`: one paragraph per entry, most important first, each linking to its page.
   When the digest exists, keep its paragraphs, add one for each new entry in the same order of importance, and
   extend "How this week was read".
   Then add each new entry to `app/lessons.json`, which the radar site shows beside it: under `build`, the checks a
   programmer runs in their own project (each with `why` and `cmd`; say so in `why` when a command writes); under
   `lesson`, `terms` and `quiz`, the entry explained for a learner. `haro tools/feed.haro` accepts a lesson only under the id
   of an entry.
2. Regenerate `feed/index.json` and `feed/feed.json` from the entries, and check both against `schema/`:
   `haro tools/feed.haro` from the repository root. It writes nothing while any entry is refused.
3. Commit with a message that names the week and the number of entries.
4. **Publish only if the author has ruled that weekly runs publish** (the `publish` line in `docs/SCHEDULE.md`). If
   they have, push `main` to `origin` and check that `git ls-remote origin main` equals your commit. If they have not,
   leave the commit unpushed and say so in the memo. A run never signs: the feed is signed at publish, by the author,
   and `haro tools/feed.haro verify` must pass before any push (`docs/FEED.md`, "The signature").
5. Write the memo in `.central/outbox.md`. List the entries, their levels, and every action proposed, with its area,
   so that Central can route it. An `urgent` entry goes first, with the word URGENT in the subject.
   **The next attended session sends them**: one message per project, then `state` becomes `routed` with its date. Each run of
   `haro tools/feed.haro` prints `proposals to send`, and an attended session closes with that number at 0.
6. Append the week, as `YYYY-Www`, on its own line to `.central/surveyed.txt`.
7. Append the cost line to `.central/cost.jsonl`, reading `closed` from the clock just before you write it, in UTC.

## What a run never does

- write an entry for something it did not read;
- edit any other repository, or act on an action itself;
- change `docs/FEED.md`, the schemas, or this file: that is attended work, decided with the author;
- run more than one heavy job at a time.
