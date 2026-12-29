# vHarness proves the small core of a coding agent, so a cancelled action stays cancelled

```json
{
  "id": "2026-12-27-vharness-verified-agent-core",
  "date": "2026-12-27",
  "updated": "2026-12-29",
  "title": "vHarness proves the small core of a coding agent, so a cancelled action stays cancelled",
  "kind": "paper",
  "summary": "Researchers studied 1,093 repairs in the core of two open coding agents, Pi and DeepSeek Harness. Most concerned three faults: a result attached to the wrong request, an action that runs after the user cancelled it, and a plug-in removed while still in use. They moved the decisions into a small core written in Rust and proved with Verus. The core prevents 440 of 846 past faults and adds about one millisecond to a turn. The authors plan to release the code when the paper is published.",
  "stance": "learn",
  "relevance": "high",
  "level": "info",
  "audiences": [
    "maintainer",
    "developer",
    "learner"
  ],
  "notice": {
    "maintainer": "Give every action a number for the turn that approved it. When the turn is cancelled, the number changes, and a late answer is ignored.",
    "developer": "Test what your agent does when you press cancel while a tool is running, then ask it something else.",
    "learner": "Proving a whole program is hard. Proving the small part that takes the decisions is possible."
  },
  "areas": [
    "stzlib.agentic",
    "stzlib.testoor",
    "haro"
  ],
  "domains": [
    "agents",
    "code"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.testoor",
      "do": "plant three cases on Softanza's agents: a tool's answer that arrives after a cancel, an approval used after its turn was cancelled, and a skill replaced while it runs",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    },
    {
      "area": "stzlib.agentic",
      "do": "weigh an approval that serves once, for the exact arguments approved, and that a cancel makes void",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-27", "routed": "2026-12-29"
      }
    }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture",
      "url": "https://arxiv.org/abs/2612.20556",
      "by": "the authors, arXiv",
      "read": "2026-12-27"
    }
  ],
  "review_by": "2027-06-27",
  "tags": [
    "verus",
    "rust",
    "agents",
    "formal-verification",
    "cancellation"
  ]
}
```

## What happened

A coding agent spends almost all its time waiting: for the model, for a command, for a plug-in. While it waits, the user may
press cancel or type a new request. The authors measured two open agents, Pi and DeepSeek Harness, and found that this is where
their cores break. Of 1,093 repairs, 88.8% belong to three kinds:

1. **a result in the wrong place**: a tool's answer is attached to another request, or lost;
2. **an action after the cancel**: the user withdraws permission, and the command runs all the same;
3. **a plug-in removed too early**, while another part still waits for it.

Their answer borrows from operating systems. A small core holds the decisions, and everything else asks it. An approval is good
for one use, for the exact arguments that were approved. Each turn has a number; a cancel raises the number, and an answer that
carries the old number does nothing.

The core is 14,320 lines of Rust. Verus, the tool Radar presented on December 22, proves it against its written promises, with
21,875 lines of proof. The two agents then pass all their 17,719 existing tests, and the 63 failure scenarios of the
evaluation are all stopped.

**What the proof covers.** The core prevents 440 of the 846 past faults that touched the agents' state, or 52%. The others lie
outside it, for example in old file formats and in the programs the agent starts. The connecting code is checked by simpler
means. The figures are the authors' own.

## Why it matters to Softanza

Softanza's agents rehearse a change first, and a governed step commits it. The library's update plan already refuses to act on
a file that changed since it was read, and takes up an interrupted plan without doing a step twice. The three faults above are
the neighbouring cases, and each makes a short test.

It is also a second example for the two desks that follow proofs: Softanza's engine is moving to Rust, and Haro is designing
its own. Both can take the method of choosing a small part that decides, and proving that part.

## What we do

- Propose three planted cases to Testoor, and an approval that serves once to the agent layer.
- Look for the code by 2027-06-27.

## Sources

- the authors, arXiv, [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://arxiv.org/abs/2612.20556), read 2026-12-27.
