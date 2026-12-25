# General AI models drive a simulated car as well as a specialist, in a simulator that waits for their answer

```json
{
  "id": "2026-12-25-general-models-driving-simulator",
  "date": "2026-12-25",
  "title": "General AI models drive a simulated car as well as a specialist, in a simulator that waits for their answer",
  "kind": "paper",
  "summary": "A paper of 2026-12-22 lets general models such as GPT-6.2 Sol and Claude Fable 5.2 drive a car in the CARLA simulator, with instructions in plain language and no training in driving. They score about as well as SimLingo, a model made for driving, and hold up much better when the scene is unfamiliar. Clear written instructions raise the score of GPT-6.2 Sol from 80.69 to 84.98. One condition decides how to read these results: the simulator stops while the model thinks. GPT-6.2 Sol takes about 26 seconds for a decision that a moving car needs every quarter of a second. The authors say so in the paper, and call real-time use impractical today.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When your test pauses the world while a model thinks, write the thinking time beside the score, and beside it the time the real task allows. Here the gap is about 100 to 1.",
    "learner": "A score answers the question of the test, and only that one. This test asks if the model chooses well when it has all the time it wants. Driving also asks if it chooses in time.",
    "maintainer": "For a machine that moves, use a large model to examine cases and write rules ahead of time, and a small fast program to act."
  },
  "areas": ["stzlib.intelligence", "agents", "testoor"],
  "domains": ["models", "agents", "devices"],
  "concerns": ["speed", "correctness", "cost", "trust"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "Frontier Models are Strong Closed-Loop Drivers", "url": "https://arxiv.org/abs/2612.37685", "by": "Liangyu Zhong, Joachim Sicking, Yi Wang, Fabian Hueger and Hanno Gottschalk", "read": "2026-12-25"}
  ],
  "review_by": "2027-06-25",
  "tags": ["driving", "simulation", "latency", "evaluation", "vision"]
}
```

## What happened

Models made for driving are trained on driving scenes. This paper asks whether a general model, the kind used for
writing and coding, can drive with none of that training. The model receives pictures from the car and a route in plain
words, and answers with a speed and a path. A simple controller then moves the car.

Six general models were tested on 420 short routes in a simulator, against SimLingo, a model made for driving.

| what was measured | GPT-6.2 Sol | SimLingo |
|---|---|---|
| score on the standard routes, out of 100 | 80.69 | 79.82 |
| the same, with clear written instructions | 84.98 | |
| collisions | 55 | 104 |
| collisions that could have been avoided | 16 | 78 |
| routes failed for taking too long | 69 | 70 |

On unfamiliar scenes SimLingo loses 13.57 points, and the general models lose 0.8 on average.

**The simulator waits.** Four times for each simulated second, the simulator stops and asks the model what to do.
GPT-6.2 Sol answers after 25.7 seconds on average. A real car needs the answer within a quarter of a second, about
100 times sooner. The paper reports this openly, in its conclusion and in an appendix.

**Other points for reading the scores.**

- Each model drove the main routes once, because of the price: about 1.62 dollars a route for GPT-6.2 Sol and 7.88 for
  Claude Fable 5.2. Small differences between scores can come from chance.
- A route lasts at most 50 seconds.
- The general models are careful to the point of waiting too long at junctions and obstacles. The written instructions
  were made to correct that.
- When an emergency vehicle came from behind, GPT-6.1 Sol failed to give way in all 30 trials, half of them with a view
  all around the car.

## Why it matters to Softanza

Two lessons carry over.

**Plain instructions change behaviour.** Telling the model when to move on, and asking it to describe the others on the
road before deciding, gained more than 4 points with no training. The same work on instructions pays in any agent.

**A test must state its clock.** A model that decides well with unlimited time can be useful, for studying difficult
cases or writing rules in advance. For acting in the moment, Softanza keeps the split it already favours: a small, fast
program acts within its time, and the large model is consulted where waiting is allowed.

## What we do

- Keep the paper as an example of a score to read together with its time.
- Look again by 2027-06-25.

## Sources

- Liangyu Zhong and others, [Frontier Models are Strong Closed-Loop Drivers](https://arxiv.org/abs/2612.37685),
  2026-12-22. The figures are the authors' own.
- Radar's entry on [a cascade for camera pictures](2026-12-24-vision-cascade-camera-frames.md), where fast models answer
  first.
