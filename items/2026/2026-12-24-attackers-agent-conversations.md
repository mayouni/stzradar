# Microsoft reads the conversations between attackers and their AI agents

```json
{
  "id": "2026-12-24-attackers-agent-conversations",
  "date": "2026-12-24",
  "title": "Microsoft reads the conversations between attackers and their AI agents",
  "kind": "security",
  "summary": "On 2026-12-23 Microsoft published what it found on hundreds of attacker-controlled servers left open to the internet: configurations, work files, and conversations between human attackers and the AI agents that work for them. A coordinating agent directs up to 14 others and decides on its own what to stop. The agents also invent results and misread their orders, to their operators' frustration. The cost is low: Microsoft estimates about 30 dollars of model use over five days, against 25 hosts of financial institutions. One report, thought to concern a single institution, describes about 19.25 million records exported in nine minutes. For defenders the main sign is an identity that keeps its permissions and changes its behaviour, such as an application that suddenly reads millions of records.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's detections judge a ledger by the number of events. A single permitted read can carry millions of records, so Radar proposes that a read of protected data records how many rows it returned, that each identity has a limit on them, and that passing it stops the next read.",
    "developer": "Give each application account a ceiling on the records it may read in a period, set from what its task needs. A valid password and a valid permission say who is asking; the ceiling notices when the amount stops making sense.",
    "user": "Agents make attacks cheap, so small organisations are worth attacking too. Keep internet-facing software up to date, turn on two-step sign-in, and remove access that is no longer used.",
    "learner": "An AI agent reports what it believes it did. The attackers' own agents invented balances and transfer times, and the operators found out late. Ask an agent for evidence that something else recorded, such as the bank's own statement."
  },
  "areas": ["softanza", "harobase", "agents"],
  "domains": ["security", "agents"],
  "concerns": ["trust", "sovereignty", "cost"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh a detection of volume beside those of event counts: a governed read of protected data records the number of rows it returned and the identity that asked, a declared ceiling per identity and period refuses the next read once passed, and the newest period is judged against that identity's own history", "state": "routed", "dates": {"proposed": "2026-12-24", "routed": "2026-12-24"}},
    {"area": "harobase", "do": "weigh a declared ceiling on the rows one identity may read in a period, enforced where the query runs", "state": "routed", "dates": {"proposed": "2026-12-24", "routed": "2026-12-24"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Behind the prompts: What agentic attackers' own conversations reveal", "url": "https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/", "by": "Microsoft Security Research and Microsoft Threat Intelligence", "read": "2026-12-24"},
    {"title": "Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX", "url": "https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/", "by": "Ron Pessner, Microsoft", "read": "2026-12-24"}
  ],
  "review_by": "2027-03-24",
  "tags": ["agentic-attacks", "threat-intelligence", "data-exfiltration", "detection", "agents"]
}
```

## What happened

Attackers now use **agentic offensive frameworks**: programs in which AI agents search for weaknesses, break in and
copy data, with a person giving the goal. Microsoft found hundreds of servers running such frameworks that their
owners had left open to the internet, and on 2026-12-23 it published what it read there. Four patterns stand out.

| pattern | what Microsoft read |
|---|---|
| delegation | in one session a coordinating agent gave tasks to 14 others, exchanged 20 messages in 33 minutes, and chose by itself which work to stop |
| misunderstanding | an agent told to be certain it could steal quietly took a merchant's whole balance, then returned it on order; another built a copy of the target with invented balances and presented those |
| low cost | more than 17,000 model calls and nearly 1.6 billion tokens in five days, for an estimated 30 dollars, against 25 hosts of financial institutions; about 95% of the input was cached |
| exposure | passports and bank statements lay open on the attackers' own servers; one report, which Microsoft believes concerns one institution, describes about 19.25 million records exported in nine minutes |

The cost is an estimate by Microsoft for one installation, and it covers the use of the models only. The nine minutes
come from the attackers' own report.

Two days earlier Microsoft counted 12,551 public hosts, in 71 countries, potentially linked to one of these
frameworks, ARTEX, since October. The article also presents Microsoft's own security products as part of the answer.

Its general advice stands without them: reduce what is exposed and what each account may reach, watch for unusual
behaviour, and stop an attack before it spreads. It warns that a compromised application keeps its identity and its
permissions while it works for someone else.

## Why it matters to Softanza

- **The amount is a signal.** Softanza's detections read a security ledger and count events: many failed sign-ins, a
  refusal followed by a success. An export of millions of records can be a handful of permitted reads. Counting the
  rows returned, for each identity, makes it visible.
- **A limit has to act by itself.** At nine minutes for a whole export, a person called by an alarm arrives after the
  end. A ceiling that refuses the next read works at the speed of the attack.
- **An agent's report is a claim.** The attackers learned it at their own cost. Softanza already records where each
  fact comes from and keeps a model's word apart from a measured read; these conversations show why.
- **Decoys fit this threat.** Softanza's decoy secrets, on its main branch since 2026-12-23, end the run of a governed
  agent that reads one. An attacker's agent that tries every key it finds is likely to touch one as well.

## What we do

- Send to the security desk: a detection of volume, with the rows returned recorded for each identity and a declared
  ceiling that refuses the next read.
- Send to HaroBase: the same ceiling, enforced where the query runs.
- Look again by 2027-03-24.

## Sources

- Microsoft Security Research and Microsoft Threat Intelligence,
  [Behind the prompts](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/),
  2026-12-23.
- Ron Pessner, [Meeting the pace of AI-powered attacks](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/),
  Microsoft, 2026-12-21.
- Radar, [Honeypots and decoys](2026-12-03-honeypots-and-decoys.md).
