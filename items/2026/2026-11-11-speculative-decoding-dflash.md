# NVIDIA ships a small drafter model with each new model and speeds up llama.cpp; Softanza builds the same method into its own decoder

```json
{
  "id": "2026-11-11-speculative-decoding-dflash",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA ships a small drafter model with each new model and speeds up llama.cpp; Softanza builds the same method into its own decoder",
  "kind": "practice",
  "summary": "On September 3, 2026 NVIDIA said its work with llama.cpp and vLLM, two open-source programs that run language models, gives up to 1.9 times higher local throughput (text written per second) on a GeForce RTX 5090. It credits GPU kernel work, better speculative decoding and faster prefill. In speculative decoding, a small drafter model guesses the next words and the large model checks them. Since then NVIDIA's new models ship with a small DFlash drafter, which llama.cpp's official server runs, and its open-source C++ runtime TensorRT Edge-LLM (0.11.1, October 28) added the Bolt E4B drafter and TensorRT for RTX on Windows. Most of the speed comes from CUDA code, written in NVIDIA's own programming system for its newest GPUs; the speculative-decoding method itself works on any hardware.",
  "stance": "correct",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Softanza's decoder, the part of its engine that writes a model's text, keeps its two paths: the CPU, and wgpu, a library that reaches any graphics card. It measures speculative decoding with a small drafter that cuts text into the same pieces as the main model (the same tokenizer), against its recorded decode speed of 17.6 tokens per second."
  },
  "areas": ["softanza"],
  "domains": ["models", "code"],
  "concerns": ["speed", "sovereignty", "cost"],
  "actions": [
    { "area": "stzlib", "do": "measure speculative decoding in the engine's decoder, written in the Zig programming language (a small drafter proposes several tokens, the main model checks them in one pass), with a drafter that shares the main model's tokenizer, the rule that cuts text into tokens, against the recorded Qwen2.5-Coder-1.5B decode of 17.6 tokens per second on the CPU", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } },
    { "area": "stzlib", "do": "record the exact upstream ggml commit, the point in ggml's own history, from which Softanza's vendored copy (the copy of ggml kept inside Softanza's own source) was taken, so each later ggml improvement can be judged against it", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "Sparks Fly: NVIDIA Accelerates Local AI at IFA 2026", "url": "https://blogs.nvidia.com/blog/local-ai-ifa-next-gen-agents-nv-pair-rtx-spark/", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "TensorRT Edge-LLM releases (0.11.0 and 0.11.1)", "url": "https://github.com/NVIDIA/TensorRT-Edge-LLM/releases", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "NVIDIA-Nemotron-3.5-Bolt-E4B-4GB (model card, quick start with the DFlash drafter)", "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB", "by": "NVIDIA", "read": "2026-11-11" }
  ],
  "review_by": "2027-01-11",
  "tags": ["nvidia", "llama-cpp", "ggml", "speculative-decoding", "inference"]
}
```

## What happened

At IFA, a trade fair for consumer electronics, on September 3, 2026, NVIDIA announced faster local inference: running
language models on one's own computer, not on a remote server. The gain comes from its work with two open-source
projects, llama.cpp and vLLM, programs that load a model and answer requests with it. NVIDIA reports up to 1.9 times
higher throughput, the amount of text written per second, for llama.cpp on a GeForce RTX 5090 graphics card. It
credits three things: optimised kernels (small routines the graphics card runs), improved speculative decoding, and
faster prefill, the step in which the model reads the prompt before it writes. For vLLM it reports 1.2 to 1.4 times
on its workstations and its DGX Spark systems. The same post announced PAIR, a free, open-source router that spreads
requests to run models across the PCs of a home network.

A model writes text one token at a time; a token is a piece of a word. Speculative decoding has since become part of
how NVIDIA ships a model. A small model, the drafter, guesses the next several tokens, and the main model checks them
all in one pass. The main model keeps only the tokens it would have written itself, so the answer is unchanged and
arrives sooner. Nemotron 3.5 Bolt E4B and Nemotron 3.5 Parse each come with a drafter of the DFlash kind, and the
Bolt model's page shows how to run it in llama.cpp's official server for CUDA, NVIDIA's programming system for its
graphics cards. TensorRT Edge-LLM is NVIDIA's open-source C++ runtime, a program that runs models, for devices that
work outside a data centre. It added DFlash2 drafting in 0.11.0 (September 29). In 0.11.1 (October 28) it added the
Bolt E4B drafter, and the building of models on Windows through TensorRT for RTX. The speed figures are NVIDIA's.

## Why it matters to Softanza

Softanza runs its models through its own decoder, the part of its engine that writes a model's text. The decoder is
written in Zig, a programming language, over a copy of ggml, a library of model arithmetic, built for the CPU. Large
matrix products go to the graphics card through wgpu, a library that reaches graphics cards of any make. Softanza's
design for running models chose that path on purpose: a CUDA path would make every Softanza application ship NVIDIA's
runtime libraries and run only on NVIDIA hardware. So NVIDIA's CUDA kernels and TensorRT runtimes stay outside
Softanza, and Softanza does not gain the 1.9 times by taking a newer version of a library it uses.

The method does reach Softanza. On a laptop, a small model spends most of its time writing tokens (17.6 tokens per
second recorded for Qwen2.5-Coder-1.5B on the CPU). Speculative decoding speeds this up on any hardware without
changing a single output token. Softanza already holds small models that cut text into tokens the same way as larger
ones (the same tokenizer family), so they can draft for them. Radar's stance here is "correct": take the idea, and
build it the way Softanza builds, in its own decoder, measured.

The same work records the exact point in ggml's history from which Softanza's copy was taken. Every later ggml
improvement, NVIDIA's included, is judged against that point.

## What we do

- Propose to stzlib, Softanza's library, a measured speculative decoder in the engine, against the recorded speed.
- Propose to stzlib the upstream ggml commit, recorded beside the copy of ggml kept in its source.
- Look again by 2027-01-11.

## Sources

- NVIDIA, [Sparks Fly: NVIDIA Accelerates Local AI at IFA 2026](https://blogs.nvidia.com/blog/local-ai-ifa-next-gen-agents-nv-pair-rtx-spark/),
  September 3, 2026, read 2026-11-11.
- NVIDIA, [TensorRT Edge-LLM releases](https://github.com/NVIDIA/TensorRT-Edge-LLM/releases), 0.11.0 and 0.11.1, read
  2026-11-11.
- NVIDIA, [Nemotron 3.5 Bolt E4B model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB), quick
  start with the DFlash drafter, read 2026-11-11.
