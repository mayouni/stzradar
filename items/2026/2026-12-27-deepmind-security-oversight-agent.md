# Google DeepMind checks an agent's actions before they run, with rules first and a model only when needed

```json
{
  "id": "2026-12-27-deepmind-security-oversight-agent",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "Google DeepMind checks an agent's actions before they run, with rules first and a model only when needed",
  "kind": "feature",
  "summary": "Google DeepMind described on 2026-12-21 a program that watches what an AI agent is about to do and lets it pass, stops it or asks a person. Most decisions are made by ordinary code, and a model is called for narrow questions. By its own figures, attacks succeed four times less often than with a watcher made only of a model, and nearly 99% of actions pass without interruption inside Google. It is starting to reach users of Google Antigravity and the Gemini application.",
  "stance": "learn",
  "relevance": "high",
  "level": "info",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "The design agrees with Softanza's: written rules decide, and a model answers a narrow question. The idea to weigh is following where data came from during a session.",
    "developer": "Check an agent's action just before it runs. Let code decide what code can decide, and ask a model one small question at a time."
  },
  "areas": [
    "stzlib.agentic",
    "stzlib.security"
  ],
  "domains": [
    "agents",
    "security"
  ],
  "concerns": [
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.agentic",
      "do": "weigh a record of origin for the files an agent handles in a session, so that a rule can stop a send to an unfamiliar address after a file from outside was read",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "claimed",
  "sources": [
    {
      "title": "Bringing real-time security oversight to AI agents",
      "url": "https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/",
      "by": "Google DeepMind",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-03-27",
  "tags": [
    "agents",
    "oversight",
    "prompt-injection",
    "deepmind",
    "antigravity"
  ]
}
```

## What happened

An agent reads web pages, files and messages, and some of them carry hidden orders written by an attacker. Google DeepMind's
answer is a second program that looks at each action just before it runs.

- **Ordinary work passes in silence.** Google says nearly 99% of actions do, inside the company.
- **A known danger is stopped.** The program also asks Google's lists of harmful packages before code runs.
- **A serious step waits for a person**, such as sending data to an unfamiliar site or deleting unsaved work.

It also follows where files and data came from during the session, which helps with attacks made of several innocent steps.

The figures are Google's: four times fewer successful attacks than a watcher made only of a model, and nearly three times
fewer in tests by the company Gray Swan, when added to the protections already there. The post gives ratios, and the number of
attacks behind them is in a technical paper that the desk leaves for a second reading.

## Why it matters to Softanza

Softanza's agents already work this way in their main lines, by the desk's reading of the library's main branch on the day of
writing:

- a governed act passes through written rules before it runs;
- a guard can refuse a pattern, such as reading a secret and then sending a message;
- an act waiting on a fact is refused when only a model or an outside text vouches for that fact.

Softanza records an origin for each **fact** an agent learns. DeepMind follows the origin of **files** too, through a whole
session. That is the part to weigh.

## What we do

- Propose to the agent layer an origin for the files of a session.
- Read the technical paper before 2027-03-27.

## Sources

- Google DeepMind, [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/), read 2026-12-27.
