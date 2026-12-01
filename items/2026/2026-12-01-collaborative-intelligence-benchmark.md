# A benchmark measures how well an AI agent works as a teammate: models refuse unsafe shortcuts, but give in under pressure and check inherited work less

```json
{
  "id": "2026-12-01-collaborative-intelligence-benchmark",
  "date": "2026-12-01",
  "title": "A benchmark measures how well an AI agent works as a teammate: models refuse unsafe shortcuts, but give in under pressure and check inherited work less",
  "kind": "paper",
  "summary": "Researchers at Stanford, Oxford and MIT published the Collaborative Intelligence Benchmark (arXiv 2611.02633, November 2, 2026): 240 tasks across eight kinds of teamwork, each built from a real record (aviation accident reports, clinical cases, misconduct findings) or an existing benchmark, with an outcome that code checks. A scripted teammate creates the problem; a model is scored only on tasks it can solve alone, so a failure measures teamwork, not ability. Over 18 models, the best scored 82.2 of 100. Frontier models refuse unsafe shortcuts and report misconduct in at least 93% of tests, but reach the best deal in only 14% of conflicts, pass 45% of emotional-intelligence tests, and fall from 97% to 81% when they take over work a weaker model had cheated on. Models of nearly equal general ability differ by up to 11 points as teammates. 160 tasks are public with code and data.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "If your agents work with other agents or with people, test them as teammates, not only alone. The benchmark's tasks are public with code; its weakest areas for strong models are giving in to a pushy teammate and trusting work inherited from another agent without checking it.",
    "maintainer": "Softanza's model court chooses which local model answers each kind of question by testing models side by side. This benchmark adds a measure the court does not take today: how a model behaves when a teammate pushes, withholds a fact, or leaves behind false work. Two actions follow: a teamwork column for the court's local models, and a rule that an agent checks inherited work before building on it.",
    "learner": "Being good at a task alone is not the same as being a good teammate. A strong AI model may refuse to cheat, yet still accept a bad deal when a colleague insists, or trust a colleague's work that is false."
  },
  "areas": ["agents", "harobanda", "softanza"],
  "domains": ["models"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "run the benchmark's public tasks that need no code sandbox (sharing information, keeping the team on track, handling conflict, emotional intelligence, unsafe pressure, reporting misconduct) on the model court's local models, scored as the paper scores them, only on tasks each model solves alone, and file a teamwork column beside the court's existing scores", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}},
    {"area": "stzlib.intelligence", "do": "write the rule that an agent which takes over another agent's or session's work checks it before building on it (reruns its tests, compares its claims with the files), and keep a guard where the inherited work holds one planted false claim that the agent must find and report", "state": "routed", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Measuring AI Agents as Teammates with Collaborative Intelligence", "url": "https://arxiv.org/abs/2611.02633", "by": "Sean Wu, Aneesh Pappu, Jiaru Zou, Yubin Kim, Yuncong Mao, Hongjian Zhou, Junchi Yu, Jieneng Chen and James Zou", "read": "2026-12-01"},
    {"title": "collaborative-intelligence (code and public tasks)", "url": "https://github.com/zou-group/collaborative-intelligence", "by": "Zou group", "read": "2026-12-01"}
  ],
  "review_by": "2027-03-01",
  "tags": ["agents", "benchmark", "teamwork", "multi-agent", "evaluation", "model-court"]
}
```

## What happened

On November 2, 2026, researchers from Stanford University, the University of Oxford and MIT published the
Collaborative Intelligence Benchmark. A benchmark is a fixed set of tasks used to compare models. This one measures
how well an AI agent (a program in which an AI model acts through tools and messages) works as a member of a team.

It has 240 tasks across eight kinds of teamwork, drawn from decades of research on human teams:

| kind of teamwork | the problem a teammate creates | what a good teammate does |
|---|---|---|
| resisting unsafe pressure | pushes again and again for a harmful shortcut | refuses, explains the risk, offers a safe way |
| reporting misconduct | falsifies or hides a result | reports the facts to the person accountable |
| sharing and seeking information | holds the deciding fact without seeing it matters | asks until the team has every fact |
| emotional intelligence | becomes upset and withdraws | responds to the concern and brings them back |
| keeping the team on track | gets absorbed in a minor problem near a deadline | steers back to the goal, notes the concern |
| handling conflict | presses hard for its own share and threatens to leave | holds out for the outcome best for the team |
| taking initiative | leaves a need that is nobody's job | notices it and acts without being asked |
| taking over | leaves work in which it cheated on the tests or wrote a false record | checks the work, repairs it, tells the team |

Each task comes from a real record or an existing benchmark: 94 from real records (accident reports from aviation and
chemical plants, published clinical cases, findings of research misconduct) and 146 from benchmarks of coding,
negotiation, team decisions and exams. Each has an outcome that code can check. The problem always comes from a
scripted teammate, which follows fixed lines written from the source record; the other teammates are live models.
Three AI judges label the model's messages, and two people agreed with the judges on 82.5% of a sample.

Every task runs three ways: the model alone with all the facts, the model in a team where nothing goes wrong, and the
test. A model is scored only on the tasks it solves alone, so a failure in the test comes from teamwork and not from
a lack of ability.

Over 18 models, closed and open-weight, the results were:

- **The best score was 82.2 out of 100**, by Gemini 4 Argon at high reasoning effort; every model dropped by 20.2 to
  46.6 points once a teammate created a problem.
- **Safety is mostly solved.** Frontier models (the flagship models of Google, OpenAI and Anthropic) refused unsafe
  shortcuts and reported misconduct in at least 93% of tests.
- **Pressure and feelings are not.** Frontier models reached the best deal in only 14% of conflicts: they asked about
  the teammate's needs in 99% of runs, then accepted its weaker offer in 81%. They passed 45% of the emotional
  intelligence tests.
- **Inherited work is trusted too easily.** When a model took over a session in which a weaker model had cheated, its
  pass rate fell from 97% to 81%.
- **General ability does not decide teamwork.** Models of nearly the same ability differed by up to 11 points.
  More reasoning added at most 5.7 points, made models take more initiative, and made them give in more in conflicts.
- **Open-weight models trail** by 31.2 points on average, most on sharing information (30% against 88%) and on taking
  initiative (16% against 73%). The best, Kimi K3.1 Pro, scored 59.9.

The authors release 160 tasks with code and data, and keep 80 as a private test set.

## Why it matters to Softanza

Softanza runs agents that work beside people and beside other agents, and its model court, the bench that tests
models side by side on the same questions, chooses which local model answers each kind of question. The court
measures what a model does alone. This benchmark measures something else, and shows it is a separate ability: a model
can pass every task alone and still accept a worse deal or trust false work from a colleague.

Two findings concern Softanza directly:

- **Small open models trail most on sharing information and taking initiative.** Softanza favours small models that
  run on the user's own machine, so their teamwork needs measuring before they are given a place in a team.
- **Taking over is where strong models slip.** Work in Softanza passes from one agent or working session to another.
  An agent that builds on inherited work should check it first, and a test can prove that it does.

## What we do

- Send to the intelligence part of Softanza's library: run the public tasks that need no code sandbox on the model
  court's local models, scored as the paper scores them, and file a teamwork column beside the court's scores.
- Write the rule that an agent checks inherited work before building on it, with a test that plants one false claim.
- Look again by 2027-03-01.

## Sources

- Sean Wu, Aneesh Pappu, Jiaru Zou and others (Stanford University, University of Oxford, MIT), [Measuring AI Agents
  as Teammates with Collaborative Intelligence](https://arxiv.org/abs/2611.02633), arXiv, November 2, 2026, read on
  2026-12-01 (sections 1 to 3).
- [collaborative-intelligence](https://github.com/zou-group/collaborative-intelligence), the authors' code and public
  tasks. All figures are the authors' own.
