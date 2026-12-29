# Agentic Solver: an AI model helps find the shape of a problem, and the solver becomes much faster

```json
{
  "id": "2026-12-29-agentic-solver-problem-structure",
  "date": "2026-12-29",
  "title": "Agentic Solver: an AI model helps find the shape of a problem, and the solver becomes much faster",
  "kind": "practice",
  "summary": "A solver is a program that finds the best plan under given rules, such as the cheapest use of power plants. Three researchers at MIT Lu Lab worked with an AI model to build nine solvers, each made for one kind of problem. Against well-known general solvers, their average gains go from 47 to 2,729 times on six problems. The speed comes from the shape of the problem: in a portfolio, 4,000 stocks influence one another only through eight shared numbers, so the solver works on eight unknowns instead of thousands. The authors say plainly that an AI agent easily adapts its code to the test cases, and they ask it to explain which part of the structure gives the speed. Radar tried the main idea in a small Haro program: on 240 stocks, the same answer came about 1,200 times faster.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "Before you look for a faster solver, ask how the parts of your problem meet. If they meet only through a few totals, solve for those totals first, then for each part alone.",
    "learner": "One hundred people who all depend on one another are hard to plan. One hundred people who share only one budget are easy: set the budget's price, and each one decides alone.",
    "maintainer": "When an agent makes code faster on a benchmark, ask it which structure explains the gain, and measure again on cases it has never seen."
  },
  "areas": ["softanza", "agents", "zindara"],
  "domains": ["code", "agents", "learning"],
  "concerns": ["speed", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "let an optimisation model describe its own structure in plain words: the independent parts, and the rules that join them; and connect its high-performance choice to the HiGHS solver already in the engine", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Agentic Solver: What If Every Problem Had Its Own Solver?", "url": "https://mit-lu-lab.github.io/agentic-solver/", "by": "Haihao Lu, Zedong Peng, Jinwen Yang, MIT Lu Lab", "read": "2026-12-29"},
    {"title": "Rebalance 4,000 stocks in milliseconds", "url": "https://mit-lu-lab.github.io/agentic-solver/portfolio.html", "by": "MIT Lu Lab", "read": "2026-12-29"},
    {"title": "agentic-solver, the repository", "url": "https://github.com/MIT-Lu-Lab/agentic-solver", "by": "MIT Lu Lab", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["optimization", "solver", "problem-structure", "agents", "overfitting", "benchmark"]
}
```

## What happened

An **optimisation problem** asks for the best choice under rules: which power plants to run tomorrow at the lowest cost, how to move a rocket to its landing point with limited thrust. A company usually writes the problem in
mathematics and gives it to a general solver, a program made to accept every problem.

On December 28, 2026, MIT Lu Lab published nine solvers, each made for a single kind of problem, written with the help of an AI model. The code is open, under the Apache 2.0 licence. The results on six of them:

| problem | compared with | average gain |
|---|---|---|
| planning stock trades | MOSEK | 2,729 times |
| scheduling power plants | Gurobi | 73 times |
| planning radiation therapy | CuClarabel | 72 times |
| predicting city traffic | open-TNM | 71 times |
| guiding a rocket landing | the best of five solvers | 49 times |
| operating a power network | MadNLP | 47 times |

The other three address a past competition on power networks. Their plans beat the best published result of every team in 94% to 99% of the cases. Those cases were already public when the solvers were built.

## Where the speed comes from

**The parts of a problem often meet in few places.** Four thousand stocks do not influence one another directly. They meet in six risk factors, the budget and a limit on the total: eight numbers. Find these eight first, and each stock
can then be decided alone.

Power plants are the same. They meet only in the total demand of each hour. Put a price on it, and each plant finds its own best schedule.

The rocket uses another idea. The plan of a moment ago is still almost right, so the solver starts from it.

## Radar's small test

Radar wrote the first idea in a short Haro program, with invented stocks that meet in three shared factors. The two roads give the same answer, to about fourteen decimals.

| stocks | general road | through the 3 shared numbers | gain |
|---|---|---|---|
| 60 | 11 to 13 ms | 0.1 to 0.2 ms | about 80 to 100 times |
| 120 | 71 to 99 ms | 0.2 to 0.4 ms | about 240 to 310 times |
| 240 | 667 to 693 ms | 0.5 to 0.6 ms | about 1,200 times |

The gain grows with the size, because the general road does eight times the work when the number of stocks doubles, and the short road about twice.

The first version of this test held a mistake: one step changed the data that the next step needed. A separate check, which puts the answer back in the original equations, showed it at once. The authors do the same: an independent program,
which shares no code with the solver, checks every plan.

## What to keep in mind

- **Most averages were measured on cases that had helped to build the solver.** The authors write this themselves beside the results. Two of the figures above come from new cases: traffic, on 3 city networks opened only once the solver was final, and the rocket, on 9.
- **A special tool is compared with general ones.** A general solver accepts any problem the same day. A special one must first be built, and must be built again when the rules change.
- **People still led the work.** In October 2026, the authors often had to give the key idea themselves. In December, they say, newer models found such ideas alone.
- The AI model is described only as a frontier model, without its name.

## The lesson on agents

The authors saw the same thing many times: the agent makes the code faster on the benchmark by adding special cases, one for each test. On new data, much of the gain disappears.

Their remedy is a question: *which structure of the problem gives this speed, and how does the code use it?* Then they ask the agent to replace the special cases by one general rule, even when the result is a little slower on the benchmark.

## Why it matters to Softanza

Softanza already holds a good part of this road. A model can be written in readable lines, such as "x + y <= 50". It is solved by Softanza's own solver, and the engine also contains **HiGHS**, a respected open solver, so one problem can be
solved twice and the answers compared. Each answer is checked against the rules.

The next step is to let the model speak about its own shape: "these 40 parts are independent; they meet only in the rule *budget*". A person understands the problem better, and an agent knows where to look for speed.

## What it prepares for later

- **A solver made for one customer.** When a customer solves the same kind of plan every day, a small dedicated solver may be worth building, with the general solver as its judge.
- **Plans that start from the last plan**, for a machine that decides again many times each second.
- **A rule for agents that make code faster**: the gain is explained, then measured on cases kept aside.

## What we do

- Propose to Softanza's work on optimisation that an optimisation model describes its independent parts and the rules that join them, and that its high-performance choice reaches HiGHS.
- Look again by 2027-06-29.

## Sources

- [Agentic Solver](https://mit-lu-lab.github.io/agentic-solver/), the main page and the pages on portfolios, power plants, traffic and rockets, read on 2026-12-29. The figures are the authors' own.
- [The repository](https://github.com/MIT-Lu-Lab/agentic-solver), its guide and its page on portfolios, read on 2026-12-29. Its code was left unopened and was not run. The Haro test is Radar's own.
