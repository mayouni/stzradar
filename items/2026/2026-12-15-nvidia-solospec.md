# NVIDIA SoloSpec: one model drafts and checks its own tokens, about three times faster at batch size one

```json
{
  "id": "2026-12-15-nvidia-solospec",
  "date": "2026-12-15",
  "title": "NVIDIA SoloSpec: one model drafts and checks its own tokens, about three times faster at batch size one",
  "kind": "paper",
  "summary": "NVIDIA published SoloSpec: a small adapter (LoRA, about 92 million parameters on Qwen3.8-27B) turns a model into its own drafter, which guesses a block of tokens at once; the adapter is then switched off and the unchanged model checks the block, both passes sharing one cache. On one request at a time it reports 3.07 times the speed of plain decoding on an RTX PRO 6000 and 3.32 times on a DGX Spark, and 3.22 times for the released checkpoint on a GB200. The output keeps the model's distribution in exact arithmetic; identical tokens are shown for greedy decoding. The code is MIT; the adapters are under NVIDIA's Open Model Agreement; serving is through SGLang.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "Softanza's engine runs local models through ggml one request at a time, which is the case SoloSpec speeds up. It needs an adapter trained per model and a serving path that switches the adapter between passes; SGLang has it, ggml does not."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "devices"
  ],
  "concerns": [
    "speed"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "keep SoloSpec on the inference channel's list: when ggml or llama.cpp serves a self-drafting adapter, measure it on one of the engine's local models at batch size one, with greedy outputs compared token by token",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "SoloSpec (project page and paper)",
      "url": "https://nvlabs.github.io/SoloSpec/",
      "by": "NVIDIA Research",
      "read": "2026-12-15"
    },
    {
      "title": "SoloSpec (code)",
      "url": "https://github.com/NVlabs/SoloSpec",
      "by": "NVIDIA Research",
      "read": "2026-12-15"
    },
    {
      "title": "Qwen3.8-27B-SoloSpec (model card)",
      "url": "https://huggingface.co/nvidia/Qwen3.8-27B-SoloSpec",
      "by": "NVIDIA",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "speculative-decoding",
    "inference",
    "lora",
    "nvidia"
  ]
}
```

## What happened

NVIDIA published **SoloSpec**, a way for a language model to speed up its own writing. A model normally writes one
token, a piece of a word, per pass. Speculative decoding lets a fast drafter guess several tokens, which the model then
checks in one pass, keeping the ones it agrees with. SoloSpec needs no second model:

- A small adapter, a LoRA of about 92 million parameters on Qwen3.8-27B, turns the model into a drafter that guesses a
  whole block of tokens at once, the way a diffusion model fills a block.
- The adapter is switched off, and the unchanged model checks the block. Both passes share one cache of the text so far.

| measured by NVIDIA, one request at a time | speed against plain decoding |
|---|---|
| RTX PRO 6000 (paper) | 3.07 times |
| DGX Spark (paper) | 3.32 times |
| GB300 (paper) | 2.45 times |
| released checkpoint, GB200, 71 coding prompts | 3.22 times; 9.41 tokens accepted per check |

In exact arithmetic the output keeps the model's own distribution. NVIDIA shows identical tokens for greedy decoding;
sampled outputs differed between the two servers, which it attributes to how each handles random numbers. Adapters are
published for Qwen3.8-27B, DiffusionGemma-26B and Nemotron-3.5-Lightning-30B. The code is MIT; the adapters are under
NVIDIA's Open Model Agreement. Serving runs through SGLang.

## Why it matters to Softanza

Softanza's engine runs local models through ggml, one request at a time, which is the case SoloSpec speeds up most.
Using it needs an adapter per model and a server that switches the adapter between the two passes; ggml has neither.

## What we do

- Keep it on the intelligence desk's list for the inference channel, measured when ggml serves such an adapter.
- Look again by 2027-03-15.

## Sources

- NVIDIA Research, [SoloSpec](https://nvlabs.github.io/SoloSpec/), its [code](https://github.com/NVlabs/SoloSpec) and
  the [Qwen3.8-27B adapter](https://huggingface.co/nvidia/Qwen3.8-27B-SoloSpec), card dated 2026-12-12.
