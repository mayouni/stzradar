# An agent replaces a compiler's lowering for one network: 6.8 times faster, held honest by frozen reference outputs

```json
{
  "id": "2026-12-15-agent-written-compiler-backend",
  "date": "2026-12-15",
  "title": "An agent replaces a compiler's lowering for one network: 6.8 times faster, held honest by frozen reference outputs",
  "kind": "practice",
  "summary": "On 2026-12-12 Eugene Ostroukhov described an agent (Claude Fable 5.2, with three Opus 5.5 reviewers) writing, in 61 minutes, a 614-line generator that turns one game network, 4,594 lines of MLIR's tensor dialect TOSA, directly into 8,339 lines of LLVM code, replacing the MLIR lowering passes. On an Apple M4 one forward pass takes 1.13 ms against 7.66 ms for the hand-written backend, in 22 KiB of machine code against 1,328 KiB. Correctness rests on 10,000 positions compared with frozen outputs of three other implementations. When the agent planted 13 broken versions of its own checker, 2 passed; fixing that exposed a rounding error in its own interpreter.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "Softanza's engine and GPU desks write kernels by hand and check them against references. An agent can write a kernel for one fixed network when frozen reference outputs, a test set widened before any timing, and broken versions of the checker itself keep it honest."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "code",
    "devices"
  ],
  "concerns": [
    "correctness",
    "speed"
  ],
  "actions": [
    {
      "area": "stzlib.testoor",
      "do": "add the post's check of the checker to Testoor's gate: plant broken versions of a comparison or pattern check and count those that pass, as the agent did (2 of 13 passed); and widen a test set that passes at once before any timing is taken",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    },
    {
      "area": "stzlib.gpu",
      "do": "study generating one kernel for one fixed small network with an agent, checked against the engine's frozen reference outputs on a wide test set, and compare its speed and size with the hand-written path",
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
      "title": "Vibe-Compiling: Replacing the Compiler With an LLM",
      "url": "https://uchenml.tech/vibe-lowering-mlir/",
      "by": "Ostroukhov",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "compilers",
    "mlir",
    "llvm",
    "agents",
    "differential-testing",
    "mutation-testing"
  ]
}
```

## What happened

On 2026-12-12 Eugene Ostroukhov, who builds the UchenML library, let an agent replace part of a compiler. A compiler
turns a program into machine code in steps; MLIR is a framework for those steps, and "lowering" is the step that
turns a high-level description into a lower one. Here the program was a small network that plays a board game,
2.76 million parameters, described in 4,594 lines of TOSA, MLIR's language for tensor operations.

- The agent, Claude Fable 5.2 with three reviewers on Claude Opus 5.5, wrote in 61 minutes a generator of 614 lines of
  Python that turns that description straight into 8,339 lines of LLVM code, skipping MLIR's lowering passes and
  LLVM's own optimizer.
- It targets the matrix unit of the Apple M4 (SME2) and two builds of WebAssembly.

| measured by the author | the agent's code | the hand-written backend |
|---|---|---|
| one forward pass, Apple M4, one thread | 1.13 ms | 7.66 ms (PyTorch 1.54 ms) |
| machine code for the whole network | 22 KiB | 1,328 KiB through MLIR's own passes |
| WebAssembly with fused multiply-add | 7.8 ms | 13.1 to 13.9 ms |

**What kept it honest:**

- 10,000 positions from 1,000 games, compared with frozen outputs of three other implementations: the same best move,
  value sign and score bucket on all of them.
- A first test that passed too easily was widened from 64 to 200 positions before any timing.
- The agent planted 13 broken versions of its own pattern checker and 2 passed; repairing the checker exposed a
  rounding error in the agent's own interpreter.
- A run in 64-bit arithmetic showed the new code about 2.2 times closer to the exact values than the hand-written one.

The author bounds it himself: one fixed network, rebuilt when its shape changes, with no choice by processor.

## Why it matters to Softanza

Softanza's engine and GPU desks write kernels by hand and check them against references. The post shows an agent
writing one, under the same discipline Radar read on 2026-12-10 in a study of gates that check less: a check is
judged by the broken cases that pass it.

## What we do

- Send to Testoor: plant broken versions of a checker and count those that pass; widen a test set that passes at once.
- Send to the GPU desk: study an agent-written kernel for one fixed small network, checked against frozen outputs.
- Look again by 2027-03-15.

## Sources

- Ostroukhov, [Vibe-Compiling: Replacing the Compiler With an LLM](https://uchenml.tech/vibe-lowering-mlir/),
  2026-12-12.
