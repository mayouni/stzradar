# Mistral 5 Nano and Flash: two open-weight previews, built with NVIDIA, under a licence that charges large users

```json
{
  "id": "2026-12-20-mistral-5-nano-and-flash",
  "date": "2026-12-20",
  "updated": "2026-12-29",
  "title": "Mistral 5 Nano and Flash: two open-weight previews, built with NVIDIA, under a licence that charges large users",
  "kind": "release",
  "summary": "On 2026-12-17 Mistral released previews of two open-weight mixture-of-experts models made with NVIDIA and the Nemotron Coalition: Mistral 5 Nano, 95B parameters with 7B active, and Mistral 5 Flash, 422B with 24B active. Their licence, the Mistral Ecosystem Open-Weight 5 licence, is a modified MIT licence that is free unless the user is a model host or a large company; testing and benchmarking are allowed. By Mistral's own figures Flash solves 77% of 200 held-out pull requests from Mistral's code base against 60% for Mistral Large 4, and Nano runs on a single Hopper GPU. API prices are $0.21 and $0.60 per million input and output tokens for Flash, half that for Nano. The post states no context length and names no supported languages.",
  "stance": "watch",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Nano is small in active parameters only: 95B weights do not fit Softanza's local tier. The intelligence desk measures it on CODEBENCH once a quantized build and a final licence text exist, and reads the licence's threshold before any use beyond testing."
  },
  "areas": ["stzlib.intelligence"],
  "domains": ["models", "code"],
  "concerns": ["cost", "sovereignty"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "when the final Mistral 5 weights and licence text are published, read the licence's threshold for paying users and, if Softanza's use falls under it, measure Mistral 5 Nano on CODEBENCH beside the models it already runs, with its memory at load", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-28" } }
  ],
  "status": "analysed",
  "confidence": "claimed",
  "sources": [
    { "title": "Mistral 5. Nano and Flash", "url": "https://mistral.ai/news/mistral-5/", "by": "Mistral AI", "read": "2026-12-20" },
    { "title": "Mistral 5 Ecosystem Open-Weight License", "url": "https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md", "by": "Mistral AI", "read": "2026-12-28" }
  ],
  "review_by": "2027-02-20",
  "tags": ["mistral", "nvidia", "open-weights", "moe", "licence", "coding"]
}
```

## What happened

On December 17, 2026, Mistral AI released previews of two models, made with NVIDIA and the Nemotron Coalition:

- **Mistral 5 Nano**: a mixture of experts with 95 billion parameters, 7 billion active for each token.
- **Mistral 5 Flash**: 422 billion parameters, 24 billion active. Its weights are on Hugging Face.

A mixture of experts stores many sub-networks and runs only a few of them for each token, so the active count sets the
speed while the total count sets the memory.

Both are published under the Mistral Ecosystem Open-Weight 5 licence, which Mistral calls a modified MIT licence: free
to use unless the user hosts models or is a large company, with testing and benchmarking always allowed.

The figures are Mistral's own. Flash solves 77% of 200 pull requests held out from Mistral's own code base, against 60%
for Mistral Large 4, and scores 40.4 on the Artificial Analysis Intelligence Index. Nano runs on a single NVIDIA Hopper
GPU and, Mistral says, more than fifteen times faster than Large 4. The API charges $0.21 per million input tokens and
$0.60 per million output tokens for Flash, and half for Nano. The post gives no context length, no memory figures and no
list of languages.

## Added on 2026-12-28: the licence text and the security figures

The licence is published with the preview weights. A separate paid agreement is needed in two cases: the user's group earns
more than 1 billion US dollars in twelve months, or it runs a "Model as a Service", which means giving other people access to
the model with real control over its inputs, its settings or its training data. Two uses stay outside that second case: a
finished product with the model inside a specific feature, and passing requests on to a model hosted by someone else.
Temporary internal tests are always allowed.

On security work, Mistral's model card gives Flash 65.0 on the Cyber Index of Artificial Analysis, against 56.8 for DeepSeek
V4.1 Flash and 36.4 for GLM-5.3. On the general coding index of the same card, DeepSeek is ahead, 49.0 against 43.1. An
engineer's first experience, and how to test such a claim, are in
[Which AI finds the security holes?](2026-12-28-testing-an-ai-code-reviewer.md)

## Why it matters to Softanza

Softanza's intelligence desk measures coding models on its own benchmark, CODEBENCH, and runs small models on the
machine. Nano is named small, but 95 billion weights need far more memory than the local tier has; it is a candidate for
a served tier only. Its licence is the other question: free use stops at a threshold the post describes only in words.

## What we do

- Watch for the final weights and the licence text, then measure Nano if the licence allows Softanza's use.
- Look again by 2027-02-20.

## Sources

- Mistral AI, [Mistral 5. Nano and Flash](https://mistral.ai/news/mistral-5/), 2026-12-17, read 2026-12-20.
- Mistral AI, [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md), read 2026-12-28.
