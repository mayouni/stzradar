# QLever: the map of the world as 148 billion facts you can question

```json
{
  "id": "2026-12-27-qlever-the-world-map-as-facts",
  "date": "2026-12-27",
  "title": "QLever: the map of the world as 148 billion facts you can question",
  "kind": "practice",
  "summary": "QLever is a free database from the University of Freiburg that stores knowledge as facts of three parts: a subject, a relation, an object. Its public demo holds OpenStreetMap, the free map of the world, as 148 billion such facts. Radar asked it two questions: how many railway stations the world has (104,319) and how many schools are mapped in Niger (2,525, in 2.6 seconds). Its speed comes from a simple idea: keep the same facts sorted in six different orders, so that the answer to any question is already grouped in one place. A small test on Haro shows the same effect on 20,000 facts: about 175 times faster than reading them one by one.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "maintainer": "Three ideas serve Softanza's knowledge graph: facts kept in sorted order, questions made of several conditions, and an answer that says when a relation is unknown to the graph.",
    "developer": "When a graph query answers zero, check the names of your relations first. A relation that is spelled wrong gives the same zero as a relation with no match.",
    "learner": "A dictionary is fast because its words are sorted. A database of facts is fast for the same reason, and it keeps several dictionaries: one sorted by subject, one by relation, one by object."
  },
  "areas": ["softanza", "aicha", "harobase"],
  "domains": ["data", "web"],
  "concerns": ["speed", "correctness", "sovereignty"],
  "actions": [
    {"area": "softanza", "do": "weigh three additions to the knowledge graph: facts kept in sorted order, questions of several conditions that share a variable, and an answer that names a relation unknown to the graph", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "QLever, the repository", "url": "https://github.com/ad-freiburg/qlever", "by": "University of Freiburg", "read": "2026-12-27"},
    {"title": "The OpenStreetMap demo", "url": "https://qlever.dev/osm-planet", "by": "University of Freiburg", "read": "2026-12-27"},
    {"title": "QLever performance evaluation and comparison to other SPARQL engines", "url": "https://github.com/ad-freiburg/qlever/wiki/QLever-performance-evaluation-and-comparison-to-other-SPARQL-engines", "by": "University of Freiburg", "read": "2026-12-27"},
    {"title": "QLever quickstart", "url": "https://docs.qlever.dev/quickstart/", "by": "University of Freiburg", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["knowledge-graph", "openstreetmap", "sparql", "database", "maps", "indexing"]
}
```

## What happened

A **knowledge graph** stores what is known as small facts of three parts: a subject, a relation, an object. "Niamey, is the
capital of, Niger" is one fact. **SPARQL** is the standard language to question such facts.

**QLever** is a database for these facts, written at the University of Freiburg since 2014, free under the Apache 2.0
licence. Its public demo holds **OpenStreetMap**, the map of the world drawn by volunteers, turned into 148 billion facts and
brought up to date the evening before Radar asked. Anyone can question it from a browser.

## What Radar asked

| The question | The answer | Time inside the database |
|---|---|---|
| How many railway stations are on the map? | 104,319 | 3 ms |
| How many schools are mapped inside Niger? | 2,525 | 2.6 s |

The second question joins three things: the border of the country, the places marked as schools, and the position of each.
The number counts the schools that volunteers have drawn on the map, which is a different thing from the schools that exist.

## Why it is fast

Take a paper telephone book. Finding a name is quick, because names are sorted. Finding who owns a number means reading the
whole book, unless you have a second book sorted by number.

QLever keeps six books. The same facts are stored in the six possible orders of subject, relation and object. For any
question, one of the six already has the answers side by side: the database goes to the right place and reads a few lines.

Radar tried the idea on Haro with 20,000 facts and 200 questions of the form "who has this relation with this object?":

| Method | Time for 200 questions |
|---|---|
| Read every fact, for each question | about 124 ms |
| Go to the right place in a sorted list | about 0.7 ms |

Both gave the same 1,400 facts. Sorting the list took 4 ms, once.

The project publishes its own comparison, on 390 million facts about scientific papers: 0.7 seconds for an average question,
against 2.2 to 93 seconds for six other databases. These figures come from QLever's authors, on six questions they chose,
with versions of 2024.

## The zero that deserves a second look

Radar's first question about the schools of Niger answered **0**. The relation name in the question was wrong. Radar then
asked for a relation invented on purpose, and got the same 0, with an empty list of warnings.

The database follows its standard here: a relation nobody uses matches nothing, so the count is zero. For the person who asks,
or for an AI agent that writes the question, the two zeros mean opposite things: "there are none" and "I did not understand
your word". A good answer tells them apart.

## Before you install it

- Ready packages exist for Debian, Ubuntu and Macs with Apple chips. On Windows it runs inside a container, more slowly.
- "On an ordinary computer" is right for your own data. The published tests used a machine of about 2,500 euros with 128 GB
  of memory.
- The data of OpenStreetMap has its own licence, which asks you to name OpenStreetMap wherever you use it.

## Why it matters to Softanza

Softanza has a knowledge graph of its own. It keeps the source of each fact, checks laws such as "one person has one
birthplace", and proves an answer step by step. QLever is strong on another side: size and speed. Three of its lessons
suit a small graph too:

1. **Keep facts sorted**, so that a question goes to the right place.
2. **Join several conditions**: "which dishes contain tomato and suit a vegetarian?" is one question with two conditions.
3. **Say when a word is unknown**: name the relation the graph has never seen, and offer the nearest one it knows.

## What it prepares for later

- **Local facts for African projects.** Schools, health centres, markets and roads of a country can be drawn from a free
  source, then kept on the user's own machine and questioned without a connection.
- **Assistants that calculate from facts.** When an assistant turns a person's question into a graph question, the answer
  can be checked line by line. The third lesson protects that person from a confident and empty zero.

## What we do

The three additions go to the desk that keeps the knowledge graph, as one proposal. QLever stays a source to question, and
Softanza keeps its own graph.

## Sources

- [QLever, the repository](https://github.com/ad-freiburg/qlever)
- [The OpenStreetMap demo](https://qlever.dev/osm-planet)
- [Performance evaluation, by QLever's authors](https://github.com/ad-freiburg/qlever/wiki/QLever-performance-evaluation-and-comparison-to-other-SPARQL-engines)
- [Quickstart](https://docs.qlever.dev/quickstart/)
- Pointed out by a [post of André Lindenberg](https://www.linkedin.com/posts/alindnbrg_knowledgegraphs-openstreetmap-sparql-share-7542930242483609600-d_pP/)
