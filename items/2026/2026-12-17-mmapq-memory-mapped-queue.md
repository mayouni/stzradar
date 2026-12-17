# mmapq: many processes append to one ordered history through memory-mapped files, with no broker

```json
{
  "id": "2026-12-17-mmapq-memory-mapped-queue",
  "date": "2026-12-17",
  "title": "mmapq: many processes append to one ordered history through memory-mapped files, with no broker",
  "kind": "release",
  "summary": "mmapq, from Algoteq Labs (C, BSD 3-Clause, with Rust and Python bindings), is a queue between processes on one Linux host made only of memory-mapped files: up to 256 writers append to one ordered, indexed history with no broker and no daemon, and any reader can replay it from any index. Its one rule is \"write first, claim last\": a message is written whole, then published by one atomic compare-and-swap of its header, so a writer killed at any instruction leaves no partial message and recovery is a scan, not a repair. Its author reports a median round trip of about 280 ns between two processes, and on 2026-12-16 30.9 million 64-byte messages a second from one writer on a laptop, 20.9 million from three writers, with all 606 million messages read back and checked. Messages are not synchronised to disk one by one.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza's engine passes work between processes (the inference channel, the node supervisor). mmapq shows a queue whose crash safety comes from one ordering rule, and whose replay is the same mechanism as recovery.",
    "developer": "Write the whole payload, then publish it with one atomic store of its header: a reader never sees half a message, and a crashed writer's unpublished work stays invisible until it decides."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "code",
    "devices"
  ],
  "concerns": [
    "speed",
    "correctness"
  ],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "algoteq-labs/mmapq",
      "url": "https://github.com/algoteq-labs/mmapq",
      "by": "Algoteq Labs",
      "read": "2026-12-17"
    }
  ],
  "review_by": "2027-03-17",
  "tags": [
    "ipc",
    "memory-mapped-files",
    "queues",
    "event-sourcing",
    "lock-free"
  ]
}
```

## What it is

**mmapq** is a queue between processes on one Linux machine, published by Algoteq Labs under BSD 3-Clause, in C with
Rust and Python bindings. The queue is only files in a folder: processes map them into memory and append to **one
ordered history**, with no broker, no daemon and no garbage collector. Every message has an index; a reader can seek,
follow the end, or replay from the first message. Up to 256 writers append at once, without locks.

Its safety rests on one rule, **write first, claim last**: a writer writes the whole message, then publishes it with
one atomic compare-and-swap of its header. A reader never sees a partial message; a writer killed between two
instructions leaves every published message intact, and what it had not published stays invisible until its restarted
writer decides. Recovery is a scan, the same mechanism as replay and replication. Batches publish several messages
with one commit.

## What it reports

Its author measured, on a Dell XPS 15 laptop (Core i7-11800H, Linux 6.8, isolated cores), 64-byte messages with no
batching, median of five runs:

| writers | in memory (tmpfs) | on NVMe (ext4) |
|---|---|---|
| 1 | 30.90 million a second | 25.26 million |
| 2 | 25.62 million | 22.20 million |
| 3 | 18.10 million | 20.94 million |

Across 30 runs, all 606 million messages were read back from fresh queue instances and checked for order and
content, with no error. The figures measure publication into mapped memory, with no flush to disk per message; the
README gives a median round trip of about 280 ns between two processes.

## Why it matters to Softanza

Softanza's engine passes work between processes, through the inference channel and the node supervisor. mmapq's rule,
publish by one atomic store after the payload is whole, gives crash safety without a repair step, and makes replay,
recovery and replication one mechanism. It runs on Linux; Softanza's processes run on Windows first, so the lesson is
the rule rather than the library.

## What we do

- Keep it as a reference for the engine's channels between processes.
- Look again by 2027-03-17.

## Sources

- Algoteq Labs, [mmapq](https://github.com/algoteq-labs/mmapq), README, read 2026-12-17.
- Anton Anufriev, LinkedIn post of 2026-12-16, with the benchmark figures.
