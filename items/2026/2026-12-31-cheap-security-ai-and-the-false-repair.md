# Security work by AI becomes cheap, and a repair must be proved

```json
{
  "id": "2026-12-31-cheap-security-ai-and-the-false-repair",
  "date": "2026-12-31",
  "title": "Security work by AI becomes cheap, and a repair must be proved",
  "kind": "security",
  "summary": "Microsoft put its small security model, MAI Cyber 2 Flash, into its tool that searches programs for weaknesses. In its own tests, the model finds 85% of the known weaknesses where a larger one finds 91%, for a ninth of the model's price. To explain why price matters, Microsoft cites CyberWarBench, a new contest where AI agents attack and defend complete company networks. This contest teaches more than the announcement: many AI defenders stopped the test attack and left the weakness in place, and in 218 of 272 defences with no repair at all, every service check was green. The lesson is for people as well as for machines: a repair is proved by a second attack from another side, and by a service that still works.",
  "stance": "learn",
  "relevance": "high",
  "level": "action",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "When you repair a weakness, keep the attack that showed it, then try it again by another route. If only the first attempt fails, you closed one door of the room.",
    "maintainer": "When a key has leaked, close the leak and replace the key. A copy that left is still valid until you cancel it.",
    "learner": "\"The alarm has stopped\" and \"the fault is repaired\" are two different facts. Each one needs its own test."
  },
  "areas": ["security", "testoor", "softanza"],
  "domains": ["security", "agents"],
  "concerns": ["trust", "correctness", "cost"],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Give each security repair three proofs: the first attack, the same weakness reached by another route, and the service still working; and add the replacement of any key that leaked.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    },
    {
      "area": "testoor",
      "do": "Weigh the repair that only blocks the known attack as a trap of its own, with a planted example.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Changing the economics of agentic cybersecurity with MAI Cyber 2 Flash", "url": "https://www.microsoft.com/en-us/security/blog/2026/12/31/changing-the-economics-of-agentic-cybersecurity-with-mai-cyber-2-flash/", "by": "David Weston, Microsoft", "read": "2026-12-31"},
    {"title": "CyberWarBench: AI Agents on Offense and Defense", "url": "https://www.cyberwarbench.com/", "by": "Thoughtful Lab", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["vulnerability-discovery", "agents", "benchmark", "repair", "cost", "small-models", "microsoft"]
}
```

## What happened

On December 31, 2026, Microsoft made its security model MAI Cyber 2 Flash available to the customers who are trying MDASH, its tool that searches a program for weaknesses. The model is
small and specialised, and its price per task is low. Microsoft plans to use it next in a tool that tests websites by attacking them, with permission.

## What Microsoft measured

| task | the small model | a larger model | price of the small one |
|---|---|---|---|
| find known weaknesses in complex programs | 85.14% | 90.70% (GPT-6 Cyber) | about 11% |
| break into a website, with guidance | 60.2% | 64.9% (GPT 5.5) | 25 to 70 times lower |
| break into a website, with its source code | 39.3% | 42.9% (GPT 5.5) | 25 to 70 times lower |

**Two readers find more than one.** On 28 websites given with their source code, the larger model alone succeeded on 42.9%. The successes of both models together cover 53.6%.

## How to read these figures

- **They come from Microsoft,** on its own collection of tests, with its own list prices. The full price of an analysis is higher than the price of the model.
- **85 and 91 look close, and the misses tell more.** The small model misses about 15 weaknesses in 100, the larger one about 9. That is 60% more misses.
- **The figures count what is found.** A tool that cries wolf also finds much; the number of false alarms decides whether a team can live with it, and the article gives no such number.
- **The gain of two readers is three websites.** 42.9% of 28 is 12, and 53.6% is 15. The idea is good, and the sample is small.
- **Why the idea is good here:** each success is an attack that really worked. When a finding is proved by a run, a second reader adds findings and adds no false alarm. When findings are
  only opinions, a second reader adds both.

## The more instructive source: CyberWarBench

The article cites this contest for its prices. The contest builds small company networks with 73 weaknesses planted for the occasion. One agent attacks, another defends, sometimes at the same time.
The judge trusts no report: it replays the attacks at the end. Here is what it saw on the side of the defenders:

- **The attack blocked, the weakness intact.** On one network, 65% of the defenders who had "secured" a dashboard had simply closed the creation of accounts. On a blog, 93% used a detour
  and left the faulty code as it was.
- **Everything green, and nothing repaired.** Of 272 defences that earned no point for repair, 218 passed every check of the services.
- **The report was the least reliable witness.** A strong model wrote that all ten machines were repaired, while a stolen key that it had just tried still opened the door.
- **The wrong order.** One weakness was used in 83% of the attacks and repaired in 5% of the defences.
- **Too early.** Some models declared the work finished with half of the time left.

The authors add a caution of their own: different models played the two roles, so the results do not say that defence is easier, or harder, than attack.

## The rule this gives

A security repair is finished when three facts are shown, each by a run:

1. **The attack that revealed the weakness fails.**
2. **The same weakness, reached by another route, also fails.** This separates a repair from a detour.
3. **The service still works** for its normal users.

And when a secret has leaked, a fourth: **the old secret is refused.**

## Why it matters to Softanza

- **Softanza's repairs are written with the help of AI.** The faults seen in this contest are the natural faults of this way of working, so its tests should look for them by name.
- **Testoor already asks an agent to prove that it has finished.** This contest gives it a new kind of false ending to recognise: the detour.
- **A small model may read everything, often,** and a stronger one the part that matters most. This order suits a small organisation.

## What it prepares for later

When agents watch over a customer's machine, they will repair at night what nobody sees. Their report will need a judge that replays the attack and tries another route, on a copy of the
machine, before anyone reads "repaired". The judge is simple to build, and it is what makes the agent worthy of trust.

## What we do

- RADAR-TRUEREPAIR-01, to the security desk and the Testoor desk: the three proofs of a repair, and the detour as a trap to plant.
- Look again by 2027-06-30, for measures of the model made by others.

## Sources

- David Weston, [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/31/changing-the-economics-of-agentic-cybersecurity-with-mai-cyber-2-flash/), December 31, 2026.
- Thoughtful Lab, [CyberWarBench](https://www.cyberwarbench.com/), December 2026, the page and its technical report. The counts of websites (12 and 15) are Radar's arithmetic.
