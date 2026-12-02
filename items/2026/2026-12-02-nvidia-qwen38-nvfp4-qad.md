# NVIDIA's Qwen3.8-27B in 4-bit NVFP4 by quantization-aware distillation: 2.8 times smaller, within 0.6 points of the original

```json
{
  "id": "2026-12-02-nvidia-qwen38-nvfp4-qad",
  "date": "2026-12-02",
  "title": "NVIDIA's Qwen3.8-27B in 4-bit NVFP4 by quantization-aware distillation: 2.8 times smaller, within 0.6 points of the original",
  "kind": "release",
  "summary": "NVIDIA published Qwen3.8-27B-NVFP4-QAD, Alibaba's Qwen3.8-27B model with its weights and activations in NVFP4, NVIDIA's 4-bit floating-point format. The checkpoint falls from 55.6 GB in BF16 to 19.9 GB, 2.8 times smaller. It was made by quantization-aware distillation (QAD): the original BF16 model served as teacher, and the 4-bit student was trained on 1.26 billion tokens to match the teacher's token probabilities. On six benchmarks the 4-bit model stays within 0.56 points of the original, and rises on two: GPQA Diamond 88.19 to 87.94, IFBench 79.25 to 79.04, MMMU Pro 75.78 to 75.61, SciCode 48.34 to 48.82, Terminal-Bench 2.1 77.25 to 76.69, AA-LCR 78.63 to 79.13. It runs with vLLM or SGLang on NVIDIA Blackwell GPUs, under the NVIDIA Open Model Agreement over the Apache 2.0 base.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza's engine runs local models in 4-bit GGUF files made after training, and measured lower-bit files on its own task sets (LITTLEBIT-LOWBIT-01). QAD is the other road to 4 bits: training the small model against the original, which keeps the scores of the original on this card. The ggml copy in Softanza's engine already defines the NVFP4 type with processor kernels, and community GGUF copies of this model exist, so a QAD file of a model family the engine runs can be measured beside the usual 4-bit file.",
    "learner": "Quantization stores a model's numbers with fewer bits, so it takes less memory and runs faster. Done after training, it loses some accuracy; quantization-aware distillation trains the small model to copy the original model's answers, recovering most of what was lost."
  },
  "areas": ["softanza"],
  "domains": ["models"],
  "concerns": ["cost", "correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "check that the engine's vendored ggml reads NVFP4 tensors from a GGUF file on the processor, and when a model family the engine runs gets a QAD NVFP4 release, measure it beside its Q4_K_M file on the desk's own task sets, for score, size, memory and speed, as LITTLEBIT-LOWBIT-01 did for low-bit files", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "nvidia/Qwen3.8-27B-NVFP4-QAD (model card)", "url": "https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4-QAD", "by": "NVIDIA", "read": "2026-12-02"},
    {"title": "How quantization-aware training enables low-precision accuracy recovery", "url": "https://developer.nvidia.com/blog/how-quantization-aware-training-enables-low-precision-accuracy-recovery/", "by": "NVIDIA", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["quantization", "nvfp4", "qad", "distillation", "qwen", "nvidia", "low-bit"]
}
```

## What happened

NVIDIA published `Qwen3.8-27B-NVFP4-QAD` on Hugging Face: Alibaba's Qwen3.8-27B, a model of 27 billion parameters that
reads text, images and video, with the weights and activations of its linear layers stored in NVFP4, NVIDIA's 4-bit
floating-point format.

**How it was made.** Quantization stores a model's numbers in fewer bits. Done after training, it costs some accuracy.
NVIDIA used quantization-aware distillation (QAD) instead: the original model in BF16 is the teacher, the 4-bit model
is the student, and the student is trained, on 1.26 billion tokens of NVIDIA's own conversation data, so that its
token probabilities match the teacher's. Each training step quantizes the weights, and the gradients move the
underlying weights so that their 4-bit form matches the teacher better.

| benchmark | original (BF16) | 4-bit (NVFP4 QAD) |
|---|---|---|
| GPQA Diamond (graduate science questions) | 88.19 | 87.94 |
| IFBench (following instructions) | 79.25 | 79.04 |
| MMMU Pro (reasoning over images) | 75.78 | 75.61 |
| SciCode (scientific programming) | 48.34 | 48.82 |
| Terminal-Bench 2.1 (agent tasks in a terminal) | 77.25 | 76.69 |
| AA-LCR (recall from long context) | 78.63 | 79.13 |

The checkpoint goes from 55.6 GB to 19.9 GB, 2.8 times smaller, and every score stays within 0.56 points of the
original. The model runs with vLLM or SGLang on NVIDIA Blackwell GPUs, whose tensor cores compute in FP4. The weights
are under the NVIDIA Open Model Agreement; the Qwen base model is Apache 2.0. Community GGUF copies of this model
already exist for llama.cpp.

## Why it matters to Softanza

Softanza's engine runs local models from GGUF files quantized after training, most often at 4 bits (Q4_K_M), and its
intelligence desk measured lower-bit files on Softanza's own tasks (LITTLEBIT-LOWBIT-01): each kept its task results,
and the 4-bit Q4_K_M file stayed the fastest on the processor. QAD is a second road to 4 bits, where the small model
is trained against the original, and this card shows what it keeps.

The ggml copy vendored in Softanza's engine already defines the NVFP4 type, with kernels for the processor. So when a
model family the engine runs gets a QAD release in NVFP4, the engine can measure it beside the usual Q4_K_M file on
the same tasks: score, size, memory and speed. On the laptop's GPU, which predates Blackwell, NVFP4 runs through
general kernels; the gain to measure is accuracy at 4 bits.

## What we do

- Send to the intelligence part of Softanza's library: check that the engine reads NVFP4 tensors from a GGUF file,
  and measure a QAD NVFP4 release of a family the engine runs beside its Q4_K_M file, on the desk's own sets.
- Look again by 2027-03-01.

## Sources

- NVIDIA, [Qwen3.8-27B-NVFP4-QAD](https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4-QAD), model card, read on
  2026-12-02.
- NVIDIA, [How quantization-aware training enables low-precision accuracy recovery](https://developer.nvidia.com/blog/how-quantization-aware-training-enables-low-precision-accuracy-recovery/).
