# AMD's AsmEvo: an AI agent speeds up compiled GPU code by editing its machine instructions, and keeps an edit only when it behaves like the original on recorded inputs

```json
{
  "id": "2026-12-01-asmevo-gpu-assembly-agent",
  "date": "2026-12-01",
  "title": "AMD's AsmEvo: an AI agent speeds up compiled GPU code by editing its machine instructions, and keeps an edit only when it behaves like the original on recorded inputs",
  "kind": "paper",
  "summary": "AMD researchers published AsmEvo (arXiv 2608.20711, August 21, 2026). It takes a GPU routine that is already compiled, with no source code, turns its machine code back into editable assembly, lets an AI agent (Claude Opus 4.8) propose low-level edits, rebuilds the routine so it can replace the original without other changes, and accepts an edit only after it gives the same results as the original under identical launches. Results are compared exactly for integers and within a tolerance for decimal numbers, and guard zones around each buffer catch writes outside it. On AMD MI308X it sped up 29 of 30 benchmark routines (1.35 times on average, 3.88 at most); on MI300X production routines from AITer, vLLM and SGLang, 1.09 to 1.34 times. The authors state that this is equivalence on the inputs tested, not a proof, and that the rebuild works for one family of AMD GPUs. Each routine had 12 hours on four GPUs.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "AsmEvo's checks are the reusable part: compare every candidate with the original on recorded real inputs before timing it, exact for integers and within a stated tolerance for decimals, and surround each buffer with guard values that reveal a write outside it. A faster result that fails these checks is discarded.",
    "maintainer": "Softanza's engine has its own GPU routines, and agents help write and tune them. The paper gives a clear rule for accepting an agent's change to a GPU routine: it must match the previous version on recorded inputs, with guard zones around buffers, before its speed counts. Two actions go to Softanza's GPU work.",
    "learner": "A program can be made faster after it has been compiled, by changing its machine instructions. The danger is a change that looks faster because it quietly computes something else. AsmEvo keeps the original program as the judge: every change must give the same answers first."
  },
  "areas": ["softanza"],
  "domains": ["code", "devices"],
  "concerns": ["correctness", "speed"],
  "actions": [
    {"area": "stzlib.gpu", "do": "add guard zones with known values around every buffer in the GPU guards, and fail a run that changes one, so a write outside a buffer is caught even when the output looks right", "state": "done", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01", "done": "2026-12-01"}},
    {"area": "stzlib.gpu", "do": "accept an agent's change to a GPU routine only after it matches the previous version on recorded inputs (exact for integers, within a stated tolerance for decimals), measured before its speed is compared, and keep the record of each accepted change", "state": "done", "dates": {"proposed": "2026-12-01", "routed": "2026-12-01", "done": "2026-12-01"}},
    {"area": "stzlib.gpu", "do": "when a tuned GPU routine is chosen among many attempts, time the winner again with fresh measurements and announce only that second gain", "state": "routed", "dates": {"proposed": "2027-01-02", "routed": "2027-01-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "AsmEvo: Agentic Assembly-Level Optimization of AMD GPU Kernels with Functional Equivalence Verification", "url": "https://arxiv.org/abs/2608.20711", "by": "Ji Liu, Puyuan Yang, Emad Barsoum and others (AMD; Southern University of Science and Technology)", "read": "2026-12-01"}
  ],
  "updated": "2027-01-02",
  "review_by": "2027-03-01",
  "tags": ["gpu", "kernels", "assembly", "agents", "verification", "amd"]
}
```

## What happened

On August 21, 2026, researchers at AMD, with one author from the Southern University of Science and Technology in
Shenzhen, published AsmEvo. A post shared on LinkedIn in late November presented it widely; this entry follows the
paper.

A GPU kernel is a small routine that runs on the graphics card, such as a matrix product inside an AI model. Kernels
are usually written in a language such as CUDA, Triton or HIP and then compiled into machine code. Tools that use AI
to speed up kernels work on that source code. AsmEvo starts after compilation: it takes the compiled file alone,
because in many deployed systems the source is not available, and the compiled file is the only description of what
the routine must do.

How it works:

- It turns the compiled file back into assembly, the readable form of machine instructions, and checks that
  rebuilding it unchanged gives the same file.
- An AI agent (the paper names Claude Opus 4.8) finds the instructions where the routine spends its time and proposes
  edits there. It keeps a memory of failed attempts and combines edits that worked.
- Every candidate is rebuilt so that the way it is called stays exactly the same, and it can replace the original
  without any other change.
- **A candidate is accepted only after it behaves like the original.** Both run on the same inputs and the same launch
  settings: inputs generated from the routine's description, or a real launch captured from a running system with its
  memory. Whole numbers and other data must match exactly; decimal results must match within a tolerance. Each buffer
  is surrounded by guard zones holding known values, so a write outside the buffer is caught even when the output looks
  right. Only then is the candidate timed.

Results, on AMD's own GPUs:

| routines | GPU | improved | average speed-up | best speed-up |
|---|---|---|---|---|
| 30 benchmark routines (KernelBench) | MI308X | 29 | 1.35 times | 3.88 times |
| production routines from AITer | MI300X | all evaluated | 1.09 times | 1.31 times |
| production routines generated by vLLM and SGLang | MI300X | all evaluated | 1.18 times | 1.34 times |

The benchmark routines had already been improved by another AI agent, from source, before AsmEvo received them
compiled. Each routine had a budget of 12 hours on four GPUs.

The authors state the limits plainly: the equivalence is measured on the inputs and launch settings tested, and is not
a formal proof; new input shapes need new inputs or captures; and the rebuild works today for AMD's CDNA family of
GPUs. The LinkedIn post's "no human" and "zero broken outputs" go further than the paper, which describes engineers
choosing the routines and inputs, and an equivalence that holds on what was tested.

## Small gains after many attempts (added on 2027-01-02)

A new post presents the same paper under the words "CUDA is officially cooked". The work is the one of August 2026, and it
improves routines for AMD cards that already exist. Its eight production routines gained 31, 0.7, 2.5 and 4.9% for AITer, and 23, 2.5, 34 and
13% for vLLM and SGLang: **four of the eight are under 5%**.

Small gains need care, because each routine received about 138 attempts, and the authors say that the speed of their shared cards could not
be fixed. Radar simulated 138 rewrites that change nothing, judged by the acceptance rule given in the paper. The paper does not
say how many runs each timing uses, so two cases were tried, with a speed that varies by 2% from one run to the next:

| Each timing is the median of | Useless rewrites announce, on average | The same winner, timed again |
|---|---|---|
| 7 runs | a gain of 1.9% | 0% |
| 31 runs | a gain of 0.2% | 0% |

The best of many attempts is partly the luckiest one. The large gains, 1.3 or 3.88 times, are far above this effect. For the small
ones, the remedy costs a few seconds: **time the winner again, and announce the second figure**.

## Why it matters to Softanza

Softanza's engine has its own GPU routines, and AI agents help write and tune them. AsmEvo's lesson is the same one as
Anthropic's move of its API to a new language: an agent can produce a faster version quickly, and the work is in
checking that the faster version computes the same thing. AsmEvo adds two practical checks that apply directly to GPU
code:

- **Guard zones around buffers.** A GPU routine that writes one element past its buffer can still produce the right
  output in a test and corrupt memory in use. Known values around each buffer, checked after the run, catch it.
- **Correctness before speed.** A candidate is timed only after it matches the previous version on recorded inputs,
  exactly for integers and within a stated tolerance for decimals. A fast but wrong version never reaches a
  measurement.

## What we do

- Send to the GPU part of Softanza's library: guard zones in the GPU guards, and a rule that an agent's change to a
  GPU routine is accepted only after it matches the previous version on recorded inputs, before its speed counts.
- Both were answered the same day. The checker of Softanza already compared before it timed, on inputs that the candidate does not see;
  and the sorts, scans and sparse products of the engine received a guard zone after their output, which came back intact.
- RADAR-TIMEAGAIN-01 (2027-01-02), to the same desk: a winner chosen among many attempts is timed again before its gain is announced.
- Look again by 2027-03-01.

## Sources

- Ji Liu, Puyuan Yang, Emad Barsoum and others, [AsmEvo: Agentic Assembly-Level Optimization of AMD GPU Kernels with
  Functional Equivalence Verification](https://arxiv.org/abs/2608.20711), arXiv, August 21, 2026, read on 2026-12-01
  (the abstract, the method, the experimental setup and the section on scope and limitations). All figures are the
  authors' own.
