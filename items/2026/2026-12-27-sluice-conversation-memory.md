# Sluice: when a conversation comes back, moving its memory takes longer than thinking

```json
{
  "id": "2026-12-27-sluice-conversation-memory",
  "date": "2026-12-27",
  "title": "Sluice: when a conversation comes back, moving its memory takes longer than thinking",
  "kind": "paper",
  "summary": "Achref Rebai and Marco Canini, of KAUST, study servers with eight graphics cards that serve long conversations. When a person returns to a conversation, its saved memory has to travel back to the card, and this takes 64 to 95% of the wait before the first word. The surprise is where the brake lies: in the computer's main memory, before the links to the cards. Their system, Sluice, places the saved memory on both sides of the machine and lets urgent transfers pass first; the usual wait becomes about four times shorter. On an ordinary computer, Radar measured the lesson that comes just before: Softanza took 4.8 seconds to read a conversation again, and 0.075 to put its saved memory back.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "maintainer": "Two conversations that share one model push each other out in Softanza, and each return reads the whole conversation again. Keeping the memory of the paused one would make the return about 60 times faster, for 24 MB per 1,000 tokens on a small model.",
    "developer": "Find the narrowest place before you buy a faster part. Here the links could carry 442 GB a second, and the memory that feeds them gave 255.",
    "learner": "A language model does not remember a conversation by itself. It keeps notes on each word it has read. Keep the notes and it continues at once; lose them and it reads everything again."
  },
  "areas": ["softanza", "agents"],
  "domains": ["models"],
  "concerns": ["speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh keeping the memory of each paused conversation in main memory, within a declared budget and separate for each caller, so that a return puts it back in place of reading the conversation again", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes", "url": "https://arxiv.org/abs/2612.36934", "by": "Achref Rebai, Marco Canini", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["inference", "kv-cache", "memory", "latency", "conversation", "scheduling"]
}
```

## What happened

A language model writes one **token** at a time, a token being a word or a piece of one. For each token it has read, it keeps
notes, called the **KV cache**. With the notes of a conversation at hand, it can continue at once. For a long conversation
the notes are heavy, so a server moves those of people who are silent out of the graphics card and into the computer's main
memory. When the person writes again, the notes travel back.

The paper measures this return on a server with eight recent cards.

| | what was measured |
|---|---|
| share of the wait taken by the return of the notes | 64 to 95% |
| what the eight links to the cards can carry together | 442 GB a second |
| what the main memory gave them, with the notes on one side of the machine | 255 GB a second |
| the same with Sluice | 428 GB a second |

Such a server has two processors, each with its own memory. Sluice does two things. It **shares the notes between the two
memories**, so that both feed the cards. And it **lets the urgent transfer pass first**: a person is waiting for the return,
while the saving of another conversation can wait a little. The usual wait for the first word becomes 4.3 to 4.4 times
shorter than with ordinary transfers.

## What Softanza can learn now

Softanza works on one ordinary computer, with one main memory, so the sharing between two memories stays with large servers.
The question before it applies fully: what happens when a conversation comes back?

Radar measured it with a small model (Qwen 2.5 Coder, 0.5 billion parameters) on the processor of a laptop. Two
conversations take turns on the same model.

| the conversation | it was never interrupted | read again after the other one | its saved notes put back |
|---|---|---|---|
| 253 tokens | 46 ms | 1,139 ms | 58 ms |
| 997 tokens | 54 ms | 4,792 ms | 75 ms |

Today Softanza's conversations read their text again when another one has taken their place. The engine already knows how to
save the notes and put them back, and it was used here: the numbers that the model computes are identical in the two cases.
The notes of 997 tokens take 24 MB.

So a program where two people, or two agents, share a model could answer 60 times sooner on each return. Two rules go with
it. The notes describe a private conversation, so they stay in memory and belong to one caller. And they need a declared
budget, with the oldest leaving first.

## What it prepares for later

- **Urgent before useful.** On a machine with many agents, the work that a person waits for passes before the work of the
  background, with a limit so that the background always advances.
- **Know the narrowest place.** For a model on a processor, it is often the speed of the main memory. A computer for local
  AI is chosen on this figure first.
- **Smaller notes.** Softanza keeps them at full precision. Half precision would halve their weight, once the answers have
  been compared.

## What we do

- Send to the intelligence desk: keep the notes of paused conversations, with a budget and one owner each.
- Look again by 2027-06-27.

## Sources

- Achref Rebai and Marco Canini, [Sluice](https://arxiv.org/abs/2612.36934), arXiv 2612.36934, 2026-12-22.
- The second table is Radar's own measurement of 2026-12-27, one run on Haro, with the notes saved to a file.
- First seen in a LinkedIn post by Ranjan Yadav, 2026-12-24.
