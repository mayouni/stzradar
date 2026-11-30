# Microsoft announces seven MAI models at its Ignite conference, among them a coding model priced against GPT-6.1 Sol and Claude Opus 5.5 and a model that chooses which model answers, built on Gemma 4; Softanza states the price behind every comparison and measures its own way of choosing

```json
{
  "id": "2026-11-24-microsoft-mai-ignite",
  "date": "2026-11-24",
  "updated": "2026-11-30",
  "title": "Microsoft announces seven MAI models at its Ignite conference, among them a coding model priced against GPT-6.1 Sol and Claude Opus 5.5 and a model that chooses which model answers, built on Gemma 4; Softanza states the price behind every comparison and measures its own way of choosing",
  "kind": "release",
  "summary": "At Ignite, Microsoft's yearly conference, on November 17, 2026, Microsoft AI announced seven AI models: MAI Code 2 and MAI Code 2 Flash for writing code, MAI Cyber 2 Flash for defending computer systems, MAI Image 2.7 and MAI Image 2.7 Flash for images, MAI Realtime 1 for live spoken conversation, and Microsoft Decision 1.1 for routing, that is, choosing which model answers each request inside an application. Microsoft states that MAI Code 2 reaches 98% of the performance of OpenAI's GPT-6.1 Sol at 40% of its cost, and 96% of Anthropic's Claude Opus 5.5 at 5% of its cost, averaged over four coding tests, with MAI Code 2's cost taken at its promotional price, half its normal price. MAI Realtime 1 costs $0.01 per minute of audio. Decision 1.1 is built on Gemma 4 26B A4B, an open model, and is described as 50 times faster and 79 times cheaper than GPT-6.1 Sol. The coding models are in GitHub Copilot, Microsoft's coding assistant; none of the seven is released as open weights, trained numbers anyone can download. The figures are Microsoft's own.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A model said to cost a fraction of another is a claim about two things: the score and the price. Microsoft's figure of 5% of Claude Opus 5.5's cost uses MAI Code 2's promotional price, half its normal price; read the footnote before the headline.",
    "maintainer": "A large AI company now sells routing, the choice of which model answers a request, as a model of its own, built on an open model. Softanza chooses models with its model court, its bench that tests models side by side, by measured results for each task. The court's own figures as a router, cost per decision and cost per correct answer, are the comparison this release invites."
  },
  "areas": ["aicha", "agents"],
  "domains": ["models", "code"],
  "concerns": ["cost", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "measure the model court's choice of model on its bench as a router: its cost per decision, the share of tasks where it picks the model that scores best, and the cost per correct answer compared with always running the single best model; and state in every published cost comparison whether the price is the normal list price", "state": "routed", "dates": {"proposed": "2026-11-24", "routed": "2026-11-24"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Seven new world-class models at scalable price-performance", "url": "https://microsoft.ai/news/microsoft-ignite-2026/", "by": "Microsoft AI", "read": "2026-11-24"},
    {"title": "Introducing MAI Code 2 and MAI Code 2 Flash", "url": "https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/", "by": "Microsoft AI", "read": "2026-11-24"},
    {"title": "Introducing MAI Cyber 2 Flash", "url": "https://microsoft.ai/news/introducing-mai-cyber-2-flash/", "by": "Microsoft AI", "read": "2026-11-24"},
    {"title": "Introducing MAI Image 2.7", "url": "https://microsoft.ai/news/introducing-mai-image-2-7/", "by": "Microsoft AI", "read": "2026-11-24"},
    {"title": "Introducing MAI Realtime 1", "url": "https://microsoft.ai/news/introducing-mai-realtime-1/", "by": "Microsoft AI", "read": "2026-11-24"},
    {"title": "MAI Code 2 and MAI Code 2 Flash in GitHub Copilot", "url": "https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot/", "by": "GitHub", "read": "2026-11-24"}
  ],
  "review_by": "2027-02-24",
  "tags": ["microsoft", "mai", "ignite", "coding-models", "model-routing", "speech", "pricing"]
}
```

## What happened

Microsoft AI, Microsoft's group that builds its own AI models, announced seven models at Ignite, Microsoft's yearly
conference, in San Francisco on November 17, 2026. In the table, a token is a piece of a word, the unit in which text
models are billed, and Elo is a score computed from many comparisons in which people pick the better of two results.

| model | for | Microsoft's figures |
|---|---|---|
| MAI Code 2 | demanding coding tasks that an agent carries out in many steps | 98% of GPT-6.1 Sol's performance at 40% of the cost; 96% of Claude Opus 5.5's at 5% |
| MAI Code 2 Flash | everyday coding in large amounts | comparable to GPT-6 Luna and Claude Haiku 5.5 at 65% and 20% of the cost |
| MAI Cyber 2 Flash | defending computer systems | 92.3% on CyberGym-E2E against 91.5% for GPT-6 Astra; $0.10 / $0.50 per million tokens in / out |
| MAI Image 2.7 | making and editing images | first on AA-Image-Editing v2.1 (1,215 Elo); about $35 per 1,000 images |
| MAI Image 2.7 Flash | images in large amounts | about $10 per 1,000 images |
| MAI Realtime 1 | live spoken conversation, speech in and speech out | $0.01 per minute of audio, reasoning billed separately |
| Microsoft Decision 1.1 | choosing which model answers each request inside an application | 68 on the Artificial Analysis Decision Index v2.1; built on Gemma 4 26B A4B |

**How the coding figures are made.** Performance is a score averaged over four coding tests: DeepSWE 1.1, Terminal
Bench 2.1, SWE-Atlas and FrontierCode v1.1. Every model ran at its highest reasoning effort, the setting that lets it
think longest. Three of the four tests ran on Microsoft's internal testing system through the GitHub Copilot CLI, the
command-line version of Microsoft's coding assistant. MAI Code 2's cost is taken at its promotional price, half its
normal price. Microsoft writes that the models are tuned for everyday work rather than the hardest or longest tasks an
agent carries out.

**Where they run.** Both coding models are in GitHub Copilot, paid for by use; MAI Code 2 Flash is also on the free
plan. MAI Cyber 2 Flash runs inside Microsoft's security products. The image models and Decision 1.1 are offered
through Foundry, Microsoft's service for using AI models, and other platforms; MAI Realtime 1 is open to a limited
group of users first. Under MAI Licensed Weights, a customer can run a model's trained numbers inside its own part of
Azure, Microsoft's cloud; the numbers are not published.

A press summary of the event listed MAI Transcribe 2 among the seven: Microsoft launched it on September 3, 2026. A
widely shared photo of a slide naming MAI Image-2.5, Transcribe-1.5, Thinking-1, Voice-2 and Code-1-Flash comes from
Microsoft Build, another Microsoft conference, in June 2026.

## Why it matters to Softanza

Two parts of this release concern Softanza.

First, Microsoft now sells routing, the choice of which model answers a request, as a model of its own. It is built on
an open model and priced as a fraction of the largest models. Softanza makes the same choice with its model court, a
bench that tests models side by side and chooses a model for each kind of task by measured results. The release
invites the same figures for the court: what one decision costs, how often it picks the best model, and the cost of
each correct answer.

Second, the headline price comparisons rest on a promotional price stated in a footnote. Softanza's own comparisons
state the price they used beside every comparison.

## What we do

- Route to Softanza's work on models the court's figures as a router, and a stated price basis for every cost
  comparison.
- Look again by 2027-02-24, when the promotional price has ended.

## Sources

- Microsoft AI, [the Ignite announcement](https://microsoft.ai/news/microsoft-ignite-2026/) and the pages of
  [MAI Code 2](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/),
  [MAI Cyber 2 Flash](https://microsoft.ai/news/introducing-mai-cyber-2-flash/),
  [MAI Image 2.7](https://microsoft.ai/news/introducing-mai-image-2-7/) and
  [MAI Realtime 1](https://microsoft.ai/news/introducing-mai-realtime-1/), November 17, 2026, and GitHub's
  [changelog](https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot/), read
  2026-11-24 through a tool that summarises pages. Microsoft's Book of News, its collection of the event's
  announcements, was read in part.
  All figures are Microsoft's own.
