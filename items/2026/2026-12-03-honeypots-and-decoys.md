# Honeypots: decoy systems that draw attackers in to watch their methods, and decoy secrets that reveal who reads them

```json
{
  "id": "2026-12-03-honeypots-and-decoys",
  "date": "2026-12-03",
  "title": "Honeypots: decoy systems that draw attackers in to watch their methods, and decoy secrets that reveal who reads them",
  "kind": "practice",
  "summary": "MIT Technology Review Arabia explained the honeypot in its series of technical terms: a decoy system built to draw attackers in, so that defenders can observe their methods, detect threats and strengthen their defences. The same idea applies at smaller scale as a decoy credential or file, often called a honeytoken or canary, which no legitimate process ever reads: any use of it is an alarm.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza governs agents and keeps secrets out of files and logs. A decoy secret placed where an agent or an intruder might look, and which nothing legitimate reads, turns any read of it into a recorded fact, a cheap alarm beside the existing checks.",
    "learner": "A honeypot looks like a real target but serves only to be attacked: every visit to it is suspicious by definition, so it gives clear signals with almost no false alarms."
  },
  "areas": ["softanza"],
  "domains": ["security"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh decoy secrets for governed agents: a decoy key, named like a real one, placed where an agent's tools could reach it and read by nothing legitimate, so that any read is recorded as a fact in the ledger and raised as an alarm", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "What if the system an attacker tries to break into were a trap set for them? (honeypot)", "url": "https://www.linkedin.com/company/mittechnologyreviewarabia/", "by": "MIT Technology Review Arabia", "read": "2026-12-03"}
  ],
  "review_by": "2027-06-01",
  "tags": ["honeypot", "honeytoken", "deception", "agents", "security"]
}
```

## What happened

MIT Technology Review Arabia explained the term **honeypot** (مصيدة العسل) in its series on technical vocabulary: a
security technique that draws attackers into decoy systems, to observe their methods, detect threats and strengthen
defences.

The same idea works at smaller scale. A **honeytoken**, also called a canary, is a decoy item, such as a credential, a
file or a database row, that no legitimate process ever reads. Any use of it is a signal, with almost no false alarms.

## Why it matters to Softanza

Softanza governs agents through declared rules and doors, keeps secrets out of files, logs and transcripts, and
records every action in a ledger. A decoy secret fits that design: a key named like a real one, placed where an agent's
tools could reach it and read by nothing legitimate. If anything reads it, an agent that strayed beyond its task or an
intruder on the machine, the read becomes a recorded fact and an alarm.

## What we do

- Send to Softanza's security desk: weigh decoy secrets for governed agents, recorded in the ledger when read.
- Look again by 2027-06-01.

## Sources

- MIT Technology Review Arabia, post on the honeypot in its series of technical terms, LinkedIn, 2026-12-03.
