# KalPQC scans for the cryptography a system uses, and a reader shows what its scan leaves unread

```json
{
  "id": "2026-12-23-kalpqc-crypto-scanner",
  "date": "2026-12-23",
  "title": "KalPQC scans for the cryptography a system uses, and a reader shows what its scan leaves unread",
  "kind": "release",
  "summary": "Kalmantic AI Labs published KalPQC, an MIT command-line scanner in Rust that lists the cryptography a system uses and marks what is weak today and what a quantum computer could break. It reads TLS and SSH servers, certificate and key files, and source code, sends no telemetry, and writes a cryptographic bill of materials in the CycloneDX 1.6 format. In its makers' own lab it found 20 of 21 planted weaknesses and flagged none of 6 sound cases. A reader who tested version 0.4.5 listed algorithms and languages its source search passes over; the code Radar read agrees on the main points. The lesson for any inventory: print what was read, what was passed over and what could not be reached, beside the findings.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza's security desk builds its own cryptographic inventory next. KalPQC gives it a model for the output, one finding per use with a standard bill of materials, and three rules to keep: every file type is listed as read or passed over, every use on a line is reported, and a server that did not answer is shown apart from the score.",
    "developer": "A search for algorithm names finds the spellings it knows. Before trusting a clean result, check which file types the tool opens and which algorithms it looks for.",
    "learner": "A cryptographic inventory is the list of every place a system uses cryptography: its servers, its certificates and keys, its code. It comes first in any move to post-quantum cryptography, because only what is listed can be replaced."
  },
  "areas": ["softanza"],
  "domains": ["security", "code"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.security", "do": "for the inventory decided under RADAR-CRYPTOW50-01: print the file types read and passed over, with counts, .haro, .rs and .zig among those read; report every algorithm on a line; show a target that did not answer as not assessed, apart from any figure; test it on planted uses written by someone other than the scanner's author, with sound cases beside them; and weigh CycloneDX 1.6 as the output format", "state": "routed", "dates": {"proposed": "2026-12-23", "routed": "2026-12-23"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "KalPQC", "url": "https://github.com/Kalmantic/kalpqc", "by": "Kalmantic AI Labs", "read": "2026-12-23"},
    {"title": "KalPQC announcement, and a reader's tests in the comments", "url": "https://www.linkedin.com/posts/kashiks_opensource-postquantumcryptography-cybersecurity-share-7541119984626966528-YExC/", "by": "Kashi KS", "read": "2026-12-23"}
  ],
  "review_by": "2027-03-23",
  "tags": ["post-quantum", "cryptography", "inventory", "cbom", "scanner"]
}
```

## What happened

On 2026-12-22 Kalmantic AI Labs announced **KalPQC**, version 0.4.5, a scanner written in Rust under the MIT licence.
It answers the first question of any move to **post-quantum cryptography**, the algorithms built to resist a quantum
computer: where does this system use cryptography today?

| it reads | it looks for |
|---|---|
| TLS and SSH servers | old protocol versions, weak ciphers, and a key exchange with or without a post-quantum part |
| certificate and key files | short keys, old signatures, dates about to pass |
| source code and configuration | the names of weak or quantum-vulnerable algorithms |

It runs as one program, sends no telemetry, and only reads. Its results include a **cryptographic bill of materials**
(CBOM), a list of every algorithm, key and certificate found, in the standard CycloneDX 1.6 format.

In a lab its makers built, it found 20 of 21 planted weaknesses and flagged none of 6 sound cases. They publish the
answer key and name the one it missed, a key inside a password-protected Java key store. Eight of the 21 are in TLS
servers, two in SSH servers, five in files and six in source code.

A reader then tested it and wrote the results under the announcement. Radar read the scanner's source on three of the
points, and it agrees:

- Files ending in `.rs` (Rust, the scanner's own language) and `.tsx` are absent from the list of files it opens.
- The search passes over X25519 and Ed25519, two elliptic-curve algorithms in wide use that a quantum computer
  could break.
- It reports one algorithm per line, the first that matches, so a second one on the same line stays unreported.

The reader also reports that a database server marked unreachable still received a readiness score of 72. KalPQC's own
documentation calls its source search a text search, and asks that an engineer review each hit. A change proposed on
2026-12-23 mends its test for post-quantum key exchange, which reported some servers that have it as lacking it.

## Why it matters to Softanza

Softanza's security desk decided on 2026-12-10 to take a cryptographic inventory before moving to post-quantum
algorithms, as a deterministic scan written in Haro, and that inventory is the next work on its list. KalPQC shows a
good form for the result. The reader's tests show what makes such a list believable: a scan that finds nothing and a
scan that did not look must print different answers. For Softanza this is concrete, because its code is in `.haro`,
Rust and Zig files, which a general scanner passes over.

## What we do

- Send to the security desk, for its inventory: print the file types read and passed over, with counts; report every
  algorithm on a line; show a target that did not answer as not assessed; test on planted uses written by someone
  other than the scanner's author; weigh CycloneDX 1.6 as the output format.
- Look again by 2027-03-23.

## Sources

- Kalmantic AI Labs, [KalPQC](https://github.com/Kalmantic/kalpqc): README, how it works, benchmark results and answer
  key, and the source of its code search, version 0.4.5, read 2026-12-23. Radar read the program and did not run it.
- Kashi KS, [announcement](https://www.linkedin.com/posts/kashiks_opensource-postquantumcryptography-cybersecurity-share-7541119984626966528-YExC/),
  2026-12-22, with a reader's tests in the comments.
- Radar, [Microsoft brings its move to hybrid cryptography forward](2026-12-19-microsoft-hybrid-cryptography-2027.md) and
  [After the NSA advisory](2026-12-10-cryptography-weaknesses-follow-up.md).
