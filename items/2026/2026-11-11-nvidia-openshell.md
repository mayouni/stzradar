# NVIDIA OpenShell controls an AI agent from outside the program the agent runs in; Softanza adds that boundary to the rules its own code already sets for agents

```json
{
  "id": "2026-11-11-nvidia-openshell",
  "date": "2026-11-11",
  "updated": "2026-11-30",
  "title": "NVIDIA OpenShell controls an AI agent from outside the program the agent runs in; Softanza adds that boundary to the rules its own code already sets for agents",
  "kind": "release",
  "summary": "NVIDIA OpenShell is open-source software (Apache 2.0 licence) that runs and controls AI agents, programs in which a model acts through tools. It is at v0.1.8 on November 10, 2026, and is moving to the CNCF, the Cloud Native Computing Foundation, which hosts open-source projects. Each agent runs in a sandbox, an isolated environment whose files, system calls (requests to the operating system) and network are limited by the kernel, the core of the operating system. A supervisor outside the agent checks every outgoing request against a policy that refuses everything it does not allow, and adds real credentials (passwords and keys) only to requests bound for approved addresses. A prover uses formal logic to show what new access a policy change would grant before it is applied. It runs on Linux, on macOS with Apple Silicon, and on Windows through WSL 2 (which runs Linux inside Windows) or Microsoft MXC.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "An agent that never holds a real credential, a password or a key, cannot leak it: OpenShell adds the secret only to a request bound for an approved address, outside the agent's reach.",
    "maintainer": "Softanza's code already decides which functions an agent may call and under which posture, the level of trust a function runs with. It adds the boundary OpenShell shows, rules enforced outside the agent's process, for secrets first and for code written by a model next."
  },
  "areas": ["softanza", "aicha", "harobanda"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    { "area": "stzlib.security", "do": "hold credentials on behalf of agents: an agent's outgoing call names a secret kept in stzSecretStore, Softanza's store of secrets, and the engine attaches its value only to a request bound for an address the agent's rules (its governance) approve, so neither the agent's code nor the model ever holds the value", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-12" } },
    { "area": "stzlib.security", "do": "run model-written code and an agent's child processes inside an operating-system boundary outside the agent's process, refusing all file and network access that is not allowed (on Windows a job object or AppContainer, on Linux namespaces with seccomp or Landlock, the means each system offers to confine a program), and measure what each platform enforces by itself", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-12" } },
    { "area": "stzlib.intelligence", "do": "show, before a change to an agent's rules is accepted, the access it adds: the functions, postures, addresses and secrets an agent could reach after the change and not before, computed from the rules themselves", "state": "routed", "dates": { "proposed": "2026-11-11", "routed": "2026-11-12" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "NVIDIA OpenShell", "url": "https://build.nvidia.com/openshell", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "NVIDIA/OpenShell (README)", "url": "https://github.com/NVIDIA/OpenShell", "by": "NVIDIA", "read": "2026-11-11" },
    { "title": "OpenShell v0.1.8 release notes", "url": "https://github.com/NVIDIA/OpenShell/releases/tag/v0.1.8", "by": "NVIDIA", "read": "2026-11-11" }
  ],
  "review_by": "2027-01-11",
  "tags": ["nvidia", "openshell", "agents", "sandbox", "credentials", "policy"]
}
```

## What happened

NVIDIA presents OpenShell as an open, secure runtime, software that runs and controls autonomous AI agents. It is the
runtime part of NVIDIA's Open Agent Safety Platform. The project is open source under Apache 2.0; its latest release
is v0.1.8, dated November 10, 2026. The repository says OpenShell has joined the CNCF, the Cloud Native Computing
Foundation, which hosts open-source projects, and is moving its development there. It runs on Linux, on macOS with
Apple Silicon, and on Windows through WSL 2, which runs Linux inside Windows (experimental), or natively through
Microsoft MXC.

It has four parts:

- **Sandboxes** run each agent in an isolated environment. Controls in the kernel, the core of the operating system,
  limit the files it can reach and the system calls (requests to the operating system) it can make. Those controls
  stay in place when the agent runs code it generated or starts child processes.
- A **supervisor** outside the agent checks every outgoing request against the policy, the written rules of what is
  allowed. For HTTP, GraphQL and MCP traffic (MCP is a standard protocol through which an agent calls tools), it can
  allow a read and refuse a write through the same interface. It keeps real credentials outside the agent's
  environment and adds them only after the request passes.
- A **gateway** manages the start, the end and the policies of many sandboxes.
- A **policy prover** uses formal logic, reasoning that covers every possible case, to check whether the permissions a
  policy grants stay within a boundary, or to name a concrete action that goes beyond it. A change that grants new
  access then waits for a person to review it.

Access is refused unless a rule allows it, and is granted for each declared task. The rules are enforced where the
model's output cannot influence them.

## Why it matters to Softanza

Softanza controls its agents with rules written in its own code. An agent file is treated as data.
Softanza's code names the functions an agent may call and the most trusted posture each may run under: trusted,
external or sandboxed. A file asking for more is refused when it is loaded. Each action records whether it can be
undone. An agent first rehearses in a virtual workbench, a simulated copy of its environment, and only the step that
commits an action changes real files or systems. Since 2026-11-08 every Softanza project also follows a rule that a
secret is named, never typed: a command refers to where a secret is kept, never to its value.

OpenShell adds a lower layer: the same rules enforced outside the agent's own process, by the operating system. That
matters in three places. A secret an agent holds can be written into a log, a prompt or a reply; a secret the engine
attaches at the last step never reaches the agent at all. Code a model writes, and any process it starts, is safest
behind a boundary the code cannot reach. And a change of rules is easiest to review when it is shown as the access it
adds. The first two belong to the engine, the part of Softanza that does most of its work; the third follows from
rules that are already data.

## What we do

- Propose to the security part of Softanza's library two pieces of work: the engine holding credentials on behalf of
  agents, and an operating-system boundary for code written by a model and for child processes.
- Propose to the intelligence part of the library, the part that runs AI models, a view of the access a change to an
  agent's rules adds, before it is accepted.
- Look again by 2027-01-11.

## Sources

- NVIDIA, [OpenShell](https://build.nvidia.com/openshell), read 2026-11-11.
- NVIDIA, [NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell) and its
  [v0.1.8 release notes](https://github.com/NVIDIA/OpenShell/releases/tag/v0.1.8), read 2026-11-11.

## Corrections

- 2026-11-12: the proposals are sent to the parts of Softanza that build them; the facts are unchanged.
