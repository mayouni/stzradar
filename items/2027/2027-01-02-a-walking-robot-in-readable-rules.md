# A walking robot in 1,599 readable lines, written by agents

```json
{
  "id": "2027-01-02-a-walking-robot-in-readable-rules",
  "date": "2027-01-02",
  "title": "A walking robot in 1,599 readable lines, written by agents",
  "kind": "practice",
  "summary": "A robot with two legs usually learns to walk by training a neural network. Researchers at the University of Minnesota asked coding agents to write the rules of walking as an ordinary program instead: 1,599 lines of C++ and 44 settings. In simulation, along 39 corridors, the program covered 97.8% of the distance on average and a public learned controller 98.7%. Radar recounted the published trials: the averages are right, and the program fails badly more often, 43 times against 11 in 3,744 starts. Their earlier program, which chooses how a robot hand takes an object, matched or beat a learned model. What to keep: try readable rules before a model, accept a change only when it wins on fresh cases, and count the bad cases beside the average.",
  "stance": "learn",
  "relevance": "high",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "Before training a model for a narrow task, ask an agent for a readable program and give both the same test. The program may be enough, and you can correct it.",
    "maintainer": "Keep a change only when it wins by more than two standard errors on cases it was not tuned on. Publish the number of serious failures beside the average.",
    "learner": "An average of 97.8% against 98.7% looks like a tie. Count the walks that stopped before half of the way: 43 against 11. Always look behind an average.",
    "user": "The robot walks in a simulation that you can drive in the browser. The authors announce trials on the real robot."
  },
  "areas": [
    "foundry",
    "testoor",
    "harobanda-edge",
    "zindara"
  ],
  "domains": [
    "code",
    "agents",
    "devices"
  ],
  "concerns": [
    "trust",
    "correctness",
    "clarity",
    "cost"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Propose that a readable program written by an agent takes the same test as each small model for a narrow task, that a change is kept only when it wins on fresh cases, and that serious failures are counted beside the average.",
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
      "title": "Old Ideas, New Authors: Agent-Tuned Classical Controllers for Perceptive Humanoid Locomotion",
      "url": "https://rpm-lab-umn.github.io/perceptive-locomotion/",
      "by": "Srinivas Kantha Reddy, Avinash Siravuru, Karthik Desingh",
      "read": "2027-01-02"
    },
    {
      "title": "The controller and its demonstration (code)",
      "url": "https://github.com/sri299792458/perceptive-humanoid-locomotion",
      "by": "Srinivas Kantha Reddy",
      "read": "2027-01-02"
    },
    {
      "title": "Old Ideas, New Authors: Agent-Tuned Grasp Programs Rival Learned Models",
      "url": "https://rpm-lab-umn.github.io/graspprog/",
      "by": "Srinivas Kantha Reddy, Avinash Siravuru, Karthik Desingh",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of the walking controller",
      "url": "https://lnkd.in/p/diN7D6kF",
      "by": "Srinivas Kantha Reddy",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "coding-agents",
    "robotics",
    "control",
    "readable-rules",
    "evaluation",
    "simulation"
  ]
}
```

## What happened

At the turn of the year, three researchers published a program that makes a humanoid robot, the Unitree G1, walk in simulation over
stairs, stones and gaps. The rules come from classical robotics, some of them more than twenty years old. The authors are
new: **coding agents wrote the rules, tested them, looked at the falls and corrected them**, guided by people.

The result is a program of 1,599 lines with 44 settings. Fifty times a second, it looks at two small squares of ground, updates a
small map, and decides where and when the foot lands. A person can read each of these decisions.

The opponent is a public controller trained by reinforcement learning, which means that a neural network practised until it
walked. It looks at the same quantity of ground.

## What the trials say

The authors publish every trial, and Radar recounted them.

| In 39 corridors, 3,744 starts each | The readable program | The learned controller |
|---|---|---|
| Average distance covered | 97.8% | 98.7% |
| Walks that covered less than 90% | 187 | 121 |
| Walks that covered less than half | 43 | 11 |

- **The averages are exact.** The learned controller leads by 0.9 point. Taking the 39 corridors as the sample, the true lead lies
  between about 0.1 and 2 points.
- **The average hides the serious failures**: about four times more for the program.
- **Each one has its ground.** On floors with irregular height, the program covers 88.7% and the learned one 96.7%. Across gaps, the
  program leads: 99.3% against 97.2%.
- **A second test sets aside falls in the first three seconds**, and the authors say so. With those falls included, the program falls
  in 78 trials of 1,224 and the learned controller in 59.

The opponent is the demonstration version of the learned controller; its authors have a later one. The agents also practised on the
same families of ground as the test. And all of this is simulation: trials on the real robot are announced.

## The earlier work is the stronger proof

The same team first asked agents for a program that decides how a robot hand takes an object. On 4,804 objects from a collection
that neither side had used, the program scored higher than a well-known learned model. In a simulated arm
fetching objects from clutter, it succeeded in 341 tasks of 588, against 314. On a real arm, with 25 placements, it held the object 18 times and
the learned model 19: a tie.

Two details deserve attention:

- **The rule for keeping a change.** Each change was tried on about 1,000 fresh objects, and kept only if it won by more than two standard
  errors, that is, by clearly more than chance explains. Radar measured what this rule is worth with 200 simulated changes that
  improve nothing. "Keep it if the score is higher" keeps about 100 of them. The rule of the authors keeps about 3.
- **The change of hand.** To move to a different gripper, they changed its dimensions and one rule. A learned model would normally ask for
  new examples.

## What the announcement says too quickly

- **"How close to a learned policy?"** Close on average, and further away when the ground is irregular or when serious failures are counted.
- **The cost of the work** is unknown: the authors say that they did not measure how much engineering time the agents saved.
- **44 settings** is the count of what was tuned. The code also holds fixed dimensions and thresholds.
- **The code is public without a stated licence.** One may read it and learn from it; using it needs the permission of its authors.

## Why it matters to Softanza

- **It is the question Softanza asks every day**: which part of a task belongs to a program, and which part to a model? For a narrow task
  with a clear measure, agents have moved this border in favour of the program. Softanza's design gives each capability a floor, a version that
  works by rules alone; an agent can now raise this floor.
- **A program can be corrected at the right place.** When the foot lands badly, the authors open the map and the score of each landing. In
  one step, a single rule moved the foot 14.7 cm farther and 60 ms later, and they can show it.
- **The agent works before, the program works after.** The model is paid once, to write. What runs is small, repeatable and free of
  any call to a model.

## What it prepares for later

The authors ask whether code could become the language between an assistant that decides and a machine that acts. For a small device
the answer is attractive: the assistant proposes a change to a readable rule, a test accepts or refuses it on fresh cases, a person
reads the difference, and the device receives an ordinary program.

## What we do

- RADAR-RULESFIRST-01, to the intelligence desk: a readable program as the first opponent of each small model, the rule for keeping a
  change, and the count of serious failures beside the average.
- Look again by 2027-07-02 for the results on the real robot.

## Sources

- [The article on walking](https://rpm-lab-umn.github.io/perceptive-locomotion/), with a simulation to drive and every trial to download
- [The code of the controller](https://github.com/sri299792458/perceptive-humanoid-locomotion)
- [The article on grasping](https://rpm-lab-umn.github.io/graspprog/), and [its paper](https://arxiv.org/abs/2612.50692), arXiv 2612.50692
- [The announcement](https://lnkd.in/p/diN7D6kF)
- Radar read the articles and recounted the published trials; it did not run the controller
