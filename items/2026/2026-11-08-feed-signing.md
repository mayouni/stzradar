# Radar's feed is signed: check it came from this repository unchanged

```json
{
  "id": "2026-11-08-feed-signing",
  "date": "2026-11-08",
  "updated": "2026-12-29",
  "title": "Radar's feed is signed: check it came from this repository unchanged",
  "kind": "feature",
  "summary": "Radar's feed is the data file that programs read to show its notices. Radar now publishes an SSH signature beside each feed file, feed/index.json.sig and feed/feed.json.sig: a short file, made with a secret key, that proves the feed file is exactly what was signed. It is made with one Ed25519 key (a common kind of signing key) kept for this purpose by Radar's maintainer. Any reader with OpenSSH, a common set of security tools, can check a feed with its ssh-keygen command against the public key and the namespace radar-feed. The change adds files and adds nothing to the feed itself, so the feed stays at version 1; docs/FEED.md gives the key, its fingerprint and the command.",
  "stance": "adopt",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Radar's feed carries a signature beside each file. A program that shows its notices should check the signature with ssh-keygen before it shows anything.",
    "maintainer": "Write Radar's key fingerprint, a short code that names the key, into your reader's own code, and compare it there. Do not rely only on a key fetched from the same place as the feed."
  },
  "areas": ["softanza", "stzlib", "radar"],
  "domains": ["security"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib", "do": "add the signature check to the feed reader proposed in docs/READER.md, with the key's fingerprint written into the library", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } }
  ],
  "status": "done",
  "confidence": "read",
  "sources": [
    { "title": "The feed contract, version 1", "url": "https://github.com/mayouni/stzradar/blob/main/docs/FEED.md", "by": "Softanza", "read": "2026-11-08" }
  ],
  "review_by": "2027-05-08",
  "tags": ["feed", "signature", "supply-chain"]
}
```

## What happened

Radar is Softanza's public watch on AI: it reads developments in AI and judges each one against what Softanza builds.
Its feed is the data file that other programs fetch to show Radar's notices. `docs/FEED.md`, the document that sets
the rules of the feed, has promised since the feed opened that a signature would sit beside each feed file.

A signature works with a pair of keys. The secret key, which only the publisher holds, makes the signature; the public
key, which anyone may hold, checks it. If a single byte of the file changes, the check fails. On 2026-11-08 the
maintainer chose how to sign: an SSH signature, made with the command `ssh-keygen -Y sign`, with a key used for
nothing else. SSH is a common tool for secure connections between computers, and its `ssh-keygen` command can also
sign files. The key lives on the maintainer's machine, outside every repository, and is allowed to sign Radar's feed
and nothing else. This entry announced the change before it was made, as the feed's rules require.

## Why it matters to Softanza

A feed puts text in front of users, so an attacker who could change it would reach those users. Today a reader can
trust the feed only as far as it trusts the address it fetched it from. A signature lets a reader check, with a tool
already installed on most programmers' machines, that the bytes it holds are the bytes Radar's maintainer published,
and refuse anything else.

SSH signatures were chosen for three reasons: nothing has to be installed, one command checks a file, and a
namespace (a label written into the signature, here `radar-feed`) keeps a Radar signature from being taken as a
signature on anything else.

## What we do

- Publish the public key and its fingerprint (a short code computed from the key that names it) in the repository
  and in `docs/FEED.md`, with the command that checks a feed, and sign both feed files at every publication from then
  on.
- A week is published only after the maintainer reads its digest, the weekly summary; the feed is signed at that
  moment, by the maintainer, never by a program that runs on a schedule.
- When signing is in place, correct this entry to say so, with the key's fingerprint.

## Sources

- [The feed contract, version 1](https://github.com/mayouni/stzradar/blob/main/docs/FEED.md), read 2026-11-08.

## Corrections

- 2026-11-08: signing landed the same day. The key, its fingerprint and the command that checks a feed are in
  `docs/FEED.md`, under "The signature"; the public key is `keys/allowed_signers`. The title and the notices now speak
  of the signature as present. The key was first meant to carry a passphrase; the maintainer chose instead a key with
  none, kept on their machine and used only at publish, so that no secret has to be remembered. The text above says
  so.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches and Radar among its areas; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
- 2026-11-09: the tool was renamed from Lookout to Radar, and its repository from `lookout` to `stzradar`; the names, addresses and signature names in this entry follow. Decided by the author.
