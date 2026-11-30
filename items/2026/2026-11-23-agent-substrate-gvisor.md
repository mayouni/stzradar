# Google gives Agent Substrate 1.0 and gVisor to the CNCF, a foundation for open-source software: an agent holds no secret key, and a gateway outside the agent's sandbox adds the key; Softanza checks its own credential broker against that rule

```json
{
  "id": "2026-11-23-agent-substrate-gvisor",
  "date": "2026-11-23",
  "updated": "2026-11-30",
  "title": "Google gives Agent Substrate 1.0 and gVisor to the CNCF, a foundation for open-source software: an agent holds no secret key, and a gateway outside the agent's sandbox adds the key; Softanza checks its own credential broker against that rule",
  "kind": "release",
  "summary": "On November 5, 2026 Google Cloud announced that it gives two projects to the Cloud Native Computing Foundation (CNCF), a foundation that holds open-source software for cloud computing. Agent Substrate, at version 1.0 under the open Apache-2.0 licence, runs AI agents. gVisor is a sandbox: it confines a program to the files, memory and network it was given. Each agent session, called an actor, runs in its own gVisor sandbox or its own small virtual machine (a Cloud Hypervisor microVM) on Kubernetes, a system that runs programs across many computers. Plain Linux containers, a lighter way of separating programs, are refused. The network is closed unless a rule opens it. An actor holds no API key or cloud token (the secrets that let a program use a service): a gateway outside the sandbox adds the secret to each outgoing request that a rule approved. An idle actor is saved and its place is freed; the project reports that an actor resumes, starting again where it stopped, in under 500 ms, and that more than 500 actors can be woken per second. The figures are the project's own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A secret is safest outside the program that could be tricked into giving it away. An agent that never holds its key cannot leak it: a gateway, which the agent cannot change, adds the key only to the requests a rule approved.",
    "maintainer": "Softanza's credential broker, the part that gives an agent a secret by its name, works inside the agent's own process. Agent Substrate puts the secret one step further out, on the outgoing request. Softanza also has a boundary outside the agent's process, and that boundary is the place to state which protection each side gives."
  },
  "areas": ["security", "agents", "harobanda"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "write in the threat model (the list of attacks a design must resist) which protections of the credential broker still hold when the agent's own process is hostile, and measure one approved outgoing call whose secret is added by a separate process, so that the agent's memory never holds the secret", "state": "routed", "dates": {"proposed": "2026-11-23", "routed": "2026-11-23"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Sandboxing untrusted AI agents at scale", "url": "https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html", "by": "Mofi Rahman, Brandon Royal (Google Cloud)", "read": "2026-11-23"},
    {"title": "Agent Substrate (repository)", "url": "https://github.com/agent-substrate/substrate", "by": "Agent Substrate project", "read": "2026-11-23"}
  ],
  "review_by": "2027-02-23",
  "tags": ["google", "gvisor", "sandbox", "agents", "credentials", "kubernetes", "cncf"]
}
```

## What happened

Google Cloud announced on November 5, 2026 that it gives Agent Substrate and gVisor to the Cloud Native Computing
Foundation (CNCF), a foundation that holds open-source software for cloud computing.

Agent Substrate is the name of Google's system for running AI agents, programs that use a language model to take
actions on a computer. It is at version 1.0, under the Apache-2.0 licence, which lets anyone use and change it. It
runs on Kubernetes, a system that spreads programs over many computers. Each agent session is called an actor. An
actor has its own files, settings, memory and network rules.

Each actor runs in one of two kinds of sandbox, a closed space where a program can reach only what it was given:

- a gVisor sandbox. When a program asks the operating system for something (to open a file, to send data), gVisor
  answers in place of the operating system, so the program never talks to it directly;
- a Cloud Hypervisor microVM, a small virtual machine: a whole computer imitated in software.

The project refuses plain containers, a lighter way of separating programs that shares more of the operating system.

Three rules of its design stand out:

- **An actor holds no secret.** A service on the internet often asks for an API key or a token, a secret that
  proves who is asking. In Agent Substrate the actor never holds it. A gateway outside the sandbox adds the key to each
  outgoing request that the policy, the written rules, approved. Each actor also carries a short-lived certificate,
  a signed file that proves which actor it is.
- **The network is closed unless a rule opens it.** An actor has its own private network, one way in through a router,
  and no path to another actor or to the control plane, the part that manages all the actors.
- **An idle actor is saved and its place freed.** Its memory and files are saved as a snapshot, a copy it can resume
  from, starting again where it stopped. The project reports a resume in under 500 ms, more than 500 actors woken per
  second, and ten times as many actors per machine as standard containers. The conditions of these figures are the project's to state.

The repository describes the project as young, with a promise of stable interfaces from version 1.0.

## Why it matters to Softanza

Softanza controls an agent with rules decided in code, and keeps each secret under a name, so that a program asks for
the secret by name and never writes it. It also has a boundary outside the agent's process that controls files,
commands and the network. Agent Substrate gives a clear rule for one question on that boundary: where a secret is
added to a request.

There are two places. Inside the agent's process, Softanza's credential broker protects the secret from the agent's
code that runs after the broker. Outside the process, on the outgoing request, the secret is out of reach of
everything the agent runs. Softanza already has parts on both sides, and the rule says which protection each side can
give.

## What we do

- Route to Softanza's security work a written statement of which protections of the credential broker hold when the
  agent's process is hostile, and one measured call whose secret is added outside that process.
- Look again by 2027-02-23.

## Sources

- Mofi Rahman and Brandon Royal, Google Cloud,
  [Sandboxing untrusted AI agents at scale](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html),
  November 5, 2026, and the project's [repository](https://github.com/agent-substrate/substrate), read 2026-11-23.
  Figures are the project's own.
