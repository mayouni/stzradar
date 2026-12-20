# Datadog Bound: agents write a formal model of real code, a checker finds the attack, and the attack is replayed on the unmodified software

```json
{
  "id": "2026-12-20-datadog-bound-agentic-formal-verification",
  "date": "2026-12-20",
  "title": "Datadog Bound: agents write a formal model of real code, a checker finds the attack, and the attack is replayed on the unmodified software",
  "kind": "release",
  "summary": "Datadog published Bound on 2026-12-17, an agentic formal verification system in research preview. Agents read a repository's documentation, tests and specifications, write each security guarantee as a property, and build a model of what the code does from a binding that drives the real implementation and records its inputs, outputs and state. A checker (Z3, TLA+ or Lean, chosen per case) searches the model for a counterexample. Bound then replays the model's behaviour through the real code, tests that breaking the property is caught, replays the attack on the unmodified software and tests a fix in the model. It found three vulnerabilities: in FastMCP, two users of one identity provider got one identity and one set of files when the optional `sub` field was absent (CVSS 4.0 8.6); in LiteLLM, a request with no credentials naming one server twice skipped the missing-token check and was signed with the gateway's own identity (8.3); in the Datadog Agent, four behaviours each reasonable alone let a pod act with the Agent's node access (9.0). The models are kept, so a later change rechecks only the properties it touches.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Two of the three flaws are one line of logic each: an identity built from fields where an optional one can be missing, and a check that counts the names in a list before the router merges duplicates. Check after normalising, on what will actually run.",
    "maintainer": "Bound's chain of trust is the part to copy: a property written from the documentation, a model built from recorded runs of the real code, the model replayed through that code, a mutation that must break the verdict, and the attack replayed on the unmodified software. Softanza holds Z3 (stz_z3) and Testoor's evidence ladder; Bound joins them."
  },
  "areas": ["softanza"],
  "domains": ["security", "code", "agents"],
  "concerns": ["correctness", "trust"],
  "actions": [
    { "area": "stzlib.testoor", "do": "add a model-checked rung to the evidence ladder in Bound's shape: a property written from the documentation, a model built from recorded runs of the real code (a binding), the model replayed through the code, a mutation of the code that must change the verdict, and each counterexample replayed on the unmodified software; Z3 through stz_z3 first, on one module chosen by the desk", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-20" } },
    { "area": "stzlib.security", "do": "add Bound's two logic flaws as guards on Softanza's own identity and authorization code: two users whose tokens differ only in a field the identity key omits must get two identities (stzOidcProvider and the app server's token reading), and every authorization check runs on the list after duplicates are merged, as the router sees it", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-20" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "Introducing Bound: An agentic formal verification system that turns software artifacts into checked formal models", "url": "https://www.datadoghq.com/blog/ai/introducing-bound-an-agentic-formal-verification-system/", "by": "Datadog (Jai Menon, Benoit Damiani)", "read": "2026-12-20" },
    { "title": "FastMCP security advisory GHSA-g3qv-ccc3-7v63", "url": "https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63", "by": "PrefectHQ/fastmcp", "read": "2026-12-20" }
  ],
  "review_by": "2027-03-20",
  "tags": ["datadog", "bound", "formal-methods", "z3", "tla-plus", "lean", "mcp", "vulnerabilities"]
}
```

## What happened

On 2026-12-17 Datadog introduced Bound, an agentic autoformalization system: AI agents write the formal model of a
piece of software, the work that has always kept formal methods rare. It is in research preview for Datadog's
customers.

Bound works on a repository at a fixed commit, in five steps:

1. **State the guarantee.** Agents read the documentation, tests, protocol specifications and design notes, and write
   what the software promises as a property a checker can test, over any pair of users rather than one example.
2. **Build the model.** A binding, code that drives the real implementation, records its inputs, outputs, state
   changes and messages. Bound compacts those recordings into a model that keeps only what the property depends on.
   The checker is chosen per case: Lean for broad properties that hold at any size, Z3 (a solver that searches for
   values breaking a constraint) or TLA+ (a state machine whose checker visits every reachable state) for automation.
3. **Search.** The checker returns a counterexample, the steps that break the property.
4. **Check the model against the code.** The model's behaviour is replayed through the real implementation. Code
   changes that break the property must be caught, changes to the property must change the verdict, and a
   disconnected model must be noticed. A separate agent reviews the model's assumptions.
5. **Confirm.** Bound replays the attack on the unmodified software, records the access it starts from and what it
   grants, and tests a fix in the model.

It found three vulnerabilities, none needing elevated access to begin:

- **FastMCP** (CVSS 4.0 8.6): FastMCP builds a user's identity from client ID, issuer and `sub`. An identity provider
  such as WSO2 names users in a `username` field and omits `sub`, so two users of one application get one identity and
  one set of private files. Using `username` when `sub` is absent removes every counterexample.
- **LiteLLM** (8.3): the gateway checks for a missing token only when a request names one server. A request naming the
  same server twice skips the check; routing merges the two names into one server, and the signer, finding no caller,
  signs with the gateway's own identity. Merging duplicates before the check removes the attack.
- **Datadog Agent** (9.0): four behaviours, each one a reviewer would approve, chain into a pod using the Agent's node
  access to run code as a privileged user. The model checker found the chain by visiting every reachable state.

The models outlive the scan: when a change touches code a property depends on, Bound rechecks that property before
the change is merged.

## Why it matters to Softanza

Softanza already has the pieces Bound joins. The logic desk built the Z3 solver into the engine (stz_z3) in December
2026. Testoor ranks evidence on a ladder whose top rung is proof, and it already runs mutation testing, which changes
the code and expects a check to fail. Bound shows how to join them so that a formal finding can be trusted: the model
is built from recorded runs of the real code, replayed through it, and tested by mutation, and the attack is confirmed
on the unmodified software.

Two of the flaws are also lessons for Softanza's own code. Softanza runs its own OpenID Connect identity provider
(stzOidcProvider) and its app server reads tokens, so the identity key matters there. And any rule that checks a list
before the router merges duplicates has LiteLLM's shape.

## What we do

- Propose to Testoor a model-checked rung in Bound's shape, starting with Z3 on one module the desk chooses.
- Propose to the security desk two guards: distinct identities for tokens that differ only in a field the key omits,
  and authorization checked on the list after duplicates are merged.
- Look again by 2027-03-20.

## Sources

- Datadog, [Introducing Bound](https://www.datadoghq.com/blog/ai/introducing-bound-an-agentic-formal-verification-system/),
  2026-12-17, read 2026-12-20.
- PrefectHQ/fastmcp, [GHSA-g3qv-ccc3-7v63](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-g3qv-ccc3-7v63),
  published, read 2026-12-20. The post gives the LiteLLM finding as GHSA-xw95-vp2v-9gpr, reported independently.
