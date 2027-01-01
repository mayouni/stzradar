# Ajax: a 9B agent for the home, and the tiny model that picks its tools

```json
{
  "id": "2027-01-01-ajax-a-small-model-that-picks-the-tools",
  "date": "2027-01-01",
  "title": "Ajax: a 9B agent for the home, and the tiny model that picks its tools",
  "kind": "release",
  "summary": "PewDiePie published Ajax, a model of 9 billion parameters that searches the web, reads files and uses tools on a personal computer. It is Qwen 3.5 9B, trained further and freed of its refusals. On the GAIA test the score goes from 26.2 to 54.7, and almost half of that gain comes from the program around the model. The best idea is beside the model: a tiny second model looks at about 100 tools and hands the main one the 8 that fit the request. Our own small test shows that a sentence model of 132 MB, already in Softanza, makes such a short list well in English, French and Arabic.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "user"
  ],
  "notice": {
    "developer": "When an agent has many tools, show it a short list for each request. Keep a way to ask for the others, and check permissions separately.",
    "user": "Ajax asks for a good graphics card or a recent Mac: from 6 to 12 GB of memory for the small versions. Its refusals were removed, so the limits must come from the program that uses it."
  },
  "areas": [
    "agents",
    "stzlib.intelligence",
    "security",
    "aicha"
  ],
  "domains": [
    "models",
    "agents"
  ],
  "concerns": [
    "sovereignty",
    "speed",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Study a short list of tools for an agent, made by the multilingual sentence model, with a door to the full list.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-01",
        "routed": "2027-01-01"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Ajax 9B, model card",
      "url": "https://huggingface.co/pewdsiepie/Ajax-9B",
      "by": "PewDiePie",
      "read": "2027-01-01"
    },
    {
      "title": "Ajax Router, model card",
      "url": "https://huggingface.co/pewdsiepie/Ajax-Router",
      "by": "PewDiePie",
      "read": "2027-01-01"
    },
    {
      "title": "Odysseus, source code and threat model",
      "url": "https://github.com/odysseus-dev/odysseus",
      "by": "Odysseus developers",
      "read": "2027-01-01"
    },
    {
      "title": "PewDiePie unveils 'uncensored' Ajax AI model built to run on home PCs",
      "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepie-unveils-uncensored-ajax-ai-model-built-to-run-on-home-pcs-creator-says-openai-banned-him-twice-while-making-it",
      "by": "Tom's Hardware",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-07-01",
  "tags": [
    "ajax",
    "odysseus",
    "qwen",
    "local-model",
    "tool-choice",
    "gaia",
    "agents"
  ]
}
```

## What happened

PewDiePie, known for his videos, published **Ajax** on December 29, 2026. It is a language model made to act: search the web, read pages and files, handle emails and a calendar. It runs on the person's own machine, inside a free program named
**Odysseus**. The model is under the Apache 2.0 licence, and the program under AGPL 3.0.

Ajax starts from Qwen 3.5 9B, by Alibaba. Its refusals were removed first. Then it was trained on tasks solved by a larger model, DeepSeek V4 Flash, and kept only the correct solutions. A last training rewarded right answers on 336 tasks.

## Where the gain comes from

| Test | Same model, another program | Same model, in Odysseus | Ajax |
|---|---|---|---|
| GAIA (questions needing several steps) | 26.2 | 39.7 | 54.7 |
| BrowseComp (facts hard to find on the web) | 8.0 | 13.0 | 31.0 |
| WideSearch (collecting many facts) | 32.3 | 44.3 | 51.3 |

These figures are the author's own. On GAIA, **13.5 points come from the program and 15 from the training**. The author shows the two parts separately, and that is a good habit to copy.

Two details help to read them. The compressed version scores higher than the full one on BrowseComp, 35.3 against 31.0: a few points of difference are within the chance of the test. And the version called "4-bit" weighs 11.9 GB, because 74 sensitive
layers stay at 16 bits.

## The idea worth keeping: a small model picks the tools

Odysseus has about 100 tools. Describing them all to the main model at each step costs time and creates confusion. So a **router**, built on a model of 0.8 billion parameters, chooses the 8 best tools for each step. The author reports the right tool on 46 of 48
everyday requests, in 33 thousandths of a second on a large graphics card.

## Our test

Softanza already carries a sentence model of 132 MB that understands 50 languages. We wrote 60 tools with one line of description each, in English, and 30 everyday requests such as "It is dark in the kitchen". Then we asked which tools were nearest in meaning.

| Requests in | Right tool first | In the first 3 | In the first 8 |
|---|---|---|---|
| English | 17 of 30 | 23 | 27 |
| French | 15 of 30 | 21 | 26 |
| Arabic | 14 of 30 | 20 | 26 |

Each choice took about 10 thousandths of a second on a laptop, **with no training**. Arabic works almost as well as English, although every tool is described in English. A similar model made for English only found 28 of 30 in English and 6 of 30 in Arabic. The requests are ours and few, so this shows
a direction.

The sentence model is good at a short list of 8, and the main model then makes the choice. One request in eight falls outside the list: the agent therefore needs a door to ask for the other tools.

## Why it matters to Softanza

- **A short list gives a small model its chance.** Small models lose their way among many tools. Here the sorting is done by a part that Softanza has, in the languages of its users.
- **A short list is a help, and a permission is a rule.** In Odysseus, a separate gate asks the person before an action, once the agent has read text from outside. The two must stay separate, above all with a model whose refusals were removed.
- **Say which part brought the gain.** When we improve an agent, we measure the program and the model one at a time.

## What it prepares for later

A box at home or in a workshop may one day offer hundreds of tools: lamps, machines, stock, invoices. A person will ask in Arabic or French, and a very small model can open the right drawer before the larger one starts to think.

## What we do

- RADAR-TOOLSHORTLIST-01, to the intelligence desk.
- Look again by 2027-07-01.

## Sources

- PewDiePie, [Ajax 9B](https://huggingface.co/pewdsiepie/Ajax-9B) and [Ajax Router](https://huggingface.co/pewdsiepie/Ajax-Router), model cards read in full. The model was read about, and our test used our own model.
- [Odysseus](https://github.com/odysseus-dev/odysseus), its threat model and parts of its code.
- [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepie-unveils-uncensored-ajax-ai-model-built-to-run-on-home-pcs-creator-says-openai-banned-him-twice-while-making-it) reports that OpenAI closed the author's account twice, once naming distillation: training a model on the answers of another.
