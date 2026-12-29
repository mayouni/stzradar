# Loops and graphs for AI agents: a famous sentence was changed on its way, and a good guide is worth reading

```json
{
  "id": "2026-12-29-agent-loops-and-graphs",
  "date": "2026-12-29",
  "title": "Loops and graphs for AI agents: a famous sentence was changed on its way, and a good guide is worth reading",
  "kind": "idea",
  "summary": "A post seen widely on X says that Boris Cherny, who created Claude Code, builds graphs and loops that build his agents, and that everyone will do graph engineering within months. The press reports and a fact check record him speaking of loops: agents that prompt other agents and keep working. The graphs were added by others. The guide linked with the post, by an author who signs delost, is sober and useful. It separates three things: the harness, which gives an agent its tools and limits; the loop, which tries, checks and repairs; and the graph, which orders the steps. Its best idea for Softanza is the way back: when one step proves wrong, redo that step and what depends on it, and keep the rest.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user", "learner"],
  "notice": {
    "developer": "Begin with one repeated task and a written definition of finished. Add a loop, then a graph, only when the task asks for it.",
    "maintainer": "Give each run three possible ends: accepted, blocked, or out of tries. Only the first is a success.",
    "user": "Before sharing a striking sentence by a known person, look for the recording. This one had been changed.",
    "learner": "Prompts still matter. A loop repeats an instruction, so a poor instruction repeated is a poor result, many times."
  },
  "areas": ["agents", "softanza", "haro"],
  "domains": ["agents", "society"],
  "concerns": ["correctness", "trust", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh the way back in an agent graph: each result remembers the version of what it was made from, and a changed input marks only the results that depend on it", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Harness, Loops and Graphs: How to Build AI Agents That Actually Finish the Job", "url": "https://x.com/thedelost/status/2130631025994629299", "by": "delost", "read": "2026-12-29"},
    {"title": "The AI world is getting loopy", "url": "https://tech.yahoo.com/ai/claude/articles/ai-world-getting-loopy-205311384.html", "by": "Yahoo Tech", "read": "2026-12-29"},
    {"title": "AI Hype Audit: the loops are real; the quote and the buzzword are dressed up", "url": "https://schreiergroup.com/hype-audit/head-of-claude-code-graphs-loops/", "by": "Schreier Group", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["agents", "loops", "graphs", "harness", "orchestration", "fact-check", "claude-code"]
}
```

## What happened

A post on X presents a sentence by Boris Cherny, who created Claude Code, a tool where an AI agent writes programs. It says
that he builds "graphs and loops", that these build his agents, and that within three to six months everyone will do "graph
engineering". It promises a talk of ten minutes.

Radar prepares its entries with the help of Claude, made by the company where Boris Cherny works. That is one more reason to
check with care.

## What was really said

- **The loops are real.** At a Meta conference this year, a listener asked whether loops were a passing fashion. Boris Cherny
  answered that "loops are just as important and as big a step" as the move from writing code by hand to agents. The report
  describes two of his own: one agent looks all the time for ways to improve the structure of the code, another looks for
  repeated parts.
- **The graphs were added.** A fact check published by the Schreier Group finds that he spoke of loops, and that the words on
  graphs come from another trend. Similar posts, with small changes, have circulated since August.
- **The cost is real too.** The same report notes that a loop which never stops spends without a ceiling.

Radar read these accounts and did not watch the recording itself.

## The guide is better than the post

The linked guide, by an author who signs delost, stays calm and practical. The author also sells a course; the guide can be
read freely. It separates three responsibilities:

1. **The harness:** what the agent may use and touch. A permission belongs here, enforced by the program. A sentence in a prompt
   is only advice.
2. **The loop:** try, check, repair. The next try receives the exact faults found, and a limited number of tries.
3. **The graph:** which step needs which result, and what can run at the same time.

Three pieces of advice stand out:

- **Three ends.** A run is accepted, or blocked because something is needed from a person, or out of tries. Running out of tries
  never turns the last draft into a success.
- **The way back.** If one source proves too old, redo that branch and what was built on it. Everything else stays valid.
- **The order.** One useful task first, with a clear definition of finished. Loops next. Graphs last.

## Why it matters to Softanza

**We already have the graph that protects.** In Softanza, a team of agents is declared as a graph, and the library proves it
safe before anything runs: a language model may propose, and a guardian must stand before every action.

**The way back would complete it.** Each result could remember the version of what it was made from. When an input changes, only
the results that depend on it are marked for a new check. Softanza's agent memory already follows this principle: a conclusion
is forgotten when the facts under it are gone.

**A small language suits this well.** An end, a limit of tries and a dependency are things to declare in Haro, in words a
person can read.

## What it prepares for later

- **Long work by several agents.** With versions and three clear ends, a task can stop on Monday and continue on Thursday,
  without starting again.
- **A person at the right place.** The reviewer receives the finished work, its proofs and its doubts, and decides.
- **Prompts remain.** The place of instructions changes: they become part of a program, written once with care, tested, and
  improved.

## What we do

The way back goes to the intelligence desk as a proposal. It joins the earlier one on a work case for each long task.

## Sources

- [Harness, Loops and Graphs](https://x.com/thedelost/status/2130631025994629299), delost, 9 December 2026
- [The AI world is getting loopy](https://tech.yahoo.com/ai/claude/articles/ai-world-getting-loopy-205311384.html), Yahoo Tech
- [AI Hype Audit](https://schreiergroup.com/hype-audit/head-of-claude-code-graphs-loops/), Schreier Group
