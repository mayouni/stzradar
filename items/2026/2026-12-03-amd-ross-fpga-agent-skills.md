# AMD Ross: fifty agent skills for FPGA and SoC design, with a documentation search that runs air-gapped

```json
{
  "id": "2026-12-03-amd-ross-fpga-agent-skills",
  "date": "2026-12-03",
  "title": "AMD Ross: fifty agent skills for FPGA and SoC design, with a documentation search that runs air-gapped",
  "kind": "release",
  "summary": "AMD published the Ross agentic AI assistant under the MIT licence: about fifty agent skills, in the open Agent Skills format, for designing AMD FPGAs and adaptive SoCs from Claude Code, Codex, Cursor or GitHub Copilot. The skills lint and simulate hardware descriptions (RTL), check timing, configure IP blocks, turn MATLAB or C++ into hardware through high-level synthesis and optimise it against stated performance and resource targets, debug live boards through their logic analysers, and compile and quantise ONNX models for AMD's neural processors. Orchestrator skills call helper skills and worker subagents, most skills come with a worked example, and an MCP server lets the agent drive the Vivado tool itself. Documentation search runs as a hosted service or as a fully air-gapped local retrieval base, with either a cloud model or a local one answering.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Ross is the fifth project this week to give coding agents skills for its technology, and it adds three forms: orchestrator skills that call helper skills, a worked example beside each skill, and a documentation search that runs with no network. Softanza's engine already runs a sentence-embedding model and a reranker locally, the two parts such a search needs. Ross also shows agents doing FPGA work, the step below Harobanda that Softanza's hardware study looks at.",
    "learner": "An FPGA is a chip whose circuits are configured after manufacture, so a design can be tried in hardware without making a new chip. High-level synthesis turns a program written in C++ into such a circuit description."
  },
  "areas": ["softanza"],
  "domains": ["agents", "devices", "code"],
  "concerns": ["sovereignty", "clarity"],
  "actions": [
    {"area": "stzlib", "do": "the documentation desk, with RADAR-MSSKILLS-01: take Ross's three forms for Softanza's skills (an orchestrator skill calling helper skills, a worked example beside each skill, and a local documentation search that runs with no network, built on the engine's own embedding model and reranker)", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "softanza", "do": "Compass, for the hardware study: weigh AMD's FPGA flow and Ross's skills as the way agents would carry Softanza's work below Harobanda, to a processor core such as OpenHW's CVA6 tried on an FPGA", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "AMD Ross agentic AI assistant", "url": "https://github.com/Xilinx/ross-ai-assistant", "by": "AMD", "read": "2026-12-03"},
    {"title": "AMD Embedded, locally deployable RAG database", "url": "https://github.com/Xilinx/ross-ai-assistant/blob/main/docs/local-kb/README.md", "by": "AMD", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["agent-skills", "fpga", "hardware-design", "amd", "mcp", "air-gapped", "rag"]
}
```

## What happened

AMD published the **Ross agentic AI assistant**, MIT-licensed, for designing its FPGAs and adaptive SoCs with a coding
agent. An FPGA is a chip whose circuits are configured after it is made; an adaptive SoC adds processors and AI
engines on the same chip. Ross is about fifty skills in the open Agent Skills format, usable from Claude Code, Codex,
Cursor and GitHub Copilot, installed one by one or as a single plugin.

| group | what the skills do |
|---|---|
| Vivado | lint and simulate hardware descriptions (RTL), run timing checks, configure an IP block from a sentence, keep a project under version control |
| Vitis HLS | turn MATLAB or C++ into a hardware design by high-level synthesis, split it into stages, and optimise it against stated performance and resource targets |
| Vitis | build an embedded platform, an application and a boot image |
| hardware debug | trigger and capture a live board's logic analyser, read and drive its probes |
| Vitis AI | quantise ONNX models and compile them for AMD's neural processors, with custom operators |

**How it is built.** The main skills are orchestrators: they call helper skills (dataflow checks, burst inference,
report extraction) and worker subagents as needed. Most skills come with a worked example. An MCP server, a standard
way for an agent to call a tool, runs Vivado's own commands, so the agent works on the real design.

**Documentation, on or off the network.** A documentation search covers AMD's user guides, tools and answer records,
as a hosted service or as a fully air-gapped retrieval base that makes no outbound call, answered by a cloud model or
by a local model on the machine.

## Why it matters to Softanza

**Skills, the fifth time this week.** Laravel Rust, Declare, cuGeo and Microsoft each shipped skills for their
technology; Ross adds three forms Softanza's own skills can take:

| Ross | for Softanza's skills |
|---|---|
| orchestrator skills that call helper skills | one entry skill per task, calling narrow skills for each step |
| a worked example beside each skill | a runnable example for each skill, checked like Softanza's narrated tests |
| a documentation search with no network | Softanza's engine already runs a sentence-embedding model and a reranker locally, the two parts a local search needs |

**Agents below the operating system.** Softanza's hardware study looks at going below Harobanda, the declared machine,
to the processor itself, such as OpenHW's CVA6 RISC-V core, which is tried on FPGAs. Ross shows coding agents doing
that FPGA work: linting, simulating, checking timing and debugging a live board.

## What we do

- Send to Softanza's documentation desk: take Ross's three forms for Softanza's skills, the local documentation search
  built on the engine's own models.
- Send to Compass, for the hardware study: weigh AMD's FPGA flow and Ross's skills as the agents' path below
  Harobanda.
- Look again by 2027-03-01.

## Sources

- AMD, [Ross agentic AI assistant](https://github.com/Xilinx/ross-ai-assistant), README and skill list, read on
  2026-12-03.
- AMD, [locally deployable RAG database](https://github.com/Xilinx/ross-ai-assistant/blob/main/docs/local-kb/README.md).
