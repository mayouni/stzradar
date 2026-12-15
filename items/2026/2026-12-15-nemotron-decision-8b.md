# Nemotron 3.5 Decision: an 8-billion-parameter model that answers a choice with confidences in one pass

```json
{
  "id": "2026-12-15-nemotron-decision-8b",
  "date": "2026-12-15",
  "title": "Nemotron 3.5 Decision: an 8-billion-parameter model that answers a choice with confidences in one pass",
  "kind": "release",
  "summary": "NVIDIA released Nemotron 3.5 Decision 8B on 2026-12-15, under the OpenMDW 1.1 licence. It writes no text: in one pass it returns JSON with a confidence for each option of a choice, for yes or no, or for a grade on a rubric, and is meant for choosing a model or a tool, deciding when to escalate, triage and policy checks. NVIDIA reports 66 on Artificial Analysis's decision index, 98.05 on BFCL tool calling and 95 on When2Call. The card says its confidences are not calibrated probabilities of being right. It runs in Transformers, vLLM and SGLang; NVIDIA publishes no GGUF build.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "Softanza's agents choose tools and decide when to stop or ask, today by asking a model to write its answer. A decision as a call that returns confidences for named options is a cleaner shape, whatever model answers it."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "agents"
  ],
  "concerns": [
    "correctness",
    "speed"
  ],
  "actions": [
    {
      "area": "stzlib.agentic",
      "do": "study a decision call in the agent layer: given named options, a yes-or-no or a rubric, return a confidence per option read from the model's token probabilities in one pass, with any local model; compare with the agents' present written choice on the tool-choice cases, and record Nemotron 3.5 Decision as the model built for it",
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
      "title": "NVIDIA-Nemotron-3.5-Decision-8B-BF16 (model card)",
      "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16",
      "by": "NVIDIA",
      "read": "2026-12-15"
    },
    {
      "title": "NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 (model card)",
      "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4",
      "by": "NVIDIA",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "routing",
    "tool-choice",
    "classification",
    "nvidia",
    "nemotron"
  ]
}
```

## What happened

NVIDIA released **Nemotron 3.5 Decision 8B** on 2026-12-15, under the OpenMDW 1.1 licence. It is a model of
8.49 billion parameters that writes no text. It answers three kinds of question in one pass, returning JSON:

- **a choice**: a confidence for each option;
- **yes or no**: the confidence of yes;
- **a score**: a grade against a rubric whose levels are in order.

NVIDIA names its uses: choosing a model or a tool, deciding when to hand a case to a person, triage, and security or
policy checks. It was trained from Nemotron-Labs-Diffusion-8B, a model that reads the whole input in both directions,
and reads up to 131,072 tokens.

| reported by NVIDIA | score |
|---|---|
| Artificial Analysis Decision Index 2.1 | 66 overall; When2Call 95 |
| BFCL, tool calling | 98.05 |
| BANKING77, intent of a bank customer's request | 91.53 |
| GPQA Diamond | 46.43 |

The card states that the confidences are not calibrated probabilities of being right. It runs in Transformers, vLLM
and SGLang on an Ampere graphics card or newer, about 17 GB at 16 bits. NVIDIA publishes no GGUF build.

## Why it matters to Softanza

Softanza's agents choose a tool, decide to stop, or ask a person, by asking a model to write its choice. A decision as
a call that names its options and returns a confidence for each is easier to check and to log, and it works with any
local model whose token probabilities the engine can read. This model is the one built for that call.

## What we do

- Send to the agent part of Softanza's library: study a decision call returning confidences, and compare it with the
  present written choice on the tool-choice cases.
- Look again by 2027-03-15.

## Sources

- NVIDIA, [Nemotron 3.5 Decision 8B, BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) and
  [NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4), 2026-12-15.
