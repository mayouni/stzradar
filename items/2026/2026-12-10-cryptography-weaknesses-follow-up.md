# After the NSA advisory: OpenAI and Anthropic confirm old weaknesses found by their models, RSA-260 falls to GPUs, Tailscale ships a hybrid key exchange

```json
{
  "id": "2026-12-10-cryptography-weaknesses-follow-up",
  "date": "2026-12-10",
  "title": "After the NSA advisory: OpenAI and Anthropic confirm old weaknesses found by their models, RSA-260 falls to GPUs, Tailscale ships a hybrid key exchange",
  "kind": "security",
  "summary": "On 2026-12-05 OpenAI and Anthropic stated jointly that, testing unreleased models, each found weaknesses 'in the underlying mathematics' of some cryptography that protects the internet, weaknesses that 'have always existed'; NIST's post-quantum standards are not affected, there is no immediate threat to the public, and both bring their own migration forward to the first half of 2027. Bruce Schneier reports an unnamed source saying P-256 is weaker than expected, not broken for systems in use. Separately, RSA-260, an 862-bit challenge number, was factored on GPUs with code built largely by an AI coding agent, about 4,900 GPU-days, a classical result that leaves RSA-2048 far out of reach. Tailscale shipped a hybrid WireGuard and ML-KEM-768 key exchange in v1.106, and PQC-Migrator offers a scan, plan, fix and validate cycle for repositories.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "The move Radar routed on 2026-12-03 holds and gains a date: the two companies that found the weaknesses finish their own migration in the first half of 2027. Tailscale shows the hybrid key exchange shipped with no new configuration, and PQC-Migrator a deterministic inventory cycle, scan, tasks, fix, validate, which Softanza's security desk can follow in its own tools.",
    "user": "Update software that offers post-quantum protection, such as Tailscale from v1.106; nothing indicates an immediate threat, and the migration is planned in months, not days.",
    "learner": "Factoring a number means finding the primes that multiply to it. RSA keys are safe only while factoring their numbers stays out of reach; RSA-260, 862 bits, was factored on GPUs, while keys in use are 2,048 bits or more."
  },
  "areas": ["softanza"],
  "domains": ["security"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "for RADAR-PQNOW-01 (a): take PQC-Migrator's cycle as the form of the inventory, a deterministic scan written in Haro, a task list with a cryptographic bill of materials, the fixes, and a validation that re-scans; and set Softanza's own date for the move, the first half of 2027 as OpenAI and Anthropic set theirs, critical paths first", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Joint statement from OpenAI and Anthropic on recent advances in cryptography", "url": "https://openai.com/index/joint-statement-recent-advances-cryptography/", "by": "OpenAI and Anthropic", "read": "2026-12-10"},
    {"title": "NSA urging transition to post-quantum cryptography", "url": "https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html", "by": "Bruce Schneier", "read": "2026-12-10"},
    {"title": "RSA-260 factored on GPUs", "url": "https://postquantum.com/security-pqc/sa-260-factored-gpu-devin/", "by": "Marin Ivezic, PostQuantum.com", "read": "2026-12-10"},
    {"title": "Post-quantum key exchange in Tailscale", "url": "https://tailscale.com/blog/pqc-key-exchange", "by": "Tailscale", "read": "2026-12-10"},
    {"title": "PQC-Migrator", "url": "https://github.com/areai51/PQC-Migrator", "by": "areai51", "read": "2026-12-10"}
  ],
  "review_by": "2027-01-15",
  "tags": ["post-quantum", "cryptography", "rsa", "ml-kem", "migration"]
}
```

## What happened

**OpenAI and Anthropic, 2026-12-05.** Testing unreleased models, each company separately found "weaknesses in some
of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always
existed." The statement names no algorithm, says NIST's post-quantum standards are not affected and that there is no
immediate threat to the public, and says both bring their own migration forward "from several years out to the first
half of 2027", critical systems first. They also restrict access to the findings and test each model's cryptographic
capability before release.

**Bruce Schneier, 2026-12-03,** reads the NSA's list as pointing to an elliptic-curve weakness and reports a source,
unnamed, saying P-256 is weaker than expected, "almost certainly not a break that exposes operational systems".

**RSA-260 on GPUs.** The 862-bit RSA challenge number was factored, the largest public challenge factored so far,
with a GPU version of the number field sieve whose code an AI coding agent wrote under one engineer's direction:
about 4,900 GPU-days, an estimated 400,000 dollars. The primes were checked against the published number; the cost
and the agent's share are the authors' own account. It is a classical result; RSA-2048 stays about 91 billion times
harder.

**Already shipping.** Tailscale v1.106 makes a hybrid handshake, WireGuard plus ML-KEM-768, whenever both devices are
updated, with no new configuration. PQC-Migrator, an MIT agent skill, scans a repository for classical cryptography,
writes a prioritized task list, fixes with an agent and re-scans to validate; it states it is a line-by-line pattern
scanner. RFC 9958, "Post-Quantum Cryptography for Engineers", explains the methods for engineers.

## Why it matters to Softanza

Radar routed the move to post-quantum cryptography on 2026-12-03 (RADAR-PQNOW-01). It now has a reference date: the
two companies that found the weaknesses finish in the first half of 2027. Softanza's security desk can follow
PQC-Migrator's cycle in its own Haro tools: a deterministic scan, a list of tasks and a bill of the cryptography in
use, the fixes, and a re-scan that proves them.

## What we do

- Send to Softanza's security desk: follow the scan, plan, fix and validate cycle, and set Softanza's date, the first
  half of 2027.
- Look again by 2027-01-15.

## Sources

- OpenAI and Anthropic, [joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/), 2026-12-05.
- Bruce Schneier, [NSA urging transition to post-quantum cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html).
- Marin Ivezic, [RSA-260 factored on GPUs](https://postquantum.com/security-pqc/sa-260-factored-gpu-devin/).
- Tailscale, [post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange), 2026-12-03.
- [PQC-Migrator](https://github.com/areai51/PQC-Migrator), README; RFC 9958.
