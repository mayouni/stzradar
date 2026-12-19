# Microsoft brings its move to hybrid cryptography forward to the end of 2027, and joins an effort to change algorithms by configuration

```json
{
  "id": "2026-12-19-microsoft-hybrid-cryptography-2027",
  "date": "2026-12-19",
  "title": "Microsoft brings its move to hybrid cryptography forward to the end of 2027, and joins an effort to change algorithms by configuration",
  "kind": "security",
  "summary": "On 2026-12-18 Mark Russinovich, CTO of Microsoft Azure, wrote that discoveries by frontier AI labs show AI can find new attacks on the mathematics behind today's cryptography, and that Microsoft moves its target for its critical products and services to hybrid cryptography, classical and post-quantum algorithms used together, from 2029 to the end of 2027, with a plan and roadmap in late January 2027. Microsoft joined the Post-Quantum Cryptography Alliance of the Linux Foundation, to set an industry standard for cryptographic agility: changing an algorithm through a configuration update instead of rewriting each application. In early 2027 its security products will add a cryptographic inventory of certificates, algorithms, libraries and dependencies across applications, infrastructure and source code. Its advice for today: build a living inventory, move to hybrid cryptography on post-quantum standards, use TLS 1.3 everywhere, and isolate what cannot be upgraded in time.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza's security desk decided on 2026-12-10 to take a cryptographic inventory first, then move key exchange to ML-KEM hybrids and signatures to P-384, by the first half of 2027. Microsoft's plan has the same order and a later date; what it adds is the aim that an algorithm changes by configuration, with no rewrite.",
    "developer": "Hybrid key exchange combines a classical and a post-quantum algorithm, so the connection stays safe if either one is broken. Writing the algorithm as a named setting, read in one place, is what lets the next change be a configuration update."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "security"
  ],
  "concerns": [
    "trust",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "for the inventory decided under RADAR-CRYPTOW50-01, record beside each finding the one setting that would change its algorithm, and count the findings that need a code change instead; and read the Post-Quantum Cryptography Alliance's agility effort and Microsoft's roadmap when they are published, announced for late January 2027",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-19",
        "routed": "2026-12-19"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Accelerating the transition to stronger cryptography",
      "url": "https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/",
      "by": "Mark Russinovich, Microsoft",
      "read": "2026-12-19"
    },
    {
      "title": "Joint statement on transition to post-quantum cryptography",
      "url": "https://www.anthropic.com/news/joint-statement-post-quantum-cryptography",
      "by": "Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle",
      "read": "2026-12-19"
    }
  ],
  "review_by": "2027-02-15",
  "tags": [
    "post-quantum",
    "hybrid-cryptography",
    "crypto-agility",
    "ml-kem",
    "tls"
  ]
}
```

## What happened

On 2026-12-18 Mark Russinovich, CTO, deputy CISO and Technical Fellow of Microsoft Azure, published Microsoft's next
steps on cryptography. He starts from a new risk: discoveries by frontier AI labs show that AI can find new attacks
on the mathematics behind today's **classical cryptography**, the RSA and elliptic-curve algorithms that protect most
of the internet. Quantum computers were the first reason to move to **post-quantum cryptography** (PQC), algorithms
built to resist them; AI is now a second, nearer one.

Microsoft's answer is **hybrid cryptography**: a classical and a post-quantum algorithm used together, so that a
connection or a signature stays safe if either one is broken. Three steps:

| step | what Microsoft does |
|---|---|
| timeline | moves its target for critical products and services from 2029 to the **end of 2027**; a plan and roadmap in late January 2027 |
| industry | joins the Post-Quantum Cryptography Alliance (PQCA) of the Linux Foundation, to set a standard for **cryptographic agility**: an algorithm changed by a configuration update, with no application rewritten |
| tools | in early 2027, a **cryptographic inventory** in its security products: certificates, algorithms, libraries and dependencies, across applications, infrastructure and source code |

Its post-quantum algorithms already ship in SymCrypt, the cryptographic library of Windows, Azure Linux and .NET.
Microsoft also signed the joint statement of nine companies (Amazon, Anthropic, Apple, Cloudflare, Google, Meta,
Microsoft, OpenAI and Oracle) that supports moving to NIST's post-quantum standards as soon as possible.

Its advice for today, for any organisation: build a living inventory of protocols, systems and algorithms, partners'
included; move to a stack that is hybrid and agile; use TLS 1.3 on every network; and where a system cannot be
upgraded in time, isolate it, restrict access to it and watch it.

## Why it matters to Softanza

Radar routed this move on 2026-12-03 (the NSA advisory) and 2026-12-10 (the AI labs' confirmation), and Softanza's
security desk decided it on 2026-12-10: a cryptographic inventory first, as a deterministic scan written in Haro,
then ML-KEM hybrids for key exchange and P-384 for new signatures, by the first half of 2027. Microsoft's plan follows
the same order, with a date half a year later. Its new element is the aim of **agility by configuration**: when the
next weakness is found, the algorithm changes in one setting, and no code is rewritten. Softanza's inventory can
measure that directly, finding by finding.

## What we do

- Send to the security desk: beside each finding of the inventory, the one setting that changes its algorithm, and a
  count of the findings that need code instead; then read the PQCA agility effort and Microsoft's roadmap.
- Look again by 2027-02-15, after the roadmap announced for late January 2027.

## Sources

- Mark Russinovich, [Accelerating the transition to stronger cryptography](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/),
  Microsoft Security Blog, 2026-12-18.
- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography),
  read 2026-12-19.
- Radar, [Move to post-quantum cryptography now](2026-12-03-post-quantum-now.md) and
  [After the NSA advisory](2026-12-10-cryptography-weaknesses-follow-up.md).
