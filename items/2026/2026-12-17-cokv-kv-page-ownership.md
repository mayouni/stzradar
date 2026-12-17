# CoKV: the GPUs of one serving instance share the cache of coding agents, each page kept by one owner

```json
{
  "id": "2026-12-17-cokv-kv-page-ownership",
  "date": "2026-12-17",
  "title": "CoKV: the GPUs of one serving instance share the cache of coding agents, each page kept by one owner",
  "kind": "paper",
  "summary": "CoKV, by Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao and Arvind Krishnamurthy (arXiv 2612.23532, 2026-12-15), serves coding agents, whose long contexts grow by short additions and whose model calls reuse most of their cached attention state (the KV cache). In a serving instance that splits attention across GPUs, each GPU usually keeps a private cache, so loading a prefix from host memory goes through one PCIe link and can stall all the GPUs, which run in step. CoKV keeps one prefix directory on every GPU and gives each cached page one owner, which stores it across memory tiers and sends it to the others over NVLink. Loads then use every GPU's PCIe link, each shared prefix is stored once, and requests can go to the least loaded GPU. On eight B200 GPUs serving GLM-5.3 with real coding-agent traces it reports up to 37 per cent more prefill throughput and a 95th-percentile time to first token 5 times lower than SGLang HiCache and an emulation of LMCache.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "Softanza's agents reuse long prefixes on one machine, through the engine's prefix cache. CoKV is the data-centre form of the same saving, and its lesson carries down: store a shared prefix once, and let one owner keep each page."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "agents"
  ],
  "concerns": [
    "speed",
    "cost"
  ],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "CoKV: Accelerating Multi-Agent Serving with KV Page Ownership",
      "url": "https://arxiv.org/abs/2612.23532",
      "by": "arXiv",
      "read": "2026-12-17"
    }
  ],
  "review_by": "2027-03-17",
  "tags": [
    "kv-cache",
    "llm-serving",
    "coding-agents",
    "prefill",
    "multi-gpu"
  ]
}
```

## What it is

A model that answers a coding agent re-reads a context that grows by small additions. The attention state already
computed for that context, the **KV cache**, can be kept and reused, so that only the new part is computed. Large
serving instances split attention across several GPUs ("data-parallel attention"), and each GPU usually keeps its
own private cache. A prefix loaded from host memory then goes through that GPU's single PCIe link, and since all the
GPUs run in step, one slow load stalls them all.

**CoKV** ("cooperative KV cache"), by Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao and Arvind Krishnamurthy, published
on arXiv on 2026-12-15, separates finding a prefix from storing it. Every GPU keeps the same directory of prefixes;
each cached page has **one owner**, which keeps it across memory tiers and sends it to the others over NVLink, the
fast link between GPUs. Loads use every GPU's PCIe link at once, each shared prefix is stored once, and a request can
go to the least loaded GPU instead of the one holding its cache.

On eight NVIDIA B200 GPUs serving GLM-5.3 with real coding-agent traces, the authors report up to 37 per cent more
prefill throughput and a 95th-percentile time to first token five times lower than SGLang's HiCache and an emulated
LMCache.

## Why it matters to Softanza

Softanza's agents reuse long prefixes on one machine through the engine's prefix cache, which keeps the answer the
same as a cold run. CoKV works at a scale Softanza does not serve, and its idea carries down to one machine with
several agents: store a shared prefix once, and give each stored page one keeper.

## What we do

- Watch for its code and for its adoption in SGLang or vLLM.
- Look again by 2027-03-17.

## Sources

- Zezhou Wang and others, [CoKV](https://arxiv.org/abs/2612.23532), arXiv, 2026-12-15, abstract read 2026-12-17.
- Zezhou Wang, LinkedIn post of 2026-12-16.
