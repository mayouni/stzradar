# Looped weight-space programming: Claude writes the weights of small transformers that run an algorithm one step per loop, from mazes to chess

```json
{
  "id": "2026-12-03-looped-weight-space-programming",
  "date": "2026-12-03",
  "title": "Looped weight-space programming: Claude writes the weights of small transformers that run an algorithm one step per loop, from mazes to chess",
  "kind": "paper",
  "summary": "A team at MBZUAI asked Claude Opus 5.5 to write, with no training, the weights of a small transformer whose single block runs in a loop, one step of an algorithm per pass. Asked to solve hard 30 by 30 mazes itself, Claude solved 26%; the 19,936-weight transformer it wrote in 39 minutes, for about 19 dollars, solves 100%, and the same weights solved a 100,000 by 100,000 maze of 10 billion cells, where the released HRM, TRM and EBR models solve none from 60 by 60 up. Under a cap, a second session wrote a maze transformer of 928 weights. Trained from random weights on the same mazes, the same architecture solved 0%. A chess transformer runs one step of an alpha-beta search per loop with hand-written evaluation tables: about 470 million weights, 160,878 of them nonzero, rated about 2,970 at 1.5 seconds a move and just over 3,000 at a billion loops against Stockfish 17.1, games played by a C program that runs the same search loop for loop. The weights of ten transformers, the prompts and a numpy runner are published under MIT.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Two lessons for Softanza. First, the gap between answering and writing: Claude solves 26% of the mazes in text, and its first wrong step comes a median 35% along the path, while the solver it writes solves 100%; a model that writes the program and lets an engine run it is more reliable than a model that runs the steps in its head. Second, the published transformers are small networks whose every weight has a known meaning and whose every answer a runner checks: ready-made reference cases for Softanza's own transformer runtime.",
    "learner": "A transformer's weights are usually learned by training. They can also be written directly, like a program in matrices. A looped transformer runs the same block again and again, so a bigger problem needs more passes rather than more weights; here each pass is one step of a known algorithm, a search across a maze or through chess moves."
  },
  "areas": ["softanza"],
  "domains": ["models", "learning"],
  "concerns": ["correctness", "clarity"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "take the ten published transformers (MIT, 10 to 311 KB each, with a numpy runner that checks every answer) as reference cases for the engine's transformer path: run maze, hanoi and parity loop by loop on the engine and compare each loop's state with the numpy runner, as a golden whose every weight has a known meaning; and record the measured gap, 26% answered in text against 100% from the written program, as evidence for the rule that a model writes the program and the engine runs it", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning", "url": "https://mbzuai-oryx.github.io/LoopedWSP/", "by": "Elsayed, Heakl, Shaker, F. Khan, S. Khan, Claude Opus 5.5 (MBZUAI)", "read": "2026-12-03"},
    {"title": "LoopedWSP: weights, prompts and runner", "url": "https://github.com/mbzuai-oryx/LoopedWSP", "by": "MBZUAI Oryx", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["weight-space-programming", "looped-transformer", "algorithmic-reasoning", "chess", "mazes", "claude"]
}
```

## What happened

A team at MBZUAI, the Mohamed bin Zayed University of Artificial Intelligence, published Looped Weight-Space
Programming, with Claude Opus 5.5 listed among its authors. It extends weight-space programming, Radar's entry of
2026-11-29: a language model writes the numbers of a neural network directly instead of training it.

**The loop.** Each transformer is one small block that runs again and again. Each pass moves an algorithm one step
further: a wave of distances spreading one cell further from a maze's goal, one move of the Tower of Hanoi, one step of
a chess search. A bigger problem therefore needs more passes, not more weights.

**Mazes.** Asked to find shortest paths through hard 30 by 30 mazes itself, Claude solved 26%; told how to search, 48%,
and its first wrong step came a median 35% of the way along the path. Asked instead to write a transformer that
solves them, it set all 19,936 weights in one session of 39 minutes, for about 19 dollars, and that transformer solves
100%. The same weights solved every maze tried at 60 by 60 and 1,024 by 1,024, and one of 100,000 by 100,000, 10
billion cells, in 82 minutes on one GPU. The released HRM, TRM and EBR models, trained on these mazes, solve none from
60 by 60 up. Under a cap of 1,000 weights, a fresh session wrote a maze transformer of 928. Trained from random
weights on the same 1,000 mazes, the same architecture solved 0%, under the settings the team tested.

**Chess.** One loop is one step of an alpha-beta search, the method of classic chess engines; when the search stops,
the position is scored with piece values and square tables Claude wrote by hand, none fitted to games. The strongest
version keeps a table of 65,536 searched positions inside the network: about 470 million weights, 160,878 of them
nonzero. Against Stockfish 17.1 at fixed strengths, with games played by a C program that runs the same search loop
for loop on one processor core:

| time per move | rating on Stockfish's scale |
|---|---|
| a quarter of a second | 2,825 |
| about 1.5 seconds | 2,970 |
| a billion loops, about 80 seconds | just over 3,000 |

**Other tasks.** Every one of 141,040 Sudoku-Extreme puzzles; all 1,048,575 moves of the 20-disk Tower of Hanoi with
no mistake; GraphWalks prompts of up to a million tokens at 100%, against 66.8% for Claude answering itself. The
authors state their aim: not to replace classic algorithms, but to show that algorithmic reasoning can be programmed
into networks, and to give interpretability tools test cases whose every number is known.

The weights of ten transformers, the prompts Claude received and a runner that needs only Python and numpy are
published under the MIT licence.

## Why it matters to Softanza

**Writing the program beats running the steps in one's head.** The same model solves 26% of the mazes answering in
text and 100% through the program it wrote, because every step of a long path has to be right and the loop makes
them right. Softanza is built on that division of work: a model proposes, writes or calls, and the engine and its
courts run and judge. This is a measured case for it.

**Reference networks with known weights.** Softanza's engine runs transformers for language, speech and vision, and
checks them against independent references. These published networks are small, 10 to 311 kilobytes each, every
weight has a stated meaning, and a runner checks every answer. Run loop by loop on the engine and compared with the
numpy runner, they become golden cases for the engine's transformer path.

Radar's entry of 2026-11-29 already carries the rule this one keeps: when a rule can be written, Softanza writes it as
code, and a network a model writes is judged like any other implementation.

## What we do

- Send to the intelligence part of Softanza's library: run the published maze, Hanoi and parity transformers loop by
  loop on the engine against the numpy runner as reference cases, and record the 26% against 100% gap as evidence for
  writing programs over answering in text.
- Look again by 2027-03-01.

## Sources

- Elsayed, Heakl, Shaker, F. Khan, S. Khan and Claude Opus 5.5, MBZUAI,
  [Looped Weight-Space Programming](https://mbzuai-oryx.github.io/LoopedWSP/), read on 2026-12-03.
- MBZUAI Oryx, [LoopedWSP](https://github.com/mbzuai-oryx/LoopedWSP): weights, prompts and runner, MIT.
