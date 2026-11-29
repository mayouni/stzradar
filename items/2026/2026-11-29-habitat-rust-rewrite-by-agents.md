# OpenAI's Habitat storage service, rewritten from Python to Rust by two engineers with Codex and GPT-5.5, serves 95% of production requests at 6 times the CPU efficiency and 15 times the memory efficiency; Anthropic reported a similar move of its Messages API

```json
{
  "id": "2026-11-29-habitat-rust-rewrite-by-agents",
  "date": "2026-11-29",
  "title": "OpenAI's Habitat storage service, rewritten from Python to Rust by two engineers with Codex and GPT-5.5, serves 95% of production requests at 6 times the CPU efficiency and 15 times the memory efficiency; Anthropic reported a similar move of its Messages API",
  "kind": "practice",
  "summary": "Habitat is OpenAI's online storage platform: more than 70 million requests a second, more than 500 PB, almost 40 regions, for more than a billion people a week. Part I of OpenAI's account (2026-09-11) states that in the second quarter of 2026 two engineers rewrote the whole service, a Python service since mid-2025 that had passed 20 million requests a second, in Rust with Codex and GPT-5.5. The Rust service handles 95% of production requests and is 6 times more CPU-efficient and 15 times more memory-efficient than the Python one, with lower average and tail latency given without figures; the Python service is to be retired. Part II (2026-10-23) reports global read p50 from about 120 ms to about 10 ms, the joint result of nearby replicas, in-region caching and the rewrite. The account names the Python limits (asyncio scheduling delays of hundreds of milliseconds, a connection-reuse failure, per-process connection storms) and does not describe how the two versions were compared. Anthropic's move of its Messages API from Python to Rust, with Claude writing much of the code and shadow traffic compared before the switch, was told on a podcast on 2026-10-27; its figures, 40 to 50% less CPU and 10 to 20% faster first tokens, come from reports of that conversation.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Two engineers and a coding agent rewrote a service at 70 million requests a second and moved 95% of traffic to it, measuring 6 times the CPU efficiency and 15 times the memory efficiency. The gain came with the move off an interpreter's event loop; the larger latency drop came from caching and replicas.",
    "maintainer": "Softanza is moving its library to Haro module by module, with agents writing much of the code. Both accounts put the same three things around an agent's rewrite: the old and new versions answering the same requests, traffic moved in steps, and the gain measured per resource. OpenAI also shows the gain to divide among causes, as its read latency came from three changes at once.",
    "learner": "Companies now use AI coding assistants to rewrite whole systems in a faster language. The careful part is the move: the new version runs beside the old one on real requests until it gives the same answers, and only then takes over."
  },
  "areas": ["softanza", "haro"],
  "domains": ["code"],
  "concerns": ["speed", "cost", "correctness"],
  "actions": [
    {"area": "stzlib", "do": "for each module moved to Haro, run the old and the new version on the same recorded inputs and count the outputs that differ before the old one retires, and record CPU time and peak memory for both, so each move states its gain per resource as OpenAI's does", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Rapidly scaling online storage to serve over 1 billion ChatGPT users", "url": "https://openai.com/index/scaling-storage-one-billion-users-part-one/", "by": "OpenAI (Jon Lee, Chaomin Yu, Ben Ries)", "read": "2026-11-29"},
    {"title": "Rapidly scaling online storage to serve over 1 billion ChatGPT users (Part II)", "url": "https://openai.com/index/scaling-storage-one-billion-users-part-two/", "by": "OpenAI (Jon Lee, Hrachya Hakobyan, Chaomin Yu)", "read": "2026-11-29"},
    {"title": "Anthropic's Messages API move to Rust, claimed and verified", "url": "https://explainx.ai/blog/anthropic-messages-api-rust-rewrite-claude-wrote-code-cpu-40-50-percent-claimed-vs-verified-2026", "by": "explainx", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["rust", "python", "migration", "coding-agents", "codex", "storage", "efficiency"]
}
```

## What happened

A LinkedIn post of November 28, 2026 summarised OpenAI's rewrite of Habitat in Rust. Radar read OpenAI's own two-part
account on November 29.

- **Habitat.** OpenAI's online storage platform, begun in 2023 as a Python client library over one database and a
  Python service since mid-2025. It fronts Azure Cosmos DB, caches and blob storage, and handles access control, data
  residency, encryption, multi-tenancy and routing. It serves more than 70 million requests a second, holds more than
  500 PB in almost 40 regions, and has grown more than ten times a year for three years.
- **The rewrite** (Part I, September 11, 2026). In the second quarter of 2026, two engineers rewrote the whole service
  in Rust with Codex and GPT-5.5. The Python service had passed 20 million requests a second at peak. The Rust service
  handles 95% of production requests and is to replace Python entirely.
- **The measures.** Against the Python service, the Rust one is 6 times more CPU-efficient and 15 times more
  memory-efficient, with significantly lower average and tail latency, given without figures. Part II (October 23)
  reports the global read median falling from about 120 ms to about 10 ms, the joint result of replicas near the
  reader, caching in each region and the rewrite.
- **What drove it.** Part I names the Python service's limits: asyncio scheduling delays of hundreds of milliseconds,
  a connection pool that reused the newest connection first and caused a cascading failure, and connection storms from
  many processes.
- **Next.** An in-house storage system at exabyte scale, built on RocksDB Cloud with Raft replication.

Anthropic described a similar move on the Latent Space podcast on October 27: its Messages API went from a Python
service to Rust, with Claude writing much of the code and production requests mirrored to both versions until their
answers agreed. Reports of the conversation give 40 to 50% less CPU and 10 to 20% faster first tokens.

## Why it matters to Softanza

Softanza is moving its library to Haro module by module, with agents writing much of the new code. These two accounts
are the largest public cases of the same work: an agent writes the new version, and engineers own the comparison and
the move. Anthropic compared both versions on the same requests before switching; OpenAI states its gain per
resource, CPU and memory apart, and its latency figure shows that a gain measured after several changes belongs to
all of them.

## What we do

- Route to the library's move to Haro: for each module, compare the old and new versions on the same recorded inputs
  and record CPU time and peak memory for both.
- Look again by 2027-02-28.

## Sources

- OpenAI, [Rapidly scaling online storage to serve over 1 billion ChatGPT
  users](https://openai.com/index/scaling-storage-one-billion-users-part-one/) and [Part
  II](https://openai.com/index/scaling-storage-one-billion-users-part-two/), read 2026-11-29 through a summarising
  reader. The figures are OpenAI's own.
- Anthropic's account was read through reports of the podcast, among them
  [explainx](https://explainx.ai/blog/anthropic-messages-api-rust-rewrite-claude-wrote-code-cpu-40-50-percent-claimed-vs-verified-2026).
