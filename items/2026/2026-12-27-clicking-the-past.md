# An agent that remembers the screen clicks where the button used to be

```json
{
  "id": "2026-12-27-clicking-the-past",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "An agent that remembers the screen clicks where the button used to be",
  "kind": "paper",
  "summary": "Agents that use a computer now receive the last few pictures of the screen, not only the latest one. A paper shows that these older pictures pull the click toward the place where a button was before it moved. On 167 recordings of real screens, an 8-billion-parameter model fell from 85% correct with one picture to 9% with its history. Asking twice restored 81%: first name the target using the history, then find it on the present screen alone.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Use the history to decide what to click, and the present screen alone to decide where. Then check the result.",
    "developer": "If your agent sees several pictures of the screen, test it on a page where a row moves down before the click."
  },
  "areas": [
    "stzlib.agentic",
    "aicha"
  ],
  "domains": [
    "agents",
    "models",
    "interfaces"
  ],
  "concerns": [
    "correctness"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "when Softanza's vision models read a screen or a sequence of camera frames, name the target from the history and locate it on the latest frame in a second call, and test with a target that moved",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "Clicking the Past: When Screen History Misdirects Computer-Use Agents",
      "url": "https://arxiv.org/abs/2612.33907",
      "by": "the authors, arXiv",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-06-27",
  "tags": [
    "computer-use",
    "vision",
    "grounding",
    "screen",
    "qwen3-vl"
  ]
}
```

## What happened

Imagine a list of tasks on the screen. You ask an agent to open number 11. Two new tasks arrive, and number 11 moves down two
rows. The agent answers "I click number 11", and clicks the place where number 11 was. It opens number 13.

The paper reproduces this in a real web application, and on models from 3 to 397 billion parameters. The strange part is that
the model names the right target and still clicks the wrong place. In one test it named all 100 targets, and hit 2. Waiting for
the screen to settle does not help, because the older pictures are still in front of the model.

Throwing the history away is no cure either: sometimes the clue, such as a message that flashed, is only in an older picture.

The cure asks the same model twice:

1. with the history: **what** should be clicked?
2. with the present screen alone: **where** is it?

| 167 recordings of real screens, model of 8 billion parameters | correct |
|---|---|
| one picture | 85% |
| with its history | 9% |
| the two questions | 81% |

The price is one more call to the model. The largest commercial models, given eight pictures, score between 83 and 88% on the
same recordings. The tests use pictures taken twice a second, and one movement at a time.

## Why it matters to Softanza

Softanza took from NVIDIA's NOCA the rule that an action chosen from an old state is refused, and applies it to files. This paper adds
the case where the state is fresh and the model looks at the old picture anyway. The rule is easy to keep, and serves
beyond screens: a model that follows an object through camera pictures can make the same error.

## What we do

- Propose the two questions to the intelligence desk, with a test where the target moves.
- Look again by 2027-06-27.

## Sources

- the authors, arXiv, [Clicking the Past: When Screen History Misdirects Computer-Use Agents](https://arxiv.org/abs/2612.33907), read 2026-12-27.
