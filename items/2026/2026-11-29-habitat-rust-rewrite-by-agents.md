# OpenAI's storage service Habitat, rewritten from the Python language to the Rust language by two engineers working with AI coding tools, serves 95% of real requests using a sixth of the processor time and a fifteenth of the memory; Anthropic reported a similar move of the service behind its Claude models

```json
{
  "id": "2026-11-29-habitat-rust-rewrite-by-agents",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "OpenAI's storage service Habitat, rewritten from the Python language to the Rust language by two engineers working with AI coding tools, serves 95% of real requests using a sixth of the processor time and a fifteenth of the memory; Anthropic reported a similar move of the service behind its Claude models",
  "kind": "practice",
  "summary": "Habitat is OpenAI's online storage platform, the service that stores and returns the data of its products: more than 70 million requests a second, more than 500 PB (petabytes, millions of gigabytes), almost 40 regions (groups of data centres), for more than a billion people a week. Part I of OpenAI's account (2026-09-11) states that in the second quarter of 2026 two engineers rewrote the whole service in Rust, a programming language that compiles to fast machine code, with the help of Codex, OpenAI's coding agent, and its model GPT-5.5. The old service, written in Python, a language whose programs run through an interpreter, had run since mid-2025 and had passed 20 million requests a second. The Rust service handles 95% of the requests of real use (production), and is 6 times more efficient in processor time and 15 times more efficient in memory than the Python one. Its average response time, and the time of its slowest responses, are lower, given without figures; the Python service is to be retired. Part II (2026-10-23) reports that the median time to read data worldwide (the p50: half the reads are faster) fell from about 120 ms to about 10 ms, the joint result of copies of the data placed near the reader (replicas), caching (keeping recent data close) in each region, and the rewrite. The account names the limits of the Python service: delays of hundreds of milliseconds in asyncio, the part of Python that schedules waiting work; a failure in how connections were reused; and floods of new connections from many processes. It does not describe how the two versions were compared. Anthropic's move of its Messages API, the service through which programs use its Claude models, from Python to Rust, with Claude writing much of the code and real requests copied to both versions and compared before the switch (shadow traffic), was told on a podcast on 2026-10-27. Its figures, 40 to 50% less processor time and first words of answers 10 to 20% faster, come from reports of that conversation.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Two engineers and a coding agent rewrote a service that answers 70 million requests a second, and moved 95% of its traffic to the new version, measuring 6 times the efficiency in processor time and 15 times in memory. That gain came with leaving Python's event loop, the part of an interpreted program that schedules its waiting work. The larger drop in response time came from caching and copies of the data near the reader.",
    "maintainer": "Softanza is moving its library to Haro, Softanza's programming language, one module at a time, with AI agents writing much of the code. Both accounts place the same three things around a rewrite done by an agent: the old and new versions answering the same requests, traffic moved over in steps, and the gain measured for each resource. OpenAI also shows that a gain must be divided among its causes, as its faster reads came from three changes at once.",
    "learner": "Companies now use AI coding assistants to rewrite whole systems in a faster language. The careful part is the move: the new version runs beside the old one on real requests until it gives the same answers, and only then takes over."
  },
  "areas": ["softanza", "haro"],
  "domains": ["code"],
  "concerns": ["speed", "cost", "correctness"],
  "actions": [
    {"area": "stzlib", "do": "for each module moved to Haro, run the old and the new version on the same recorded inputs and count the outputs that differ before the old one is retired; and record processor time and peak memory for both, so each move states its gain for each resource, as OpenAI's does", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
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

A LinkedIn post of November 28, 2026 summarised OpenAI's rewrite of Habitat in Rust. Softanza's Radar, which publishes this page, read OpenAI's own account,
in two parts, on November 29.

- **Habitat.** OpenAI's online storage platform: the service that stores the data of its products and returns it on
  request. It began in 2023 as a library in Python over one database, and has been a separate Python service since
  mid-2025. It stands in front of Azure Cosmos DB (Microsoft's database service), caches and blob storage (storage
  for large files). It also decides who may read what (access control), keeps data in the countries where it must
  stay (data residency), encrypts it, keeps the data of different customers apart (multi-tenancy), and sends each
  request to the right place (routing). It serves more than 70 million requests a second, holds more than 500 PB
  (petabytes, each a million gigabytes) in almost 40 regions, each a group of data centres, and has grown more than ten
  times a year for three years.
- **The rewrite** (Part I, September 11, 2026). In the second quarter of 2026, two engineers rewrote the whole service
  in Rust with Codex, OpenAI's coding agent, and its model GPT-5.5. Rust is a programming language that compiles to
  fast machine code and checks memory use while compiling. The Python service had passed 20 million requests a second
  at its busiest. The Rust service handles 95% of the requests of real use and is to replace Python entirely.
- **The measures.** Against the Python service, the Rust one is 6 times more efficient in processor time and 15 times
  more efficient in memory. Its average response time, and the time of its slowest responses, are significantly
  lower, given without figures. Part II (October 23) reports that the median time to read data worldwide (half of the
  reads are faster) fell from about 120 ms to about 10 ms. That is the joint result of three changes: copies of the
  data placed near the reader, caching (keeping recently used data close) in each region, and the rewrite.
- **What led to it.** Part I names the limits of the Python service. asyncio, the part of Python that schedules work
  waiting on the network, delayed it by hundreds of milliseconds. Its pool of open connections reused the newest
  connection first, and that caused a failure that spread from one part to the next. And its many processes opened
  floods of new connections at once.
- **Next.** OpenAI's own storage system for data at the scale of exabytes (thousands of petabytes), built on RocksDB
  Cloud, a storage engine, with Raft, a method that keeps several copies of data in agreement.

Anthropic described a similar move on the Latent Space podcast on October 27. Its Messages API, the service through
which programs use its Claude models, went from a Python service to Rust. Claude wrote much of the code, and real
requests were copied to both versions until their answers agreed. Reports of the conversation give 40 to 50% less
processor time and first words of answers 10 to 20% faster.

## Why it matters to Softanza

Softanza is moving its library to Haro, Softanza's programming language, one module at a time, with AI agents writing
much of the new code. These two accounts are the largest public cases of the same work: an agent writes the new
version, and engineers are responsible for comparing it with the old one and for the move. Anthropic compared both
versions on the same requests before switching. OpenAI states its gain for each resource, processor time and memory
separately, and its figure for read time shows that a gain measured after several changes belongs to all of them.

## What we do

- Send to the team moving the library to Haro: for each module, compare the old and new versions on the same recorded
  inputs, and record processor time and peak memory for both.
- Look again by 2027-02-28.

## Sources

- OpenAI, [Rapidly scaling online storage to serve over 1 billion ChatGPT
  users](https://openai.com/index/scaling-storage-one-billion-users-part-one/) and [Part
  II](https://openai.com/index/scaling-storage-one-billion-users-part-two/), read 2026-11-29 through a program that
  summarises pages. The figures are OpenAI's own.
- Anthropic's account was read through reports of the podcast, among them
  [explainx](https://explainx.ai/blog/anthropic-messages-api-rust-rewrite-claude-wrote-code-cpu-40-50-percent-claimed-vs-verified-2026).
