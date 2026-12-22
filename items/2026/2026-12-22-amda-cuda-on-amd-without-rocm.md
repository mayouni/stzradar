# AMDA: unmodified CUDA programs on AMD GPUs from a 16 MiB Rust runtime, with no ROCm installed

```json
{
  "id": "2026-12-22-amda-cuda-on-amd-without-rocm",
  "date": "2026-12-22",
  "title": "AMDA: unmodified CUDA programs on AMD GPUs from a 16 MiB Rust runtime, with no ROCm installed",
  "kind": "release",
  "summary": "Chang Wook Lee's AMDA (Apache 2.0, started 2026-11-20) is a clean-room GPU runtime and compiler in Rust with no outside crates. It replaces the CUDA libraries (libcuda, cudart, cuBLAS, cuBLASLt, NCCL, NVML, cuDNN and others) with shims that talk to AMD's Linux kernel driver directly, so unmodified CUDA binaries and wheels (llama.cpp, PyTorch 2.16, Triton 3.9, vLLM 0.35) run on AMD GPUs with no ROCm libraries loaded. The runtime is a 16 MiB archive, against a 10 to 25 GB ROCm install. On one MI300X it beats stock ROCm 10.2 on all eight llama.cpp benchmarks of Qwen4-35B-A3B, by 9 to 18 per cent on prompt reading and 0 to 2 per cent on generation, by the author's figures; eight-GPU AllReduce of small messages is 7 to 9.5 times faster. It is verified by the author on CDNA3 (MI300X, MI325X) and by community testers on CDNA4, RDNA2, RDNA3, RDNA4 and the Ryzen AI Max APU (gfx1151). It runs on Linux only. Softanza's GPU plane uses Vulkan and needs no CUDA compatibility; AMDA matters to Softanza's edge machines, where an AMD Ryzen AI board would otherwise carry a ROCm install many times larger than the rest of the system.",
  "stance": "watch",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "Softanza's engine reaches the GPU through Vulkan, which runs on AMD, NVIDIA and Intel alike, so AMDA is no dependency. For a Ryzen AI edge board it shows that the GPU stack can be a 16 MiB runtime instead of a 10 to 25 GB ROCm install.",
    "developer": "AMDA puts libraries with CUDA's names on the library path; a program built for CUDA loads them and runs on an AMD GPU through the Linux kernel driver, with no recompilation."
  },
  "areas": ["softanza"],
  "domains": ["models", "devices"],
  "concerns": ["cost", "sovereignty"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "cleett/amda (README)", "url": "https://github.com/cleett/amda", "by": "Chang Wook Lee", "read": "2026-12-22" }
  ],
  "review_by": "2027-03-22",
  "tags": ["amd", "rocm", "cuda", "gpu", "rust", "llama-cpp", "mi300x", "ryzen-ai"]
}
```

## What happened

Chang Wook Lee published AMDA, a GPU runtime and compiler written from scratch in Rust with no outside libraries. It
lets programs built for NVIDIA's CUDA run, unchanged, on AMD GPUs.

- **How it works.** AMDA provides libraries with the same names as CUDA's: `libcuda`, `libcudart`, cuBLAS, cuBLASLt,
  NCCL for multi-GPU messages, NVML, cuDNN and others. A program finds them on its library path (`amda-run` sets it
  for one command) and AMDA talks directly to AMD's Linux kernel driver (`/dev/kfd`). No part of ROCm, AMD's own
  software stack, is loaded.
- **Size.** The runtime is a 16.02 MiB archive, or an 8.55 MiB Debian package, with 42 precompiled GPU modules inside.
  A ROCm install is 10 to 25 GB.
- **What runs.** Unmodified llama.cpp, PyTorch 2.16, Triton 3.9 and vLLM 0.35, and CUDA programs built for NVIDIA
  architectures sm_61 to sm_90. `amda-nvcc` compiles `.cu` files with upstream Clang, without NVIDIA's compiler.
- **Speed, by the author's figures.** On one MI300X, AMDA beats stock ROCm 10.2 on all eight llama.cpp benchmarks of
  Qwen4-35B-A3B: prompt reading 9 to 18 per cent faster (7,641 against 6,861 tokens per second at 8-bit), generation
  0 to 2 per cent faster (138.7 against 136.2). On eight MI300X, an AllReduce of 4 KiB takes 19 microseconds against
  180. Large matrix products are level with ROCm on MI325X and slower on MI355X (0.82 to 0.96 times).
- **Hardware.** Verified by the author on CDNA3 (MI300X, MI325X), and by community testers on their own machines on
  CDNA4 (MI355X), RDNA2 (RX 6000), RDNA3, RDNA4 (RX 9070 XT, Radeon AI PRO R9700) and the Ryzen AI Max APU (gfx1151).
  Each report is published in the repository.
- **Platform.** Linux only, x86_64; source builds and tests also run on macOS against a simulated GPU.

## Why it matters to Softanza

Softanza's engine reaches the GPU through Vulkan, which runs on AMD, NVIDIA and Intel GPUs alike, so it carries no CUDA
program over and runs without AMDA. The lesson is about size, at the edge. Radar proposed on 2026-12-15 a
congatec module with AMD Ryzen AI for Maqeen's rugged tier, a board that AMD supports with ROCm. AMDA shows that the
GPU stack of such a board can be a 16 MiB runtime that talks to the kernel driver, as Softanza's own engine does
through Vulkan.

## What we do

- Watch it, and look again by 2027-03-22.

## Sources

- Chang Wook Lee, [cleett/amda](https://github.com/cleett/amda), read 2026-12-22.
- First seen in a LinkedIn post by Chang Wook Lee, 2026-12-22.
