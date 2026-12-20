# NVIDIA NOCA keeps a computer-use agent within its task by five controls that run outside the model

```json
{
  "id": "2026-12-19-nvidia-noca-computer-use-controls",
  "date": "2026-12-19",
  "updated": "2026-12-20",
  "title": "NVIDIA NOCA keeps a computer-use agent within its task by five controls that run outside the model",
  "kind": "release",
  "summary": "NVIDIA Research published on 2026-12-18 how NOCA, NVIDIA-Labs Open Computer Agent (Apache 2.0), keeps an agent that operates a desktop, a browser and a terminal within the task it was given. The model only proposes; code outside it decides. Five controls do this: credentials stay on the host and never enter the agent's sandbox (OpenShell); each action carries the identity and version of the screen it was chosen from, and is refused if the screen changed; an action whose outcome is unknown after an interruption is resolved from a fresh look at the machine, never replayed; a person's approval is bound to the exact call and its arguments and is used once; and a task counts as done only when each requirement cites an observation recorded during the run. With these controls on, Claude Opus 5.5 reaches 88.1 per cent on OSWorld 1.0 and 76.4 per cent on WebArena-Verified, one attempt per task. The post states where the boundary ends: the agent holds the full rights of the account it acts through.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Treat an agent's action like a database write under optimistic concurrency: it names the version of the state it was chosen from, and it is refused when that state has moved. The same rule keeps an approval attached to what the person actually saw.",
    "maintainer": "Softanza's agents rehearse in a workbench and a deterministic actor commits the update plan under scope, capability and governance. NOCA shows three checks that commit step takes next: each operation names the version of the file it was rehearsed against, an approval is bound to the exact plan and used once, and an interrupted commit is resolved from the real files, never replayed."
  },
  "areas": ["softanza", "harobanda"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "make the update plan's commit observation-bound: each operation records a digest of the real file (or its absence) as the rehearsal read it, and the committing actor refuses an operation whose file changed since, sending the agent back to look again", "state": "routed", "dates": { "proposed": "2026-12-19", "routed": "2026-12-19" } },
    { "area": "stzlib.intelligence", "do": "record each operation of a commit before it runs; after an interruption, mark the ones with no recorded end as uncertain and resolve each from the real files, or ask a person, and never run it a second time", "state": "routed", "dates": { "proposed": "2026-12-19", "routed": "2026-12-19" } },
    { "area": "stzlib.security", "do": "bind a person's approval to a digest of the exact plan it covers (operations, arguments and the file digests they were chosen from), allow it once, and drop it when the plan or a file it names changes", "state": "routed", "dates": { "proposed": "2026-12-19", "routed": "2026-12-19" } },
    { "area": "stzlib.testoor", "do": "accept an agent's claim that a task is done only when each requirement of the task cites a record written during the run (a ledger row, a file digest, a command's output), and report a requirement with no citation as open", "state": "routed", "dates": { "proposed": "2026-12-19", "routed": "2026-12-19" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Five Controls That Help Keep Computer-Use Agents Within Scope", "url": "https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope", "by": "NVIDIA Research (Joe Li, Abhishek Pillai, Samir Kumar Nayak, Yuan Chen, Samyak Shrimali)", "read": "2026-12-19" },
    { "title": "NVIDIA/NOCA", "url": "https://github.com/NVIDIA/NOCA", "by": "NVIDIA", "read": "2026-12-19" },
    { "title": "NOCA CLI guide (docs/cli/README.md)", "url": "https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md", "by": "NVIDIA", "read": "2026-12-20" }
  ],
  "review_by": "2027-02-19",
  "tags": ["nvidia", "noca", "openshell", "agents", "computer-use", "approvals", "sandbox"]
}
```

## What happened

On 2026-12-18 NVIDIA Research published a post on NOCA, NVIDIA-Labs Open Computer Agent. NOCA is an open-source
research framework (Apache 2.0) for computer-use agents: agents that operate a machine as a person does, through the
desktop, the browser and the terminal. Such an agent can use almost any program, and it also acts with the user's
rights while it reads pages, documents and emails that may carry hostile instructions.

NOCA's premise is that the model proposes and code outside the model decides. It splits a deployment into four
parts:

- **OpenShell**, NVIDIA's sandbox, isolates the agent: its files, network and processes follow a policy.
- **Host services** hold every credential: a model router, a tool relay and a file-transfer broker check each request
  and add a credential only when it is needed. The agent never holds one.
- **Controllers** on the target machine run desktop, browser and terminal actions, each checked against the machine's
  current state.
- **The task runtime** checks every proposal, records every action and decides when a task is complete.

The five controls:

1. **Separation of authority.** NOCA is designed for the worst case, an agent fully taken over. Host credentials never
   enter the sandbox; relayed calls and their approvals are signed and bound to their arguments; a sandbox reaches only
   its own target, and its network reaches only a declared list of addresses.
2. **Observation-bound actions.** Each look at the screen has an identity and a version, and each action carries them.
   Before running it, the controller checks that the screen is unchanged, and checks focus, position and whether a
   window covers the target. If anything moved, the action is refused and the agent looks again. This is the method
   databases call optimistic concurrency control.
3. **Reconciliation instead of replay.** Each step is recorded before it is sent. After an interruption, a step whose
   outcome is unknown is resolved from a fresh look at the machine, or by a person, and never run again.
4. **Exact-call approvals.** An approval covers one call with its arguments, and for a desktop action the screen it was
   chosen from. Approvals are used once and are dropped when the machine changes before the task resumes.
5. **Evidence-gated completion.** A planner turns the request into typed requirements. A task succeeds only when every
   requirement cites an observation recorded during the run and no action has an unknown outcome.

The post states where these controls end. The agent acts through a user account and holds all its rights, so an
operator gives that account only what the workflow needs. The controls 3 to 5 come with NOCA's own runtime; another
agent driving the same controllers gets controls 1 and 2.

With the controls on, one attempt per task, graded by each benchmark's own evaluator: Claude Opus 5.5 reaches 88.1 per
cent on OSWorld 1.0 (360 tasks), 44.4 per cent on OSWorld 2.1 and 76.4 per cent on WebArena-Verified. The white paper
gives the configuration of each run.

## How it runs

NOCA's first release, v0.0.1, is dated 2026-12-16. Its README and command-line guide describe how it is set up:

- The operator runs a command-line tool, published for Linux and macOS on Intel and Arm processors.
- The target machine is a virtual machine the tool creates (Ubuntu 24.04 under Multipass) or a machine the operator
  provides over SSH. The desktop, browser and terminal services install on Windows, Linux and macOS targets.
- The agent is a Python package built on Pydantic AI. A planner proposes steps, executors act through the three
  services, and an assessor judges the result against the task's requirements.
- Planning and execution can each use a different model behind any OpenAI-compatible endpoint; no model weights are
  included. A router outside the sandbox holds the providers' keys.
- OpenAI's Codex can drive the same services through a harness in the repository, and a Lite mode sends requests to
  the services with no model at all. Both get the sandbox and the services' own checks (controls 1 and 2).

## Why it matters to Softanza

Softanza already holds the first control. Its agents run under rules written in code that name the functions and the
posture each may use; the operating-system boundary built in November 2026 confines a child process on Windows; and
the engine attaches a secret only to an approved request, so the agent never holds it. Both followed the Radar entry
on OpenShell of 2026-11-11.

Softanza's agents also rehearse before they act: file changes land in a workbench, a copy of the files kept in
memory, and a deterministic actor commits the resulting update plan under scope, capability and governance. That is
NOCA's split between a model that proposes and code that decides. NOCA shows three checks for the commit step:

- An operation names the version of the file it was rehearsed against, and the commit refuses it when the file has
  changed since. This closes the gap between rehearsal and commit, the same race NOCA closes on a screen.
- A commit interrupted halfway is resolved from the real files, and an operation is never run twice.
- A person's approval covers the exact plan they read, once.

The fifth control, a claim of "done" that cites its evidence, is Testoor's ground: Testoor already ranks evidence,
and a citation per requirement makes an agent's own report checkable the same way.

## What we do

- Propose to the intelligence desk, which builds Softanza's agents, an observation-bound commit for the update plan
  and a commit that records each operation before it runs and resolves an interrupted one from the real files.
- Propose to the security desk approvals bound to a digest of the exact plan, used once.
- Propose to Testoor a check that an agent's "done" cites a record written during the run for each requirement.
- Look again by 2027-02-19, with the white paper's per-entry-point table.

## Sources

- NVIDIA Research, [Five Controls That Help Keep Computer-Use Agents Within Scope](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope),
  2026-12-18, read 2026-12-19.
- NVIDIA, [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) (Apache 2.0, main at ccf20b80fa86), read 2026-12-19, and its
  [command-line guide](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md), read 2026-12-20.

## Corrections

- 2026-12-20: a section "How it runs" adds the platforms, the agent's roles, the model endpoints and the Codex
  harness, from the repository; the five controls and the proposals are unchanged.
