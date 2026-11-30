# LLM.OS runs Qwen AI models inside a web page, from a 52 KB engine written in Zig and compiled to WebAssembly: Qwen3-0.6B at about 124 tokens per second on an M3 Max's processor, against 163 for llama.cpp on the same processor, with Python run safely in the same page

```json
{
  "id": "2026-11-28-llm-os-browser-tab",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "LLM.OS runs Qwen AI models inside a web page, from a 52 KB engine written in Zig and compiled to WebAssembly: Qwen3-0.6B at about 124 tokens per second on an M3 Max's processor, against 163 for llama.cpp on the same processor, with Python run safely in the same page",
  "kind": "release",
  "summary": "Tesseracted Labs GmbH published LLM.OS, a web page that looks like a terminal, the window where commands are typed, and runs the small language models Qwen3.5-2B, Qwen3.5-0.8B, Qwen3-1.7B and Qwen3-0.6B. The models' numbers are stored in Q4_K_M, a format of about 4 to 6 bits per number prepared by Unsloth; they are downloaded once and kept by the browser. The engine, the program that computes the model's answer, is 52 to 55 KB. It is written in Zig, a programming language, and compiled to WebAssembly, a compact program format that web browsers run at close to the speed of an ordinary program. It began as a translation of llm.asm, a program written in assembly. It runs on the processor (CPU) with a few threads that share memory, and uses faster multiplications where the browser offers relaxed SIMD, instructions that compute on several numbers at once. Measured on 27 and 28 November 2026 on an Apple M3 Max with 8 threads in Chrome, it produces about 124 tokens (pieces of text) per second with Qwen3-0.6B and about 52 with Qwen3-1.7B, against 163 and 80 for llama.cpp, a widely used program for running models, on the same processor. It reads the prompt one token at a time, at about 160 tokens per second against llama.cpp's 513. The page holds 0.6 to 1.4 GB of memory. A /python command has the model write code that runs in Pyodide, Python made to run in a browser, in the same page, in a sandbox, a closed space that limits what the code can reach: the standard library only, no network, and 15 seconds at most. The page measures how often Qwen3-0.6B's first choice of next token matches the model at full precision: 98.5% at 8 bits, 90.6% at Q4_K_M, 84.4% at Q4_0. The figures are the authors' own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "A small model can run without a server: a 52 KB WebAssembly engine runs a model of 0.6 billion parameters in a web page at about three quarters of the speed of an ordinary program on the same processor. Choose how many bits store each number (the quantization) by measured agreement: at Q4_K_M the 0.6B model's first choice differs from full precision on almost one token in ten.",
    "maintainer": "Softanza's engine is written in Zig, and Softanza runs small models on the machine that holds the data. LLM.OS shows a Zig engine for AI models, compiled to WebAssembly, reaching 76% of llama.cpp's generation speed on the same processor, with tools run in a sandbox in the same page. It is a measured reference for a way of running models in which the user installs nothing.",
    "learner": "This page runs a small AI inside your web browser. The model is downloaded once, and every word is computed on your own computer, so nothing you type leaves it."
  },
  "areas": ["aicha", "harobanda-edge"],
  "domains": ["models", "web", "devices"],
  "concerns": ["sovereignty", "speed", "cost"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "measure a browser version of the way Softanza answers on the client's own machine: run the same small model in Q4_K_M through a Zig engine compiled to WebAssembly (wasm32) on the client's machine, and record generation and prompt speed against the engine that runs outside the browser, the memory the page holds, and the share of first choices that match full precision at each quantization offered", "state": "routed", "dates": {"proposed": "2026-11-28", "routed": "2026-11-28"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "LLM.OS", "url": "https://tesseracted.com/experiments-llm-os/", "by": "Tesseracted Labs GmbH", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["webassembly", "browser", "zig", "inference", "qwen3", "quantization", "small-models", "pyodide"]
}
```

## What happened

Tesseracted Labs GmbH published LLM.OS, a web page that looks like a terminal, the window where commands are typed. It
runs a Qwen language model on the visitor's own processor (CPU), inside the browser tab.

- **The engine.** The engine is the program that computes the model's answer. It is 52 to 55 KB depending on the
  build. It is written in Zig, a programming language, and compiled to wasm32-freestanding: WebAssembly, a compact
  program format that web browsers run at close to the speed of an ordinary program, in a form that needs nothing
  else around it. It began as a translation of llm.asm, the program written in assembly that runs Qwen3-0.6B. A few
  threads share memory to split the work, and browsers that offer relaxed SIMD, instructions that compute on several
  numbers at once, get a faster multiplication of lists of numbers (the dot product).
- **The models.** Qwen3.5-2B, Qwen3.5-0.8B, Qwen3-1.7B and Qwen3-0.6B, all under the Apache 2.0 licence. Their
  numbers are stored in Q4_K_M, a format of about 4 to 6 bits per number prepared by Unsloth: 1,060 MiB for the 1.7B
  model and 382 MiB for the 0.6B. They download once and stay in the browser's storage.
- **Tools.** `/python` has the model write code that runs in Pyodide, the Python language compiled to WebAssembly, in
  the same page. The code runs in a sandbox, a closed space that limits what it can reach: the standard library only,
  no network, stopped after 15 seconds. `/bench` runs a fixed speed test.

Generation speed, in tokens (pieces of text) per second, on an Apple M3 Max with 8 threads, in Chrome running without
a window, measured 27 and 28 November 2026. llama.cpp is a widely used program for running models outside the
browser; Metal is the system Apple's computers use to compute on their graphics processor.

| model | LLM.OS, tokens per second | llama.cpp on the CPU | llama.cpp on Metal |
|---|---|---|---|
| Qwen3-0.6B | about 124 | 163 | 242 |
| Qwen3-1.7B | about 52 | 80 | 147 |
| Qwen3.5-0.8B | about 74 | | |
| Qwen3.5-2B | about 39 | | |

The prompt is read one token at a time, at about 160 tokens per second on the 0.6B model against 513 for llama.cpp.
Storing a model's numbers in fewer bits, called quantization, makes it smaller and changes its answers slightly. The
page measures, over 645 tokens of Qwen3-0.6B, how often the smaller model's first choice of next token matches the
model at full precision: 98.5% at 8 bits, 96.8% at Q6_K, 94.7% at Q5_K_M, 90.6% at Q4_K_M and 84.4% at Q4_0. The
announcement gives the engine as 40 KB; the page gives 52 to 55 KB.

## Why it matters to Softanza

Softanza's engine is written in Zig, and Softanza runs small models on the machine that holds the data. LLM.OS shows
the same kind of engine compiled to WebAssembly, reaching about three quarters of llama.cpp's generation speed on the
same processor, from a file of 52 KB, with the model's code run in a sandbox beside it. In this way of running a model
the user installs nothing and nothing leaves the machine. Its quantization table teaches one thing on its own: choose
the number of bits by measured agreement with full precision, task by task.

## What we do

- Route to the part of Softanza that works on AI models: measure a browser version of the way Softanza answers on the
  client's own machine, with generation and prompt speed against the engine that runs outside the browser, the page's
  memory, and agreement with full precision for each quantization.
- Look again by 2027-02-28.

## Sources

- Tesseracted Labs GmbH, [LLM.OS](https://tesseracted.com/experiments-llm-os/), read 2026-11-28 in full, from a
  LinkedIn announcement the author shared. All figures are the authors' own.
