# Actor Federation Protocol: agent nodes as actors with inboxes, a receipt kept apart from acceptance, and leases with fencing tokens in place of exactly-once

```json
{
  "id": "2026-12-21-actor-federation-protocol",
  "date": "2026-12-21",
  "title": "Actor Federation Protocol: agent nodes as actors with inboxes, a receipt kept apart from acceptance, and leases with fencing tokens in place of exactly-once",
  "kind": "idea",
  "summary": "Christian Koch (GearFlow) published on 2026-12-18 the Actor Federation Protocol (AFP), a draft protocol for agent nodes run by different owners. Each node is an actor: it is reached only through its inbox and decides for itself whether to accept, queue or refuse work. Every message is a signed envelope (Ed25519 over canonical JSON, RFC 8785) carrying an idempotency key. A receipt only says the message arrived; acceptance is a separate message. After acceptance the requester grants a lease with a fencing token, a number that rises with each new lease, so a slow worker on an old lease cannot overwrite the result of a new one; a worker that returns after its lease expired reconciles and is told accepted_late or superseded. Authority passes as narrowed UCAN capability tokens, and events are published with sequence numbers for replay. The repository holds the specification, JSON schemas, conformance cases and two local reference clusters, in Elixir/OTP and Python; it names no licence. Softanza's compute federation makes one governed, signed call per request, and these mechanics are what a call between hosts needs when a host disappears after it took the work.",
  "stance": "learn",
  "relevance": "medium",
  "level": "action",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "stzComputeFederation discovers a host, clears the caller by bond and governance, signs and sends one call. AFP shows what to add for a host that vanishes after accepting: an idempotency key on every request, a receipt kept apart from acceptance, and a lease with a fencing token.",
    "developer": "Exactly-once delivery is not available between machines. Idempotency keys, leases, fencing tokens and a reconcile step give the same result for the requester, and the idempotency key must reach the outside effect (a payment, a deployment) to stop it happening twice."
  },
  "areas": ["softanza"],
  "domains": ["agents", "security"],
  "concerns": ["correctness", "trust"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "give stzComputeFederation's federated call (a) an idempotency key on every request, passed on to any outside effect, (b) a receipt kept apart from the host's acceptance, and (c) a lease with a fencing token granted after acceptance, with a reconcile answer (accepted late, or superseded) for a host that returns after its lease expired; prove each with a narrated guard where a host is stopped after accepting", "state": "routed", "dates": { "proposed": "2026-12-21", "routed": "2026-12-21" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "What if every agent node were an actor?", "url": "https://gearflow.com/blog/what-if-every-agent-node-were-an-actor", "by": "Christian Koch, GearFlow", "read": "2026-12-21" },
    { "title": "GearFlowDev/desk-actor-protocol (README)", "url": "https://github.com/GearFlowDev/desk-actor-protocol", "by": "GearFlow", "read": "2026-12-21" }
  ],
  "review_by": "2027-03-21",
  "tags": ["agents", "actor-model", "erlang", "otp", "orleans", "federation", "idempotency", "lease", "fencing-token", "ucan", "a2a"]
}
```

## What happened

On 2026-12-18 Christian Koch of GearFlow published the Actor Federation Protocol (AFP), a draft for agent nodes that
belong to different people or companies and must work together over networks that lose messages. It takes the actor
model (Carl Hewitt, 1973), proven in production by Erlang/OTP and Microsoft Orleans, and draws the actor boundary
around a whole agent node.

- **A node is an actor.** Inside, it runs whatever it wants: models, tools, databases, sub-agents. Outside, it is only
  an inbox. It decides for itself whether to accept, queue, refuse or drop a request. Roles are behaviours a node
  offers: a client, a desk (an organisation's front door), a worker, and a directory used only for lookup. There is
  no central coordinator.
- **Every message is signed.** An envelope carries the sender's and receiver's identities (for example `did:web`), an
  idempotency key, a priority, and an Ed25519 signature over the envelope's canonical JSON (RFC 8785).
- **A receipt is not an acceptance.** A receipt, signed by the node or by a relay that holds its inbox while it is
  offline, only says the message arrived. The node then sends `work.accepted` or `work.rejected`. A relay can never
  accept work for the node.
- **No exactly-once promise.** Four mechanics replace it:
  - an **idempotency key** on every request, so a retry can be recognised;
  - a **lease**, granted by the requester after acceptance and renewed by progress messages;
  - a **fencing token**, a number that rises with each new lease, so a slow worker on lease 1 cannot overwrite the
    result of a new worker on lease 2;
  - **reconciliation**: a worker that returns after its lease expired presents its key, its old token and its result,
    and is told `accepted_late` or `superseded`.
- **The key must reach the outside effect.** A fencing token protects the requester's records but cannot stop a card
  being charged twice; only the idempotency key, passed on to the payment provider, does that.
- **Authority is narrowed.** A person's grant passes as a UCAN capability token with scopes and an expiry, and a
  worker receives only the capability attached to its request.
- **Events can be replayed.** Nodes publish events with rising sequence numbers, and a subscriber that was offline
  resumes from its cursor.

The design was tested by stopping a Python worker in the middle of a task, in a four-node cluster with an Elixir desk:
the desk could not tell a dead worker from a slow one, and both ended with conflicting records. Leases renewed by
progress and the fencing check at reconciliation came from that test. The repository holds the specification, JSON
schemas, signed test vectors, conformance cases and the two local clusters. It names no licence, so Softanza takes
its ideas and copies no code.

## Why it matters to Softanza

Softanza's compute federation (`stzComputeFederation`) already does the first half: it discovers which host offers a
facet, clears the caller by bond and governance, signs the request and sends it, once. AFP describes the second half,
what happens when the host accepts the work and then disappears. The payments port already treats its transaction id
as an idempotency key; the same rule applies to every federated call.

## What we do

- Proposed to the intelligence desk: an idempotency key on every federated call, passed on to any outside effect; a
  receipt kept apart from acceptance; a lease with a fencing token, and a reconcile answer for a host that comes back
  late; each proved by a guard that stops a host after it accepted.
- Look again by 2027-03-21.

## Sources

- Christian Koch, [What if every agent node were an actor?](https://gearflow.com/blog/what-if-every-agent-node-were-an-actor),
  GearFlow blog, 2026-12-18, read 2026-12-21.
- GearFlow, [GearFlowDev/desk-actor-protocol](https://github.com/GearFlowDev/desk-actor-protocol), read 2026-12-21.
- First seen in a LinkedIn post by Christian Koch, 2026-12-18.
