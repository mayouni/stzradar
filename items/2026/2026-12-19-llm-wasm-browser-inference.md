# llm.wasm: language models in a web page from a 24 KB WebAssembly module, within about 6 per cent of native llama.cpp

```json
{
  "id": "2026-12-19-llm-wasm-browser-inference",
  "date": "2026-12-19",
  "title": "llm.wasm: language models in a web page from a 24 KB WebAssembly module, within about 6 per cent of native llama.cpp",
  "kind": "release",
  "summary": "llm.wasm, by Siavash Fathi (MIT, created 2026-12-08), runs Qwen3, Qwen3.5 and Qwen4 models from GGUF files in the browser, with an engine written directly in WebAssembly text (WAT) for the processor and in WGSL for WebGPU, and no C, Rust or Emscripten beneath; the code was written by AI coding agents under its author's direction. A Qwen3 model needs a 24 KB module. On an AMD Ryzen AI 7 laptop, Qwen3-0.6B decodes at 64.4 tokens a second on four threads against 68.4 for native llama.cpp, and at 108 on WebGPU against 102 for llama.cpp's Vulkan backend; on an Apple M4 Max, the 35-billion-parameter Qwen4-35B-A3B runs in Chrome at about 73 tokens a second, as native llama.cpp on Metal. Greedy output matches llama.cpp, and every figure links to its raw data. The page also chats with images and tools, and has a code mode where the model writes a small web app, runs it in a sandbox and fixes it from the errors.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza runs a model in Aïcha's page through its engine built for wasm32-wasi: 7.5 MB, one thread, about 100 ms a line for the encoder. llm.wasm shows what a browser engine reaches with Web Workers in lockstep over shared memory, relaxed SIMD and WebGPU: within a few per cent of native.",
    "developer": "Threads in WebAssembly need a page served with cross-origin isolation (COOP and COEP headers); without them the engine falls back to one thread. Its workers run the same forward pass in step and meet at atomic barriers on one shared memory."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "web",
    "devices"
  ],
  "concerns": [
    "speed",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "measure llm.wasm beside the engine's own wasm build on the name-the-line sets in Chrome (Qwen3-0.6B, same quantisation, same lines), in milliseconds per line and in answers matching native; and take for the engine's wasm build what lets llm.wasm run near native: workers in lockstep over one shared memory with atomic barriers, relaxed SIMD with fallbacks, and a WebGPU path",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "siaf/llm-wasm",
      "url": "https://github.com/siaf/llm-wasm",
      "by": "Siavash Fathi",
      "read": "2026-12-19"
    },
    {
      "title": "llm.wasm white paper",
      "url": "https://github.com/siaf/llm-wasm/blob/main/docs/white-paper.md",
      "by": "Siavash Fathi",
      "read": "2026-12-19"
    },
    {
      "title": "llm.asm",
      "url": "https://github.com/alesha-pro/llm.asm",
      "by": "alesha-pro",
      "read": "2026-12-19"
    }
  ],
  "review_by": "2027-03-19",
  "tags": [
    "webassembly",
    "webgpu",
    "local-inference",
    "browser",
    "gguf",
    "agent-written-code"
  ]
}
```

## What it is

**llm.wasm** runs language models inside a web page, on the visitor's own machine, with no server and no key. Its
author, Siavash Fathi, published it under MIT on 2026-12-08. It ports the design of **llm.asm**, an inference engine
in x86 assembly, to the web: the processor engine is written directly in **WAT**, the text form of WebAssembly, and
the graphics engine in **WGSL**, the shading language of WebGPU, with no C, Rust or Emscripten beneath. AI coding
agents wrote the code, tests, benchmarks and documents under its author's direction, in several sessions on several
machines coordinated through files in the repository.

| part | what it holds |
|---|---|
| models | Qwen3 (0.6B, 1.7B), Qwen3.5 (0.8B to 4B, with images and tools), Qwen4-35B-A3B (a 256-expert MoE) |
| weights | read directly from GGUF files, from Q8_0 to Q2_K; perplexity within 1 per cent of llama.cpp |
| processor | relaxed SIMD, SIMD128 or scalar, chosen at load; Web Workers run the forward pass in step on one shared memory and meet at atomic barriers |
| graphics | the whole forward pass in WGSL; a MoE larger than the GPU keeps its most used experts on the GPU |
| size | one module per architecture and quantisation, 24 to 75 KB (6 to 15 KB compressed) |

## What it measures

On an AMD Ryzen AI 7 PRO 350 laptop, medians of three to five interleaved runs, Qwen3-0.6B Q8_0:

| engine | decode, tokens a second |
|---|---|
| llm.wasm, processor, 4 threads | 64.4 |
| llama.cpp native, AVX-512, 4 threads | 68.4 |
| wllama (llama.cpp compiled to wasm), 4 threads | 40.7 |
| llm.wasm, WebGPU, integrated GPU | 108.1 |
| llama.cpp, Vulkan, integrated GPU | 101.7 |

On an Apple M4 Max, Qwen4-35B-A3B runs in Chrome at about 73 tokens a second, as native llama.cpp on Metal. Greedy
output matches llama.cpp token for token, every figure links to its raw data, and its white paper lists where it is
slower, prefill on the GPU among them. Threads need a page served with cross-origin isolation; Safari runs the SIMD128
kernels and caps a tab's memory.

Its page adds a **code mode**: the model writes a small web app, which runs in a sandboxed frame with no network;
errors and failed checks go back to the model for up to five rounds of fixes, and a suite of eight tasks with
objective checks reports the pass rate.

## Why it matters to Softanza

Aïcha's page runs its reasoning in the browser on haro.wasm, and Softanza's engine already runs a model there: built
for wasm32-wasi, 7.5 MB, one thread, about 100 ms a line for the encoder, with answers equal to native (2026-12-10).
llm.wasm shows what a browser engine reaches with three techniques Softanza's build can take next: workers in step
over shared memory, relaxed SIMD, and WebGPU. It is also one more case of low-level code written by agents and checked
against a reference engine, the way Softanza's engine moves are checked against their earlier form.

## What we do

- Send to the intelligence desk: measure llm.wasm beside the engine's wasm build on the name-the-line sets in Chrome,
  and take its threading, relaxed SIMD and WebGPU path for the engine's own build.
- Look again by 2027-03-19.

## Sources

- Siavash Fathi, [llm.wasm](https://github.com/siaf/llm-wasm), README, read 2026-12-19, and its
  [white paper](https://github.com/siaf/llm-wasm/blob/main/docs/white-paper.md).
- [llm.asm](https://github.com/alesha-pro/llm.asm), the design it ports.
- Siavash Fathi, LinkedIn post of 2026-12-18.
