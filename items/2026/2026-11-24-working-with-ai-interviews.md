# Anthropic interviews 58 companies: AI's value comes from more output and from roles rebuilt around a whole workflow, and work waits most on review; Softanza's Foundry states the review each of its packs creates

```json
{
  "id": "2026-11-24-working-with-ai-interviews",
  "date": "2026-11-24",
  "updated": "2026-11-30",
  "title": "Anthropic interviews 58 companies: AI's value comes from more output and from roles rebuilt around a whole workflow, and work waits most on review; Softanza's Foundry states the review each of its packs creates",
  "kind": "paper",
  "summary": "On November 23, 2026 the economics team of Anthropic, the company that makes the Claude AI models, published Working with AI. Nathan Wilmers, Maxim Massenkoff and Peter McCrory held 66 face-to-face interviews in 58 US companies that are adopting AI, and discussed nearly 300 uses of it. Most of the value the interviewees reported came from more output rather than lower cost, and around half of the output gains came from doing existing work faster. The largest gains came with broad change: one person or team in charge of a whole workflow, from its first step to its last, and staff moved to the tasks where work waits. The obstacles named were inside the companies: above all the time people spend checking what AI produces, and adoption that is uneven across people. Two-thirds of the companies reported hiring less because of AI, 10 reported hiring more, and two saw a position fully automated. The authors describe the study as qualitative: it is built from interviews, and the value is as the interviewees describe it.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "When AI writes more, a person checks more. The study found that this checking, and not the AI model, is where work most often waits. So the time a person spends checking each item decides whether an AI tool pays for itself.",
    "maintainer": "A Softanza pack delivers a whole solution built from AI agents, programs in which an AI model carries out tasks. The study says the value of such a solution shows as more output and as a role rebuilt around the workflow, and that checking the AI's work is where work most often waits. Each pack can state the checking it creates, and the minutes per item measured."
  },
  "areas": ["foundry", "agents"],
  "domains": ["agents"],
  "concerns": ["cost", "trust"],
  "actions": [
    {"area": "foundry", "do": "record in each pack's delivery the checking its outputs need: what a person checks, how many items a day, and the minutes per item measured in the pilot, the first trial with a client; and report the pack's value as the output it adds, beside any cost it removes", "state": "routed", "dates": {"proposed": "2026-11-24", "routed": "2026-11-24"}}
  ],
  "status": "routed",
  "confidence": "reported",
  "sources": [
    {"title": "Working with AI", "url": "https://www.anthropic.com/research/working-with-ai", "by": "Nathan Wilmers, Maxim Massenkoff, Peter McCrory (Anthropic)", "read": "2026-11-24"}
  ],
  "review_by": "2027-02-24",
  "tags": ["anthropic", "economics", "adoption", "work", "review", "interviews"]
}
```

## What happened

The economics team of Anthropic, the company that makes the Claude AI models, published Working with AI on November
23, 2026. Nathan Wilmers, Maxim Massenkoff and Peter McCrory held 66 face-to-face interviews in 58 US companies that
are adopting AI. They spoke with executives, with managers and with the people who do the work, and discussed nearly
300 uses of AI in detail. The companies were chosen to cover different industries, sizes and levels of use. All are
Anthropic customers, and many use other AI tools as well.

What they report:

- **Value is mostly more output.** Interviewees described more work, done more often, rather than lower cost. Around
  half of the output gains came from doing existing work faster. The other half came from better work or from new
  products.
- **The largest gains came with broad change.** One person or team in charge of a whole workflow, from its first step
  to its last; staff moved to the tasks where work waits; tools and systems shared across the company; and wide access
  to the company's own data.
- **The obstacles are inside the company.** Two were named far more often than customers' doubts or the law: the time
  people spend checking what AI produces, and adoption that is uneven across people.
- **Jobs.** Two-thirds of the companies reported hiring less because of AI. In a third of those, people who left were
  not replaced. 10 companies reported hiring more. Two saw a position fully automated. Five made employees leave who
  would not adopt AI.
- **Two ways to start.** Automation decided by the company's leaders often failed and met resistance from staff.
  Trials started by employees gave value in some places only, and that value depended on who adopted the tools and who
  kept them running.

The authors describe the work as qualitative: it is built from interviews, the value is the interviewees' own account,
and the authors ask for studies with measured figures to test it. The interviews are anonymous.

## Why it matters to Softanza

Softanza's Foundry is the part of Softanza that delivers a solution built from AI agents to a client. It delivers it as
one pack, signed so that the client can check where it came from. The pack's rules are written in code, and the
evidence that it works is graded by Testoor, Softanza's tool that checks tests and grades their evidence. The study
gives each pack two figures to carry. The first is the checking a pack creates. Every output a person must check takes
time from the role the pack was meant to free, and the study finds that this time is where work most often waits.
Evidence that a program can check shortens the time a person spends, which is why Softanza grades its evidence. The
second figure is how value is stated: as the output a pack adds and the workflow one person is now in charge of. That
is the measure the companies themselves used.

## What we do

- Route to the Foundry: each pack's delivery records the checking its outputs need and the minutes per item measured
  in the pilot, the first trial with a client, and states its value as output added beside any cost removed.
- Look again by 2027-02-24.

## Sources

- Nathan Wilmers, Maxim Massenkoff and Peter McCrory, Anthropic,
  [Working with AI](https://www.anthropic.com/research/working-with-ai), November 23, 2026, read 2026-11-24. The web
  page was read; the report's PDF, with its appendix and references, and the data inside the figures were left for a
  second reading. All figures are the authors' and the interviewees' own.
