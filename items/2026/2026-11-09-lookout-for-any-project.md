# Radar, Softanza's news watch, runs for any project: one file says what its agent learns and follows

```json
{
  "id": "2026-11-09-lookout-for-any-project",
  "date": "2026-11-09",
  "updated": "2026-11-30",
  "title": "Radar, Softanza's news watch, runs for any project: one file says what its agent learns and follows",
  "kind": "feature",
  "summary": "Radar is the watch that reads news for Softanza and publishes this feed. It now reads everything that belongs to its project from one configuration file, radar.yaml: the project, what it watches, its readers, its map of topics, and what the watching agent (the AI model that reads the sources and writes the entries) learns before each survey. The feed, the site with its trends, and the bar (a small script a web page includes to show a watch's latest entries) take their names and texts from it. Version 1.1.0 of the bar reads any watch's feed with the signing key the page gives it.",
  "stance": "adopt",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Any project can run its own Radar: copy the repository, write radar.yaml, and point the bar at your feed with its data-feed and data-key settings.",
    "maintainer": "Radar's project-specific values now live in radar.yaml, which is checked before every run. Bar 1.1.0 is the version to pin, that is, to name exactly in the page that uses it; 1.0.0 keeps working."
  },
  "areas": ["radar"],
  "domains": ["agents", "security"],
  "concerns": ["sovereignty", "clarity"],
  "status": "done",
  "confidence": "read",
  "sources": [
    { "title": "Your own Radar (docs/ADOPT.md)", "url": "https://github.com/mayouni/stzradar/blob/main/docs/ADOPT.md", "by": "Radar", "read": "2026-11-09" },
    { "title": "The agent's brief (docs/AGENT.md)", "url": "https://github.com/mayouni/stzradar/blob/main/docs/AGENT.md", "by": "Radar", "read": "2026-11-09" }
  ],
  "review_by": "2027-05-09",
  "tags": ["watch", "configuration", "bar"]
}
```

## What happened

Radar is Softanza's news watch. An AI agent reads a list of sources and writes an entry for each piece of news that
matters to the project; Radar's tools publish the entries as a feed, a list that other pages read, signed so that a
reader can check who wrote it.

Radar separated what belongs to Softanza from what any watch needs. One configuration file at the root of the
repository, `radar.yaml`, now says which project the watch serves, what it watches, who reads it, which map of topics
it places news on, who signs the feed, and what the watching agent must learn first: its goal, the project's own
documents, what counts as news and what never goes in, the sources to read, what each stance (the position an entry
takes on a piece of news) means, the rules it keeps, and where the work it proposes goes. YAML is a plain-text format
of keys, values and lists.

The command `haro tools/feed.haro`, run with Haro, Softanza's programming language, reads that file before anything
else. It checks the file against `schema/config.schema.json`, a schema that lists the fields allowed and their types,
and publishes it as `app/config.json`. Softanza Radar takes its names, taglines, introductions, readers and stances
from it. A view of the site, Make your own, explains the steps and writes a first `radar.yaml` with its reader.

The bar is the small script a web page includes to show a watch's latest entries. Version 1.1.0 of the bar takes
`data-feed`, `data-key` and `data-namespace`, so one script serves every watch. The page that includes it pins the
key it trusts: it names the one public key whose signature it accepts.

## Why it matters to Softanza

Softanza is a platform of platforms: a set of tools meant to serve other projects as well as its own. A watch that
only one project could run would be a tool for that project. A watch that any project runs from one file is a shared
tool, and Softanza's own configuration is its first example.

## What we do

- Keep Softanza's watch on the same file as everyone else's: `radar.yaml` at the root of this repository.
- Keep the format of the feed, its levels of advice and its readers the same for every watch, so that one reader, one
  bar and one site serve them all.

## Sources

- Radar, [Your own Radar](https://github.com/mayouni/stzradar/blob/main/docs/ADOPT.md) and
  [the agent's brief](https://github.com/mayouni/stzradar/blob/main/docs/AGENT.md), read 2026-11-09.

## Corrections

- 2026-11-09: the tool was renamed from Lookout to Radar, and its repository from `lookout` to `stzradar`; the names, addresses and signature names in this entry use the new names. Decided by the author.
- 2026-11-09: the tools are written in Haro (`.haro` files); the commands in this entry name them so. Decided by the author.
