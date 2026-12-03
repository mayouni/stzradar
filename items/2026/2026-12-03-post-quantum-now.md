# Move to post-quantum cryptography now: the NSA advisory, the joint statement of eight AI and cloud companies, and what it means for 256-bit elliptic curves

```json
{
  "id": "2026-12-03-post-quantum-now",
  "date": "2026-12-03",
  "title": "Move to post-quantum cryptography now: the NSA advisory, the joint statement of eight AI and cloud companies, and what it means for 256-bit elliptic curves",
  "kind": "security",
  "summary": "On 2026-12-02 the NSA told owners, operators and vendors of US national security systems to immediately accelerate the move to post-quantum cryptography, citing discoveries that frontier AI companies disclosed to the government and that affect some cryptography in use today, and warning that adversaries already collect encrypted data to decrypt later. Its advisory asks for an inventory of every algorithm used for key exchange, signatures and certificates, flagging elliptic curves other than P-384 and P-521 and EdDSA, quantum-resistant firmware signatures, CNSA 2.0 in every purchase, and cryptographic agility. A joint statement of the ONCD, NSA and CISA judged the advances no immediate and widespread threat. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle jointly backed the move to NIST's post-quantum standards. The cryptographer Filippo Valsorda reads the advisory as saying that 256-bit elliptic curves, P-256 and X25519 or Ed25519, are likely broken or much weaker than thought, while RSA and P-384 serve as a stopgap and ML-KEM and ML-DSA hold.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's engine signs packs and run records with ES256, ECDSA on the P-256 curve, uses the same curve for WebAuthn, and terminates TLS between nodes with mbedTLS; Radar signs its own feed with an Ed25519 key. All sit on the curves the advisory flags. The engine's Zig standard library already holds ML-KEM and P-384, which give a first move for key exchange and a stopgap for signatures.",
    "user": "Data encrypted today can be stored by an attacker and decrypted later. Keep your systems updatable, prefer connections that already use post-quantum key exchange, and ask your suppliers when their products move.",
    "learner": "Public-key cryptography rests on problems that are hard to solve. Post-quantum algorithms, such as ML-KEM for agreeing on a key and ML-DSA for signatures, rest on problems believed hard even for quantum computers. A hybrid key exchange combines a classical and a post-quantum method, so the connection is safe if either holds."
  },
  "areas": ["softanza", "harobanda"],
  "domains": ["security"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "inventory every public-key algorithm in Softanza: ES256 signatures of packs and run records, WebAuthn, X.509 and XML signatures, mbedTLS key exchange between nodes, commit signing; then move key exchange to ML-KEM hybrids (the Zig standard library ships ML-KEM), move new signatures to P-384 (ES384) as a stopgap until ML-DSA is available, and make the algorithm a named, replaceable part of every signed record", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "radar", "do": "replace the Ed25519 key that signs Radar's feed with a P-384 or RSA 3072 key, publish the new public key beside the old one for a transition period, and sign with ML-DSA when the tools support it", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "harobanda", "do": "where a declared machine checks its boot or firmware with a signature, name the algorithm in the machine file and prefer a post-quantum or P-384 signature for new machines, since firmware roots of trust are the hardest part to update", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Joint statement on transition to post-quantum cryptography", "url": "https://www.anthropic.com/news/joint-statement-post-quantum-cryptography", "by": "Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle", "read": "2026-12-03"},
    {"title": "What to make of the NSA advisory", "url": "https://words.filippo.io/nsa-advisory/", "by": "Filippo Valsorda", "read": "2026-12-03"},
    {"title": "NSA calls for immediate transition to post-quantum cryptography", "url": "https://www.infosecurity-magazine.com/news/nsa-immediate-postquantum/", "by": "Infosecurity Magazine", "read": "2026-12-03"},
    {"title": "NSA urges immediate post-quantum shift after AI labs report cryptography breakthroughs", "url": "https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html", "by": "CSO Online", "read": "2026-12-03"}
  ],
  "review_by": "2027-01-15",
  "tags": ["post-quantum", "cryptography", "nsa", "ml-kem", "ml-dsa", "elliptic-curves", "signatures"]
}
```

## What happened

**The advisory.** On 2026-12-02 the US National Security Agency published "Immediate Actions to Push Toward
Post-Quantum", addressed to the owners, operators and vendors of national security systems. It asks them to
"immediately accelerate" the move to post-quantum cryptography, for two reasons: "frontier SI companies" disclosed to
the government recent discoveries that affect the security of some cryptography in use today, and adversaries already
collect encrypted information to decrypt it later. Its immediate actions:

- build an inventory of every algorithm used for key exchange, signatures and certificates, flagging in particular
  elliptic curves other than P-384 and P-521, EdDSA, DSA and old Diffie-Hellman groups;
- prefer quantum-resistant firmware signatures and hardware roots of trust, the hardest parts to update in a device's
  life;
- write CNSA 2.0, the NSA's suite of approved algorithms, into every purchase, and check that vendors can deliver;
- plan the replacement of equipment already in service, hardware included where needed;
- make systems cryptographically agile: able to take a new algorithm without being rebuilt.

It allows the hybrid key exchange X25519MLKEM768 and, for certificate roots, RSA 3072 or P-384 as the interim base.

**The calmer statement.** A joint statement of the Office of the National Cyber Director, the NSA and CISA, the same
day, judged that the recent advances "do not present an immediate and widespread threat" while urging action now.

**The companies.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle published a joint
statement supporting the US guidance to move to NIST's post-quantum standards "as soon as possible", and to help
organizations make the change.

**A cryptographer's reading.** Filippo Valsorda, who maintains Go's cryptography, reads the inventory list as naming,
by exclusion, P-256 and Ed25519, and concludes that 256-bit elliptic curves (P-256, X25519, Ed25519) are likely broken
or much weaker than thought, probably by an attack on ordinary computers; RSA and P-384 can serve as a stopgap; ML-KEM
and ML-DSA hold. His advice: drop 256-bit curves for key exchange now through ML-KEM hybrids, and prepare signatures to
move.

A continuity planner, writing on LinkedIn, adds the operational reading: a supplier that is not ready is a risk of
service interruption, and a device whose cryptography is fixed in hardware will have to be replaced.

## Why it matters to Softanza

| where Softanza uses public-key cryptography | algorithm | what the advisory points to |
|---|---|---|
| signatures of packs and run records (the engine's crypto module) | ES256, ECDSA on P-256 | a flagged curve; P-384 as a stopgap, ML-DSA as the destination |
| WebAuthn sign-in | ECDSA on P-256, the standard's usual choice | follows the WebAuthn standard as it moves |
| TLS between nodes | mbedTLS 3.6 | key exchange to an ML-KEM hybrid |
| Radar's signed feed | Ed25519 | a flagged curve; a new key |
| a declared machine's boot checks | as each machine declares | firmware signatures are the hardest to change later |

Two things are already within reach. The Zig standard library that Softanza's engine is built with provides ML-KEM, the
post-quantum key exchange, and the P-384 curve. And Softanza's signatures already name their algorithm in the key
(`es256:` before the key), so a record can carry a second kind of signature beside the first.

## What we do

- Send to Softanza's security desk: inventory every public-key algorithm, move key exchange to ML-KEM hybrids and new
  signatures to P-384 until ML-DSA is available, and make the algorithm a named, replaceable part of every signed
  record.
- Radar: replace the Ed25519 key that signs its feed, publishing the new public key beside the old one.
- Send to Harobanda: name the boot signature's algorithm in the machine file, and prefer a post-quantum or P-384
  signature for new machines.
- Look again by 2027-01-15.

## Sources

- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography),
  Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, 2026-12-02.
- Filippo Valsorda, [What to make of the NSA advisory](https://words.filippo.io/nsa-advisory/), 2026-12-02, quoting the
  NSA press release, the joint statement and the advisory.
- Infosecurity Magazine, [NSA calls for immediate transition to post-quantum cryptography](https://www.infosecurity-magazine.com/news/nsa-immediate-postquantum/), with the advisory's checklist.
- CSO Online, [NSA urges immediate post-quantum shift](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html).
