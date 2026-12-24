# NVIDIA ships a small drafter model with each new model and speeds up llama.cpp; Softanza builds the same method into its own decoder

```json
{
  "id": "2026-11-11-speculative-decoding-dflash",
  "date": "2026-11-11",
  "updated": "2026-12-24",
  "title": "NVIDIA ships a small drafter model with each new model and speeds up llama.cpp; Softanza builds the same method into its own decoder",
  "kind": "practice",
  "summary": "On September 3, 2026 NVIDIA said its work with llama.cpp and vLLM, two open-source programs that run language models, gives up to 1.9 times higher local throughput (text written per second) on a GeForce RTX 5090. It credits GPU kernel work, better speculative decoding and faster prefill. In speculative decoding, a small drafter model guesses the next words and the large model checks them. Since then NVIDIA's new models ship with a small DFlash drafter, which llama.cpp's official server runs, and its open-source C++ runtime TensorRT Edge-LLM (0.11.1, October 28) added the Bolt E4B drafter and TensorRT for RTX on Windows. Most of the speed comes from CUDA code, written in NVIDIA's own programming system for its newest GPUs; the speculative-decoding method itself works on any hardware, and its gain depends on the machine: Softanza measured it slower with a drafter model on one CPU, and on 2026-12-23 the owner of a 2012 workstation reported two models running faster with it turned off.",
  "stance": "correct",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "Softanza's decoder, the part of its engine that writes a model's text, keeps its two paths: the CPU, and wgpu, a library that reaches any graphics card. It measures speculative decoding with a small drafter that cuts text into the same pieces as the main model (the same tokenizer), against its recorded decode speed of 17.6 tokens per second. Measured on 2026-11-11, a drafter model made that CPU slower, at 0.72 to 0.97 times the speed; drafts copied from the text already read, measured on 2026-11-23, made it 1.13 to 1.37 times faster."
  },
  "areas": ["softanza"],
  "domains": ["models", "code"],
  "concerns": ["speed", "sovereignty", "cost"],
  "actions": [
    { "area": "stzlib", "do": "measure speculative decoding in the engine's decoder, written in the Zig programming language (a small drafter proposes several tokens, the main model checks them in one pass), with a drafter that shares the main model's tokenizer, the rule that cuts text into tokens, against the recorded Qwen2.5-Coder-1.5B decode of 17.6 tokens per second on the CPU", "state": "done", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11", "done": "2026-11-11" } },
    { "area": "stzlib", "do": "record the exact upstream ggml commit, the point in ggml's own history, from which Softanza's vendored copy (the copy of ggml kept inside Softanza's own source) was taken, so each later ggml improvement can be judged against it", "state": "done", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11", "done": "2026-11-11" } },
    { "area": "stzlib.intelligence", "do": "for the model doctor, rung MP4 of model placement: run a short trial on the user's own machine that changes one setting at a time (drafting off or on, the number of layers on the graphics card, the length of context), count the drafter in the memory needed, keep the fastest setting that gives the same text, and record the figures", "state": "routed", "dates": { "proposed": "2026-12-24", "routed": "2026-12-24" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "Sparks Fly: NVIDIA Accelerates Local AI at IFA 2026", "url": "https://blogs.nvidia.com/blog/local-ai-ifa-next-gen-agents-nv-pair-rtx-spark/", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "TensorRT Edge-LLM releases (0.11.0 and 0.11.1)", "url": "https://github.com/NVIDIA/TensorRT-Edge-LLM/releases", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "NVIDIA-Nemotron-3.5-Bolt-E4B-4GB (model card, quick start with the DFlash drafter)", "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "Running LLMs locally need not cost the earth", "url": "https://www.linkedin.com/posts/tom-herbison-125665375_localllm-edgeai-ollama-share-7541604127982682112-GTnZ/", "by": "Tom Herbison", "read": "2026-12-24" },
    { "title": "inkling-2-mini fails to load on 16 GB GPU: memory fitting ignores the draft model (issue 20166)", "url": "https://github.com/ollama/ollama/issues/20166", "by": "an Ollama user", "read": "2026-12-24" },
    { "title": "Modelfile reference (draft_num_predict)", "url": "https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx", "by": "Ollama", "read": "2026-12-24" }
  ],
  "review_by": "2027-03-24",
  "tags": ["nvidia", "llama-cpp", "ggml", "speculative-decoding", "inference", "ollama", "old-hardware"]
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

### Update, 2026-12-24: when turning it off is faster

Tom Herbison runs models on an HP Z420, a workstation of 2012 with a four-core processor, 48 GB of memory and a used
graphics card of 16 GB, through Ollama, a program that runs models locally. The figures are the owner's own:

| model | before | after |
|---|---|---|
| Muse Glimmer 1.5, 30 billion parameters | 2 to 3 tokens per second | 22.5, with a context of 64K tokens |
| Qwen4 35B | 19 | 28, with drafting turned off |

For the first model, two settings changed: speculative decoding was turned off, which freed memory on the graphics
card, and every layer of the model moved onto that card. The post leaves open which size of the model was used; the
smallest one Ollama lists is 19 GB, more than the card holds.

The cause is memory. A drafter is a second model and takes its own share of the graphics card. On a small card, that
share pushes part of the main model to the slower processor, and the loss is larger than what drafting gains. A report
to Ollama of December 2026 shows the same limit from another side: a model fails to load on a 16 GB card with its
drafter, and loads without it, because the program leaves the drafter out of the memory it plans. In Ollama the setting
is `draft_num_predict`, and 0 turns drafting off.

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

**What Softanza measured.** Both proposals were built on 2026-11-11. With a drafter model, Softanza's decoder writes
the same text and runs at 0.72 to 0.97 times its plain speed on the CPU tested, because the drafter's own work costs
more than it saves. On 2026-11-23 Softanza built a second form, which drafts by copying what followed the same words
earlier in the text and needs no second model. On 36 support tickets, each asked for a quotation, it gave the same text
every time, 1.31 to 1.37 times faster on a small model and 1.13 times on Bolt E4B. Both stay optional. So the choice
belongs to the machine and the task, and a short trial on the user's own computer can make it.

## What we do

- Propose to the intelligence desk, for its model doctor: a short trial that changes one setting at a time on the
  user's machine, counts the drafter in the memory needed, and keeps the fastest setting that gives the same text.
- Done on 2026-11-11: a measured speculative decoder in the engine, against the recorded speed.
- Done on 2026-11-11: the upstream ggml version, v0.15.3, recorded beside the copy of ggml kept in the source.
- Look again by 2027-03-24.

## Sources

- NVIDIA, [Sparks Fly: NVIDIA Accelerates Local AI at IFA 2026](https://blogs.nvidia.com/blog/local-ai-ifa-next-gen-agents-nv-pair-rtx-spark/),
  September 3, 2026, read 2026-11-11.
- NVIDIA, [TensorRT Edge-LLM releases](https://github.com/NVIDIA/TensorRT-Edge-LLM/releases), 0.11.0 and 0.11.1, read
  2026-11-11.
- NVIDIA, [Nemotron 3.5 Bolt E4B model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB), quick
  start with the DFlash drafter, read 2026-11-11.
- Tom Herbison, [Running LLMs locally need not cost the earth](https://www.linkedin.com/posts/tom-herbison-125665375_localllm-edgeai-ollama-share-7541604127982682112-GTnZ/),
  LinkedIn, 2026-12-23.
- Ollama, [issue 20166](https://github.com/ollama/ollama/issues/20166),
  [Modelfile reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx) and
  [Muse Glimmer 1.5](https://ollama.com/library/muse-glimmer-1.5), read 2026-12-24.
