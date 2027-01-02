# ASTER: say what moves, and the model draws what follows

```json
{
  "id": "2027-01-02-aster-say-what-moves",
  "date": "2027-01-02",
  "title": "ASTER: say what moves, and the model draws what follows",
  "kind": "release",
  "summary": "ASTER is a model from NVIDIA that receives a first picture and the path of one moving thing, a hand, a tool or a ball, and produces a short video of what happens around it. Robots, human hands and simulated objects are all described in the same way, by points that move in space, so 80,000 hours of very different videos could train one model. Its error is 19.3% lower than that of the model it started from. The weights are free and need a graphics card of 80 gigabytes. Its authors say it works offline, and knows where a thing goes, never how hard it pushes. Two of their tests are useful to everyone: give the model the wrong input and see whether its answer changes, and judge how a result was reached beside the result itself.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "Before you trust a model that reads an input, exchange that input for another one. If the answer stays the same, the model was guessing from the rest.",
    "maintainer": "Score the way beside the result. Here, 12 of the 20 good results of a rival model were reached by an impossible path.",
    "learner": "A video can look right and be physically wrong. Watch the moment of contact: does the paint appear where the roller touches, and after it arrives?",
    "user": "These videos are predictions drawn by a model. They show what is likely to be seen, and a real trial still decides."
  },
  "areas": [
    "testoor",
    "foundry",
    "harobanda-edge",
    "zindara"
  ],
  "domains": [
    "models",
    "devices",
    "agents"
  ],
  "concerns": [
    "correctness",
    "trust",
    "cost"
  ],
  "actions": [
    {
      "area": "testoor",
      "do": "Propose a test for programs that use a model: exchange the input for that of another case, and expect the answer to change; and score the path beside the result.",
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
      "title": "ASTER: Interaction Pretraining for Video World Simulator",
      "url": "https://arxiv.org/abs/2612.49319",
      "by": "Haoyang Li and others, NVIDIA",
      "read": "2027-01-02"
    },
    {
      "title": "ASTER (weights and model card)",
      "url": "https://huggingface.co/nvidia/ASTER",
      "by": "NVIDIA",
      "read": "2027-01-02"
    },
    {
      "title": "ASTER: Scaling Physical Interaction in Video World Models",
      "url": "https://haoyangli16.github.io/blog/aster/",
      "by": "Haoyang Li",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of ASTER",
      "url": "https://lnkd.in/p/dMkcjtcU",
      "by": "Javier Medel",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "world-model",
    "robotics",
    "video",
    "nvidia",
    "evaluation",
    "simulation"
  ]
}
```

## What happened

On December 30, 2026, a team at NVIDIA published ASTER and gave away its weights, under the OpenMDW 1.1 licence, which permits
free use. It belongs to the family called world models: programs that predict how a scene continues.

You give it one picture and one movement: the path of a gripper, a hand, a paint roller or a ball. It draws a short video of the
consequences: the cloth folds, the paint stays on the wall, the pins fall. The movement is supplied. Everything else is predicted.

## The good idea: one way to describe every action

A robot records the angles of its joints. A film shows a human hand. A simulator records the position of objects. These
descriptions do not combine, so each model used to learn from one kind only.

ASTER writes all of them in one form: **points that move in space, and the position of the camera**. It says what moves and
stops there; the consequence stays for the model to find. Thirteen collections of videos, about 80,000 hours, could then
train one model. Films of hands and of simulated objects even improved the predictions about robots: in five domains of
six, the mixture did better than robot data alone.

## Two tests worth copying

**Exchange the input.** A model can produce a beautiful video while ignoring the movement it received. To find out, the authors kept
the picture and gave the movement of another video. If the model uses the movement, its error must rise. With the
starting model, it stayed the same in one robot collection: the movement was ignored. With ASTER, it rose clearly. The test also
shows where ASTER itself pays no attention to the movement: in the collection of simulated collisions.

**Judge the way, beside the result.** In a test of painting and laser cutting, two people looked at each video twice, without
knowing its author: is the final picture right, and was it made in a possible way?

| | Right result | Reached in a possible way |
|---|---|---|
| ASTER, after training on these tasks | 83% | 73% |
| A video model guided by text | 42% | 17% |

For the second model, 12 of its 20 right results were impossible: the paint appeared before the roller arrived. A test that
looks only at the end would have counted them as successes.

## What the announcement says too quickly

- **Robots that rehearse in imagination** are a direction for later. The model computes its video in many passes, too slowly to guide a
  machine in action. The authors say so.
- **The egg, the bowling ball and the rope** shown in the paper come after extra training for each task.
- **Force is absent.** Two pushes along the same path, one gentle and one strong, look the same to the model. Weight and friction
  reach it only through what can be seen.
- **It follows the numbers more than the picture.** When the path starts slightly beside the visible roller, the model sometimes
  draws a second roller. In a test of 26 short clips with a modified picture, 12 were clean, 9 had small faults and 5 failed.
- **It is a large machine**: 29 gigabytes of weights, a card of 80 gigabytes, and 77,000 hours of graphics cards to train it. On January 2,
  2027, the address given for the code answers "page not found", while the weights can be downloaded.

## Why it matters to Softanza

- **The exchange test is cheap and general.** An assistant that answers from a document, a program that reads a picture, a
  model that hears a voice: give each one the input of another case. An answer that does not move was never read from the input.
- **The result is half of the proof.** An agent may reach a green test by a path that its owner would refuse. Its path
  deserves its own score.
- **Say what moves, and let the engine find the rest.** It is the style of a good declaration: short, the same for all, and
  silent about the consequence.

## What it prepares for later

A program could show, before a machine moves, the probable consequence of an order, and compare it with what the camera sees
afterwards. The distance between the two would be a useful warning. This waits for models that answer in less than a second on an
ordinary card.

## What we do

- RADAR-SWAPINPUT-01, to the Testoor desk: the exchange of inputs as a test for programs that use a model, and the path scored
  beside the result.
- Look again by 2027-07-02 for a faster and smaller version.

## Sources

- [The paper](https://arxiv.org/abs/2612.49319), arXiv 2612.49319
- [The weights](https://huggingface.co/nvidia/ASTER), OpenMDW 1.1
- [The first author's article](https://haoyangli16.github.io/blog/aster/), with a section on what still fails
- [The announcement](https://lnkd.in/p/dMkcjtcU)
- The figures are the authors' own; Radar read the work and did not run the model
