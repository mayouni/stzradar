# git-bolt: a second hash beside Git's, so that a release name proves its own contents

```json
{
  "id": "2026-12-16-git-bolt-blake3-beside-git",
  "date": "2026-12-16",
  "title": "git-bolt: a second hash beside Git's, so that a release name proves its own contents",
  "kind": "release",
  "summary": "git-bolt, from Servil Software Factory (v3.0.1, 2026-12-16; MIT, Apache 2.0 or TGPPL), adds a 256-bit BLAKE3 digest beside every Git ID. Git names each file, folder and commit by a SHA-1 hash, and protects it with SHA1DC, a SHA-1 that detects the known collision techniques; git-bolt removes the need to trust that no undetected technique exists. A read-only Git hook keeps, on each machine, a record of the BLAKE3 digest of every object seen, and stops a fetch when a known Git ID arrives with different contents. A release can be tagged `v1.4.0+blake3-<64 hex digits>`: the digest covers every file, folder and commit in its history, so anyone who has the name can check the release with no key. The same digests can pin GitHub Actions in a lockfile, and, as an option, be written into each new commit. Its README lists Lean 4 proofs of the hashing rules, 194 tests, 67 planted faults, and two pre-registered audits by AI models with every prompt, transcript and cost published. Shared by Jean-Philippe Aumasson, a co-designer of BLAKE3.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Every Softanza repository is a SHA-1 Git repository, and Radar already signs its feed with two keys. A release name that carries a BLAKE3 digest of the whole history lets a reader check a release with no key at all; Softanza's engine already computes BLAKE3.",
    "developer": "A digest built from the digests of a folder's contents, and of a commit's tree and parents, covers the whole history in 64 hex digits. git-bolt records a digest on first sight and compares from then on, so a bad first copy needs an anchor from elsewhere: a tag name, a lockfile, a colleague."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "security",
    "code"
  ],
  "concerns": [
    "trust",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "read git-bolt's digest rules (SPEC.md) and decide whether Softanza's releases and Radar's feed carry a BLAKE3 digest of the released history in their tag name or notes, computed with the engine's own BLAKE3 or checked against git-bolt; and record the vendored sources (curl, mbedTLS, SQLite) by a BLAKE3 tree digest beside their SHA-256",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "servil-software-factory/git-bolt",
      "url": "https://github.com/servil-software-factory/git-bolt",
      "by": "Servil Software Factory",
      "read": "2026-12-16"
    },
    {
      "title": "git-bolt security notes",
      "url": "https://github.com/servil-software-factory/git-bolt/blob/main/SECURITY.md",
      "by": "Servil Software Factory",
      "read": "2026-12-16"
    },
    {
      "title": "git-bolt specification",
      "url": "https://github.com/servil-software-factory/git-bolt/blob/main/SPEC.md",
      "by": "Servil Software Factory",
      "read": "2026-12-16"
    },
    {
      "title": "Pre-registered audit report, v3.0.0 round 2",
      "url": "https://github.com/servil-software-factory/git-bolt/blob/main/audits/v3.0.0-r2/REPORT.md",
      "by": "Servil Software Factory",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "git",
    "blake3",
    "sha-1",
    "supply-chain",
    "release-integrity",
    "merkle"
  ]
}
```

## What it is

Git names every file, folder and commit by a hash of its contents, the "SHA" shown by `git log`. Most repositories use
SHA-1, for which ways to build two different files with the same hash are known. Git answers with **SHA1DC**, a SHA-1
that detects those known techniques. A file swapped under an unchanged Git ID would therefore need a technique that
SHA1DC does not detect, or, in Git's newer format, a break of SHA-256.

**git-bolt** (Rust, Apache 2.0, MIT or TGPPL; created 2026-11-28, v3.0.1 on 2026-12-16) adds a second, independent
hash, so that safety rests on neither alone. For each object it computes a 256-bit **BLAKE3** digest, built the way
Git builds its IDs: a folder's digest from the digests of its contents, a commit's from the digests of its folder and
its parent commits. One commit digest therefore covers every file and the whole history before it.

It keeps these digests in four places:

| place | what it does |
|---|---|
| a record on each machine | a read-only Git hook stores the digest of every commit, folder and file it sees, and stops a fetch, leaving branches untouched, when a known Git ID arrives with other contents |
| the release tag | `git bolt tag v1.4.0 --digest-name` names the tag `v1.4.0+blake3-<64 hex digits>`; the name itself lets any reader check the whole release, with no key |
| a lockfile of CI actions | `.bolt/pins.lock` binds each GitHub Action pinned by SHA to its BLAKE3 digest |
| each new commit, as an option | one header line with the digests of the commit's folder and parents |

After a first reading of a repository's history, the hook adds a few milliseconds to a routine fetch or commit.

## What it guards, and what it leaves to others

It catches a substitution wherever it has something to compare with: an earlier record on the machine, a digest in a
tag name, a lockfile. On the first sight of an object it records and has nothing to compare; its security notes say
so, and point to a tag name or a lockfile received from elsewhere as the independent reference. It says that the
bytes are the same, not who signed them nor whether the code is safe: signatures stay Git's.

The project publishes how it was checked: Lean 4 proofs of its hashing rules, 194 tests, 67 checks that plant a fault
and confirm it is caught, and two pre-registered audits by models of three AI families. For each audit the plan was
fixed and timestamped before it ran, and every prompt, transcript, timing and cost is published: the second round of
v3.0.0 cost 33.78 US dollars, found no critical flaw, and its four high-severity findings were fixed, each with a test
that fails before the fix and passes after.

The post that shared it, by Jean-Philippe Aumasson, a co-designer of BLAKE3 with Zooko Wilcox-O'Hearn among others,
calls BLAKE3 safe "against quantum computers, AI, time travel". The README's own claim is the measured one above.

## Why it matters to Softanza

Every Softanza repository is a SHA-1 Git repository, the estate vendors C libraries pinned by version and SHA-256, and
Radar signs its feed with two keys. A digest-bound release name adds a check that needs no key: a reader who holds the
name holds the proof of the whole history. Softanza's engine already computes BLAKE3, so the digest can be produced by
Softanza itself and compared with git-bolt's. The audit protocol, a plan fixed before the run and every cost
published, is a practice Radar's own reviews can follow.

## What we do

- Send to the security desk: decide whether Softanza's releases and Radar's feed carry a BLAKE3 digest of the released
  history, and record the vendored sources by BLAKE3 tree digest beside their SHA-256.
- Look again by 2027-03-16.

## Sources

- Servil Software Factory, [git-bolt](https://github.com/servil-software-factory/git-bolt), README, read 2026-12-16;
  [security notes](https://github.com/servil-software-factory/git-bolt/blob/main/SECURITY.md) and
  [specification](https://github.com/servil-software-factory/git-bolt/blob/main/SPEC.md).
- [Audit report, v3.0.0 round 2](https://github.com/servil-software-factory/git-bolt/blob/main/audits/v3.0.0-r2/REPORT.md).
- Jean-Philippe Aumasson, LinkedIn post of 2026-12-16, read as a screenshot.
