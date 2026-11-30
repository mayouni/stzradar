# SPILLWAY: an agent may act only on targets that came from a trusted, typed field

```json
{
  "id": "2026-11-08-spillway-target-admission",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "SPILLWAY: an agent may act only on targets that came from a trusted, typed field",
  "kind": "paper",
  "summary": "Prompt injection is an attack that hides instructions in text an AI agent reads, such as an email, so that the agent obeys them. A paper submitted on November 4, 2026 proposes a defence for agents that use tools, and the defence does not rely on a model. A call that changes something (sending, paying, deleting) is allowed only if every target it names that is not in the user's request was returned by a tool that only reads, in a field whose type marks it as an identity, such as an email address or a channel. A sanitizer written as fixed rules removes text that looks like instructions, and a model run on the user's own machine reviews only the calls the rule refused. The authors report no successful attack within the scope of the defence across twelve test settings.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A strong defence against prompt injection is a plain rule rather than a smarter model: let an agent send or pay only to a target that came from the user or from a trusted, typed field.",
    "maintainer": "Compare the rules Softanza uses to govern its agents' tools with SPILLWAY's admission rule: where the target of an action comes from matters as much as which tool is allowed."
  },
  "areas": ["stzlib.intelligence", "stzlib.security"],
  "domains": ["agents", "security"],
  "concerns": ["trust", "correctness"],
  "actions": [
    { "area": "stzlib.security", "do": "study whether the rules that govern Softanza's agents can check where the target of an action came from, and not only the tool's name, and report what it would take", "state": "done", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08", "done": "2026-11-17" } }
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    { "title": "SPILLWAY: Separating Target Admission from Sanitization to Defend Tool-Using Agents against Prompt Injection", "url": "https://arxiv.org/abs/2611.07222", "by": "Woosang Lim et al.", "read": "2026-11-08" },
    { "title": "SPILLWAY, full text (HTML)", "url": "https://arxiv.org/html/2611.07222v1", "by": "Woosang Lim et al.", "read": "2026-11-08" }
  ],
  "review_by": "2027-05-08",
  "tags": ["prompt-injection", "agents", "governance", "paper"]
}
```

## What happened

An AI agent is a program in which a model acts through tools: it reads mail, searches, sends messages, makes
payments. A tool call with side effects is one that changes something in the world, such as sending or paying; its
target is who or what receives the action, such as a recipient or a payee. Prompt injection hides instructions in
text the agent reads, so that the agent follows them instead of the user.

The paper separates two questions that defences usually mix: **may this target receive an action**, and **is this
text trying to give the agent instructions**. The first is answered by a fixed rule with no model in it, so it gives
the same answer every time. A tool call with side effects is admitted when each target value it uses either appears
in the user's task, or was returned by a read-only tool (one that only reads and changes nothing) in a typed identity
field: an email address, a URI (a web address), an identifier, a host name, or a field whose role is recipient,
sender, participant or channel. The value must also not appear in untrusted free text. The bodies, subjects and
descriptions of messages never count. The second question is handled by a sanitizer, a cleaning step written as
fixed rules. It replaces forged chat turns (text made to look like a turn of the conversation) and instruction-like
text with placeholders, and keeps what it removed as evidence. A model run on the user's own machine reviews only the
calls the rule refused, and when it cannot decide, the call is refused.

The authors test the defence on AgentDojo, a public set of tasks and attacks for agents, with three models, two of
them open-weight (their trained files are published) and run on the authors' machines, across four groups of tasks.
They also test it against stronger attackers, including one trained by reinforcement learning, a method in which a
model learns by trial and reward. They report no successful attack within the defence's scope on any of the twelve
settings, a mean success of 0.007 within scope under the trained attacker, and usefulness on harmless tasks close to
that of an agent with no defence. All are the authors' reported results. Their code and the results of each setting
are published.

The paper states clearly what its guarantee covers: where an action goes, and not what it carries. It leaves outside
its scope content sent to a legitimate target, an injection that steers an action toward a contact that already
exists, and an attacker able to write into a trusted typed field; and the list of roles must be written once for each
setting. We read the abstract, the introduction, the threat model (the paper's description of what an attacker can
do) and the design in full. Parts of the results and of the limits come from a summary of the rest of the paper, made
while reading it, and are written here only as far as they agree with the abstract.

## Why it matters to Softanza

Softanza governs its agents with fixed rules: doors, which are points where a rule allows an action or refuses it,
and permissions checked before a run. The paper relies on the same kind of rule, and it shows such a rule doing
better on a public test than defences built on models. The paper adds a question for Softanza's rules to ask: not
only **which tool** may run, but **where its target came from**. Answering it means looking a value up in a set,
which costs almost nothing while the agent runs.

## What we do

- Propose to the security part of stzlib, Softanza's library, through Central (the session that coordinates
  Softanza's work across its repositories), a study of where the targets of actions come from in its agent rules.

## Sources

- Woosang Lim et al., [SPILLWAY](https://arxiv.org/abs/2611.07222), arXiv 2611.07222, submitted November 4, 2026, and
  its [HTML full text](https://arxiv.org/html/2611.07222v1), read 2026-11-08.

## Corrections

- 2026-11-09: the paragraph on Softanza now says what holds and what is proposed, in affirmative sentences; the facts are unchanged.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
- 2026-11-23: built in Softanza, in three parts. A governed skill names its target in its declaration file, and the
  gate every agent passes admits that target before any code of the skill runs: governance is asked first, then the
  target must be exactly one value in memory, from a source the rule accepts. A refusal is a recorded decision. Its
  guard passes 27 of 27, and a planted bypass of the admission turns 7 of them to failures.
