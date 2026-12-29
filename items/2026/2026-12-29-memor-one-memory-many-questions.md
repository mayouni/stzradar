# Memor: one memory of a place, and many questions asked of it

```json
{
  "id": "2026-12-29-memor-one-memory-many-questions",
  "date": "2026-12-29",
  "title": "Memor: one memory of a place, and many questions asked of it",
  "kind": "release",
  "summary": "Meta and Carnegie Mellon University publish Memor, a vision model that reads the pictures of a place once and keeps the result as a memory. Small separate programs then ask this memory for a 3D map, the movement of people, the place of an object described in words, or a path. The large part, with 6 billion parameters, never changes when a new task is added. Two habits are worth taking today: do the costly reading once for all the questions, and keep what was seen, so that an earlier answer can be corrected when more is known.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When several questions concern the same picture or document, do the costly reading once, keep its result, and let each question use it. Identify the kept result by the content itself, so that a changed picture is read again.",
    "learner": "A memory of a place has two costs: building it and asking it. In Memor's navigation test, building took about one second, and choosing a path 0.16 second.",
    "maintainer": "Read the licence before a trial. The code and the model are for non-commercial research. The authors announce the MIT licence for the code in early 2027, and keep the present licence for the model."
  },
  "areas": ["stzlib.intelligence", "foundry", "aicha"],
  "domains": ["models", "devices"],
  "concerns": ["speed", "correctness", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "keep the reading of a picture between two questions, as is done for the object at a point, and give each question only its own work", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Memor: Scaling Flexible Memory Decoding for Spatial Intelligence", "url": "https://arxiv.org/abs/2612.38632", "by": "Nikhil Keetha, Yuchen Zhang and others, Meta and Carnegie Mellon University", "read": "2026-12-29"},
    {"title": "Project page, with its supplement and films", "url": "https://facebookresearch.github.io/memor/", "by": "Meta and Carnegie Mellon University", "read": "2026-12-29"},
    {"title": "memor, the repository, with its licence", "url": "https://github.com/facebookresearch/memor", "by": "Meta", "read": "2026-12-29"},
    {"title": "The model's card and files", "url": "https://huggingface.co/facebook/memor", "by": "Meta", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["vision", "memory", "3d", "navigation", "robotics", "licence"]
}
```

## What happened

A system that understands a place usually has one model for each task: one draws the map, another follows the people, another finds the objects. Each reads all the pictures again.

Memor, published on December 23, 2026, separates the two works:

1. **Read once.** A large network turns the pictures into a memory. It was trained for one thing only: to find where the camera was, and the shape of the place.
2. **Ask many times.** For each task, a smaller network reads that memory with its own kind of question: a point, a phrase, a direction, a goal.

The large network is then frozen: a new task leaves it unchanged. Each small one costs about 5% or less of the computing time of the first training.

The example on the project's page is a walk of 34 seconds in an airport. From one memory, Memor draws the place in 3D, follows three travelers and finds a sign described in words.

## What the figures say

A widely shared post gives a navigation success of 90.4%, against 27.9% for ViNT. Both figures are in the paper. Here are their neighbours, from the same table:

| success on PointBench, in a simulator | indoors | outdoors |
|---|---|---|
| ViNT | 27.9% | 62.2% |
| **Memor** | **90.4%** | **77.3%** |
| ABot-N1, trained with trial and reward, best version | 95.4% | 92.9% |

- Memor leads the methods trained without trial and reward. One method trained with it does better.
- The robot learns its true scale from its own movement sensors.
- The simulator asks for a new path every 0.1 second of its own time. A complete cycle takes 1.41 seconds on an H200, a data-centre processor, and that includes the simulator's drawing. Most of it goes to building the memory again; choosing the path takes 0.16 second.
- The robot that steps backward onto stones it no longer sees is a simulation too. It shows well what a memory is for.
- On the long car drives of the KITTI test, Memor drifts by 75.5 m, against 17.8 m for HorizonStream. The authors publish this themselves, with a full page on where their model fails.

The files weigh 44.6 GB. To receive the model, a person gives a name and a date of birth, and accepts a licence for non-commercial research.

## An old answer can become better

The most useful idea is quieter. In one test, an artificial camera goes twice around a scene, through a plain white corridor. In the corridor, Memor loses its place. When the camera comes back to a known room, Memor is asked again
where the earlier pictures were taken, and its answer is now right.

The old pictures were kept as they were. Only the question was asked again, with more knowledge around it. On the team's test of camera positions, over 23 sets of data, the score rises from 71.0 to 73.7 when each past view is asked again at the end.

This needs one habit: **keep what was seen, beside what was concluded.** A program that keeps only its conclusion cannot correct it later.

## Why it matters to Softanza

Softanza has the first habit in one place. When a program asks for the object at a point of a picture, the picture is read once and its reading is kept. The next points use it, and the content of the picture itself is its label: a changed
picture is read again.

The same rule can serve questions in words. By the library's own notes, a description takes about 2 seconds to read the picture and 1 second to write the words. With the reading kept, a second question about the same picture would ask
only for its words. That suits a conversation about a photo, an invoice or a plan, where the second question always comes.

For Aicha, the second habit counts more. Her knowledge is made of facts with their sources, so an answer can be made again from the facts. What a new fact should wake is the question to prepare.

## What it prepares for later

- **An old answer asked again.** When an agent learns something new, it finds the earlier answers that used the same facts, and asks them again. Each answer remembers the date and the facts it was made with.
- **One reading, several small programs.** A camera's picture is read once by a common model, and each need, counting, finding, describing, is a small part that can be replaced alone.
- **A memory with a size.** Memor's memory grows with each picture, and its authors leave the choice of what to forget for later work. A long-running assistant has the same choice to make.

## What we do

The first idea is sent to the desk that builds Softanza's intelligence. Radar follows Memor through its paper: the present licence and the size of the machine it asks for keep the model itself outside Softanza's products.

## Sources

- [The paper](https://arxiv.org/abs/2612.38632), December 23, 2026
- [The project page and its supplement](https://facebookresearch.github.io/memor/)
- [The repository](https://github.com/facebookresearch/memor)
- [The model's card](https://huggingface.co/facebook/memor)
- Radar's entry on [a video model that remembers a place](2026-12-25-spatial-memory-codec.md)
