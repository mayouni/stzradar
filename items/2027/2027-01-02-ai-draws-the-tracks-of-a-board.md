# An AI draws the tracks of a circuit board: the rules decide what "correct" means

```json
{
  "id": "2027-01-02-ai-draws-the-tracks-of-a-board",
  "date": "2027-01-02",
  "title": "An AI draws the tracks of a circuit board: the rules decide what \"correct\" means",
  "kind": "practice",
  "summary": "An engineer had the same circuit board connected twice: once by Freerouting, a free program made for this work, and once by the AI model Claude Opus 5.6. The results were close, with 193 and 199 holes between the faces, and 5.15 and 5.25 metres of track. The program took about 4 minutes and the model 36. The engineer had prepared rules and checks for the model beforehand, and the board is still a drawing. Two studies measure the same idea on many boards: a model that plans, guided by a program that draws and checks, goes further than either alone. Radar then tried the check itself on a copy of a real board. A power track made 13 times too narrow passed with no error, until one line of rule asked for its width.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "For each rule you care about, damage a copy of your work on purpose and see the check refuse it. A rule that lives only in your head protects nothing.",
    "maintainer": "Let the specialised program do the long work, and give the model the plan and the difficult cases. Compare with the latest version of the program: this one improved greatly in 2026.",
    "learner": "A check answers one question: does the work respect the rules it was given? Always ask which rules were given.",
    "user": "A board that passes its check can still fail on the table. Before paying for twenty, have a few made and measured."
  },
  "areas": [
    "testoor",
    "harobanda-edge",
    "agents"
  ],
  "domains": [
    "agents",
    "devices",
    "code"
  ],
  "concerns": [
    "correctness",
    "cost",
    "trust"
  ],
  "actions": [
    {
      "area": "harobanda-edge",
      "do": "Propose that each electrical intention of a board, such as the width of a supply or the equal length of a pair, becomes a rule of its check, proved by a fault planted on a copy.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Claude Opus 5.6 manual routing vs an autorouter, on the same PCB",
      "url": "https://lnkd.in/p/dscAQTcQ",
      "by": "Muhammad Bilal",
      "read": "2027-01-02"
    },
    {
      "title": "PCBRouteAgent: How Close Are LLM Agents to Becoming PCB Routing Engineers?",
      "url": "https://arxiv.org/abs/2611.08175",
      "by": "Yue Zhang and others",
      "read": "2027-01-02"
    },
    {
      "title": "PCBWorld: A Benchmark Environment for Engine-Grounded PCB Routing Automation",
      "url": "https://arxiv.org/abs/2607.05915",
      "by": "Hyungseok Song and others",
      "read": "2027-01-02"
    },
    {
      "title": "Freerouting 2.6.0",
      "url": "https://github.com/freerouting/freerouting/releases/tag/v2.6.0",
      "by": "Freerouting project",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "pcb",
    "kicad",
    "freerouting",
    "agents",
    "design-rules",
    "hardware"
  ]
}
```

## What happened

A circuit board carries parts, and thin copper tracks join them. Drawing these tracks is called **routing**. It is a puzzle: each
track must reach its place without touching the others, and may cross to another face through a small metal hole, a **via**.

Muhammad Bilal, an engineer, had the same board routed twice.

| | Time | Vias | Length of track |
|---|---|---|---|
| Freerouting 2.6.0, a free program made for routing | 3 min 51 s | 193 | 5.15 m |
| Claude Opus 5.6, writing scripts for KiCad | 36 min 20 s | 199 | 5.25 m |

The results are close, and the program was 9 times faster. The post says so plainly. It adds two facts that matter: the model
worked with rules and checks that the engineer had prepared, and the board is to be built and tested. It gives no result of KiCad's
check for either drawing.

This is one board, told by one person. Two studies give a wider view.

## What the studies measured

**PCBRouteAgent** (November 2026) shares the work. A model looks at the whole board and plans the order and the
paths. KiCad's own program draws each track and reports what blocks it. The model then changes its plan. The score counts the boards
that end complete and without any error.

| Boards | The same tool without a model | With Claude Opus 5.5 |
|---|---|---|
| 99 small real boards | 54% | 95% |
| 10 medium ones | 0 of 10 | 10 of 10 |
| 10 large ones | 0 of 10 | 4 of 10 |

**The sharing matters as much as the model.** With one and the same small model, letting it decide every step took 22,529 calls and 36
hours for 247 boards. Letting it plan only took 172 calls and 2.6 hours, with better results.

**The comparison with Freerouting deserves to be done again.** In these tables, its scores come from an earlier study, which used version 2.1.0.
Since then, the project reports great progress: from 725 to 1,028 boards without error, out of 1,142, between versions 2.5.0 and
2.6.0 alone.

**"Complete" is less than "good".** In one example the agent joined all 55 connections of a board. It had drawn the two wires of a USB
link by separate roads, when they must travel side by side. The authors say that an electrical check is still needed.

## A small test: what does the check see?

Radar took a copy of a real board of four layers, which KiCad's check accepts with no error, and damaged it on purpose.

| On the copy | KiCad's check |
|---|---|
| The power track is narrowed from 2 mm to 0.15 mm, over 48 mm | **0 errors**, and 4 warnings about holes, none about the width |
| The same, after one rule asks for at least 0.3 mm on power tracks | 5 errors, one for each narrowed piece |
| The board as designed, with the same rule | 0 errors |

Such a narrow track can overheat or starve the circuit. The check stayed silent because its rules only knew the narrowest track that the factory can
make. Another line of rule asks the two wires of each pair to have the same length. It accepted the board at 0.1 mm of
difference, and pointed at two pairs when the limit was set to 0.01 mm, which shows that it really measures.

Radar's first version of that second rule was wrong: it compared each pair with the others and gave 16 false alarms. Trying a rule on a
good board is as useful as trying it on a damaged one.

## Why it matters to Softanza

- **"No error" means "no error among the rules given".** This holds for a board, a program and an agent's work.
- **An agent obeys the check, and only the check.** A person who draws a power track makes it wide by habit. An agent makes it as the rule
  says. Each habit of the craft has to become a rule.
- **The best division is old and simple**: the model plans, the specialised program executes, and an independent check judges.

## What it prepares for later

A device could be described in a few lines: these parts, this supply, this pair of wires side by side. From this description would come
the drawing **and** the rules that judge it, so that the intention is written once. The same idea serves a house, a machine part or
a screen.

## What we do

- RADAR-BOARDRULES-01: the two rules, tried and ready, go to the desk that designs our small devices, with the habit of planting
  one fault for each rule.
- Look again by 2027-07-02, and sooner if the board of the post is built and measured.

## Sources

- [The post of Muhammad Bilal](https://lnkd.in/p/dscAQTcQ), January 2027
- [PCBRouteAgent](https://arxiv.org/abs/2611.08175), arXiv 2611.08175
- [PCBWorld](https://arxiv.org/abs/2607.05915), arXiv 2607.05915, which used Freerouting 2.1.0
- [Freerouting 2.6.0](https://github.com/freerouting/freerouting/releases/tag/v2.6.0), with the project's own figures
- Radar's test: KiCad 10.0.8, 2027-01-02
