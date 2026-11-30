# NVIDIA's Nemotron 3.5 Bolt E4B: a 4 GB model for AI agents on the user's own computer; Softanza's engine learns its Gemma 4 design and the model court tests it

```json
{
  "id": "2026-11-11-nemotron-bolt-e4b",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA's Nemotron 3.5 Bolt E4B: a 4 GB model for AI agents on the user's own computer; Softanza's engine learns its Gemma 4 design and the model court tests it",
  "kind": "release",
  "summary": "On October 23, 2026 NVIDIA released Nemotron 3.5 Bolt E4B, a small language model made from Google's Gemma 4 E4B by further training with reinforcement learning, a method that rewards the model for good results. It was trained for using tools over several turns of a conversation, following instructions, and grounding, which means answering from the sources it is given. It has 8 billion parameters, 4 billion of them effective, reads 64K tokens (pieces of words) at once, and ships as a 4 GB Q4_K_M GGUF file (its numbers stored in about 4 bits) for llama.cpp, a program that runs models on ordinary computers. A companion DFlash drafter, a small model that guesses the next tokens so the large one only checks them, speeds it up; this is speculative decoding. Its weights, training data and recipes are published under the OpenMDW-1.1 licence, and NVIDIA's own benchmark table puts it ahead of Gemma 4 E4B on most of 21 agent and instruction tests.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A 4 GB open model trained for tool calls and short answers now runs on an ordinary computer through llama.cpp; Softanza tests it on its own golden sets, fixed questions with known answers, before it offers it.",
    "maintainer": "Bolt E4B uses the Gemma 4 design, so Softanza's engine learns to run that model family first. Then the model court, Softanza's bench that tests models side by side on the same questions, compares Bolt with Granite-4.0-1b on extraction, classification and brief."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "agents"],
  "concerns": ["cost", "speed", "sovereignty"],
  "actions": [
    { "area": "stzlib", "do": "add the Gemma 4 decoder family (Gemma 4 E4B and its per-layer embeddings) to the engine's own decoder, the part of Softanza's engine, written in the Zig language, that runs a model; check it token by token against a reference run of the same GGUF file", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } },
    { "area": "stzlib.intelligence", "do": "put Nemotron 3.5 Bolt E4B (Q4_K_M) before the model court as a challenger to Granite-4.0-1b on the support-desk golden sets, read by the probability of each allowed answer as the current model is, and record its speeds on the CPU and through wgpu, a library that runs work on the graphics card, on the 6 GB laptop GPU beside the scores", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-11" } }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    { "title": "NVIDIA-Nemotron-3.5-Bolt-E4B-4GB (model card)", "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "NVIDIA's models on Hugging Face, Nemotron 3.5", "url": "https://huggingface.co/models?author=nvidia&sort=created&search=nemotron-3.5", "by": "Hugging Face", "read": "2026-11-11" }
  ],
  "review_by": "2027-01-11",
  "tags": ["nvidia", "nemotron", "slm", "gguf", "local-agents", "gemma"]
}
```

## What happened

NVIDIA published Nemotron 3.5 Bolt E4B on October 23, 2026, on Hugging Face, a website that hosts AI models, and on
its own build site. The model card, the page that describes the model, calls it a small language model. It was made
from Google's Gemma 4 E4B instruction model by further training (post-training) with reinforcement learning in several
environments, a method called GRPO, on following instructions, using tools in several steps, holding a conversation
over several turns, and writing structured output, answers in a fixed format such as JSON. It has 8 billion
parameters, of which about 4 billion are used for each token (its "effective" size), and it reads up to 64K tokens of
context, the text the model sees at once. It has a thinking mode, in which it writes out its reasoning before it
answers; a switch in the chat template, the text pattern that frames a conversation, turns it on or off.

The release is shaped for use on a person's own computer. The 4 GB file is a Q4_K_M GGUF, a file whose numbers are
stored in about 4 bits, that llama.cpp, Ollama and LM Studio (programs that run models locally) load directly. A
separate DFlash drafter of about 0.4 billion parameters speeds up writing by speculative decoding: the small drafter
guesses the next tokens and the large model checks them in one step. NVIDIA's table, measured by NVIDIA in its own
test setup, compares it with Gemma 4 E4B, Qwen3.5 4B and NVIDIA's own Nemotron 3 Nano 4B, both at full precision
(numbers at their original size) and at Q4_K_M. The 4-bit Bolt scores highest on most of the 21 rows, including tests
of whether it keeps to the order of authority among its instructions and whether it uses tools reliably. It scores
below Qwen3.5 4B on long texts and on some tool tests. Weights, post-training data and recipes are published under
OpenMDW-1.1; the Gemma 4 base stays under Apache 2.0.

## Why it matters to Softanza

The intelligence part of Softanza's library runs small models on the user's own machine. It does so through its own
decoder, written in Zig, over a CPU build of ggml, a library for the arithmetic of AI models. It chooses among models
with a model court, Softanza's bench that tests models side by side on the same questions. A challenger replaces the
current model only when an exact statistical test, run on the golden items where the two disagree, says its wins are
unlikely to be chance. The golden items are fixed questions with known answers. On the support-desk sets of October
2026 the first model to beat a hand-written floor, a program of fixed rules that a model must beat to be worth using,
was Granite-4.0-1b on extraction, read by the probability of each allowed answer. Below 1 billion parameters, every
model lost to the floors.

Bolt E4B is aimed at that range: a model of the 4 GB class trained for the work Softanza's agents do (calling tools,
following instructions, keeping answers short and based on their sources). Its figures are NVIDIA's; the court
measures it on Softanza's own questions. The engine's decoder runs the llama, Qwen2, Qwen3, SmolLM and Granite
families of models. Gemma 4 is the family Bolt needs, and adding it also lets the engine run Gemma 4 itself and the
other models built on it.

## What we do

- Propose to stzlib, Softanza's library, the Gemma 4 decoder family, checked token by token against a reference run.
- Propose to the intelligence part of the library a hearing at the model court: Bolt E4B against Granite-4.0-1b,
  with speeds recorded beside the scores.
- Look again by 2027-01-11, with the court's verdict if it exists.

## Sources

- NVIDIA, [NVIDIA-Nemotron-3.5-Bolt-E4B-4GB model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB),
  read 2026-11-11. Benchmark figures are NVIDIA's own.
- Hugging Face, [NVIDIA's Nemotron 3.5 models](https://huggingface.co/models?author=nvidia&sort=created&search=nemotron-3.5),
  read 2026-11-11.
