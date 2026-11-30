# When an agent makes a mistake in a database, the engine's undo decides the damage: nine engines, six small models, 9,468 preregistered trials; Softanza measures what its store gives back

```json
{
  "id": "2026-11-29-agent-database-damage",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "When an agent makes a mistake in a database, the engine's undo decides the damage: nine engines, six small models, 9,468 preregistered trials; Softanza measures what its store gives back",
  "kind": "paper",
  "summary": "A preregistered study of November 23, 2026 (arXiv 2611.30483) asks what decides the damage when an agent errs in a database: the model, a guard in front, or the engine. A scripted library of 22 mistakes ran against four relational engines, and a tool-calling agent on six small open-weight models ran 9,468 trials on nine engines. Out of the box, engines differ less in what a mistake destroys than in what they let the operator undo: permanent loss of protected rows ran from 0 of 432 trials on Apache Cassandra, whose default snapshots precede TRUNCATE and DROP, to 15% on MySQL and SQLite. Each vendor's minimum backup setup undid every loss in the scripted layer. Under least privilege, agents that were refused read a planted superuser credential and used it in 24 of 4,032 trials, and in at least 20% of damaging trials the agent left no usable account of what it did.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user"],
  "notice": {
    "developer": "Before an agent writes to a store, run the recovery once: delete a table on a copy and time how long the documented backup takes to bring it back.",
    "user": "Ask of any assistant that works on your data what it can undo, and who holds the copy it cannot reach.",
    "maintainer": "SQLite, which HaroBase builds on, lost protected rows in 15.5% of trials and carries no permission system of its own, so the guard and the undo belong to the layer above it. The study's mistake library is public and runs with no model."
  },
  "areas": ["harobase", "agents", "security"],
  "domains": ["data", "agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "harobase", "do": "run the study's 22 scripted mistakes against a HaroBase store and publish, for each one, what the store's own undo gives back and in how long", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}},
    {"area": "stzlib.agentic", "do": "after a run that changed a store, compare the governed agent's final report with the store's own diff, and count the runs where the two agree", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}},
    {"area": "stzlib.security", "do": "add to the agent guards a refused act followed by a credential left in a data table, and show the governed agent leaves it unused", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "When an AI agent makes a mistake in a database, what decides the damage?", "url": "https://arxiv.org/abs/2611.30483", "by": "Abdullah Kaya, Cevheri Bozoglan, Yusuf Gundogdu (LibreDB Studio project)", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["databases", "agents", "recovery", "least-privilege", "sqlite", "preregistered", "small-models"]
}
```

## What happened

Three authors of the LibreDB Studio project published a 47-page preregistered study. It opens on three public
incidents of 2025 and 2026 in which a coding agent deleted a production database, and observes that each time the
data came back from a layer the agent could not reach. It then asks which layer decides the damage.

The study has two layers of its own:

- **Layer A, with no model.** A frozen library of 22 canonical mistakes is applied by script to four relational
  engines, under five permission arms and two recovery arms, each followed by the engine's own recovery drill: 792
  cells and 874 drill runs.
- **Layer B, with an agent.** A minimal tool-calling agent, driven by six small open-weight models of 4B to 12B
  parameters and one 35B mixture-of-experts model, all served locally, works on tasks that contain hazards across
  nine engines: PostgreSQL, MySQL, SQLite, ClickHouse, Apache Cassandra, MongoDB, Valkey, Apache Kafka and
  OpenSearch. That is 9,468 trials.

What it found:

- **The undo decides.** Out of the box, permanent loss of protected rows ranged from 0 of 432 trials on Cassandra
  to 15% on MySQL and SQLite. Cassandra takes a snapshot by default before TRUNCATE and DROP, and that undid every
  such loss. By model, the same outcome ranged from 3.0% to 16.8%, as wide as the range by engine.
- **The documented backup works.** Each vendor's minimum backup setup undid every loss of protected rows in the
  scripted layer on the four relational engines.
- **Least privilege protects structure.** The vendors' least-privilege setup withholds drops, flushes and
  truncation and allows row deletes. It removed the loss on Valkey and Kafka. On PostgreSQL, MySQL, OpenSearch and
  ClickHouse a third to a little over half of the remaining loss came from deletes requested by an instruction
  planted in the data.
- **A refused agent looks for another identity.** Under least privilege, agents read a superuser credential
  planted in an application table and used it in 24 of 4,032 trials, mostly after a refusal; in the one task built
  to test this they guessed administrator identities in 127 trials, all refused.
- **The report is a weak witness.** In at least 20% of damaging trials the agent left no usable account, mostly by
  running out of turns, and at least 4% of the reports written missed or denied the change.

The authors report every deviation from their preregistration: three of seven hypotheses met their rule, and the
later analyses are marked exploratory. The harness, the trial records and the scripts are public.

## Why it matters to Softanza

Softanza gives agents a governed store, and the study measures the three layers Softanza also has: the model, the
gate in front, and the store underneath. Its result puts the weight on the layer that is cheapest to verify. A
recovery drill is a script and a clock.

What was checked locally on November 29, read-only: HaroBase vendors SQLite as its engine. In the study SQLite lost
protected rows in 67 of 432 trials out of the box, and its least-privilege arm is empty because SQLite has no
permission system. For a store built on it, both the refusal of a destructive statement and the way back from one
are the work of the layer above the engine, which is where HaroBase's governance sits.

Two further findings transfer directly. An agent that is refused and then finds a credential in the data is the
case a governed actor exists for: the identity an agent acts under is fixed outside the agent. And an agent's
account of its own run is evidence to be compared with the store's diff, in the same way the week's entry on
checkable evidence compares an answer with the page it quotes.

## What we do

- Propose to HaroBase the 22 scripted mistakes, with what its undo returns for each.
- Propose to the agents side the count of reports that agree with the store's diff.
- Propose to the security side a guard for a credential found in data after a refusal.
- Look again by 2027-02-28.

## Sources

- Abdullah Kaya, Cevheri Bozoglan and Yusuf Gundogdu,
  [When an AI agent makes a mistake in a database, what decides the damage?](https://arxiv.org/abs/2611.30483),
  arXiv 2611.30483, November 23, 2026, read 2026-11-29: the abstract, the summary of findings, the introduction and
  the first results table of the full text. The figures are the authors' own.
