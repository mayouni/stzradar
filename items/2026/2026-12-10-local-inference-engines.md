# Local inference engines this week: Underkeel's fair comparison, ZML's server in Zig, and a 1.1-trillion-parameter model on a processor

```json
{
  "id": "2026-12-10-local-inference-engines",
  "date": "2026-12-10",
  "title": "Local inference engines this week: Underkeel's fair comparison, ZML's server in Zig, and a 1.1-trillion-parameter model on a processor",
  "kind": "practice",
  "summary": "Three engines for running models locally were published or updated. Underkeel, an MIT single binary in Rust, compares itself with llama.cpp and MLX on the same model file, the median of at least three sessions, a hash of the greedy output and a KL-divergence check, and names where it trails: llama.cpp leads prompt reading by 1.7 to 2.1 times and long contexts. ZML's llmd, a server compiled ahead of time with Zig, MLIR and OpenXLA, added Qwen4, Amazon's Ergo and MedGemma 2 on 2026-12-04; its own table shows vLLM ahead on Ergo. A C port runs Amazon's Ergo, 1.1 trillion parameters with 55 billion active, at about 6 tokens per second on a 96-core Xeon with 1.5 TB of RAM, from a 626 GB checkpoint.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Underkeel's way of comparing engines, the same file, repeated sessions, a hash of the greedy output and a divergence check, with the gaps stated beside the gains, is the protocol Softanza's engine needs whenever it is compared with llama.cpp. ZML shows an inference server built on Zig, the language of Softanza's engine."
  },
  "areas": ["softanza"],
  "domains": ["models", "code"],
  "concerns": ["speed", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "adopt Underkeel's comparison protocol whenever the engine is measured against llama.cpp or another engine: the same model file, the median of at least three sessions alternated, a hash of the greedy output and a KL-divergence check of the probabilities, and every gap stated beside every gain", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Underkeel", "url": "https://github.com/CloudCorpRecords/underkeel", "by": "CloudCorpRecords", "read": "2026-12-10"},
    {"title": "llmd 2026.12.0", "url": "https://zml.ai/posts/llmd-2026.12.0/", "by": "ZML", "read": "2026-12-10"},
    {"title": "amazon-ergo-cpu-c", "url": "https://github.com/sirCamp/amazon-ergo-cpu-c", "by": "sirCamp", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["inference", "local-ai", "benchmarks", "zig", "llama-cpp"]
}
```

## What happened

| engine | what it is | what it reports |
|---|---|---|
| Underkeel | a single native binary in Rust, MIT, for Metal, CUDA and Vulkan | Qwen3-MoE 30B decoding on an M4 Max at 124.83 tokens per second, against 124.54 for llama.cpp and 122.32 for MLX; llama.cpp leads prompt reading by 1.7 to 2.1 times and long contexts |
| ZML llmd | an inference server compiled ahead of time with Zig, MLIR and OpenXLA | release 2026.12.0 adds Qwen4-35B-A3B, Amazon's Ergo and MedGemma 2; its own table shows vLLM ahead on Ergo at every batch size |
| Ergo on a processor | a C port of Amazon's 1.1-trillion-parameter model, 55 billion active | about 6 tokens per second on a 96-core Xeon with 1.5 TB of RAM; the checkpoint is 626 GB |

**Underkeel's method** is the point. It compares engines on the same model file, takes the median of at least
three sessions per side, checks that the greedy output is identical by its hash, checks the probabilities by their
KL divergence, and states where it trails beside where it leads.

A beginner's guide from the same week sets up Ollama, LM Studio and VS Code on a laptop, with a table of model
sizes per machine; an industrial module from congatec carries AMD's Ryzen AI processor with a 50 TOPS NPU.

## Why it matters to Softanza

Softanza's engine runs models on the user's machine, and is measured against llama.cpp. A comparison is only worth
its protocol: Underkeel's, the same file, repeated alternated sessions, an identical output proven by hash and the
gaps written beside the gains, fits Softanza's own rule of measuring before writing a sentence. ZML also shows an
inference server built on Zig, the language Softanza's engine is written in today.

## What we do

- Send to the intelligence part of Softanza's library: adopt this comparison protocol for every engine-to-engine
  measurement.
- Look again by 2027-03-10.

## Sources

- [Underkeel](https://github.com/CloudCorpRecords/underkeel), README read on 2026-12-10.
- ZML, [llmd 2026.12.0](https://zml.ai/posts/llmd-2026.12.0/).
- [amazon-ergo-cpu-c](https://github.com/sirCamp/amazon-ergo-cpu-c), README.
