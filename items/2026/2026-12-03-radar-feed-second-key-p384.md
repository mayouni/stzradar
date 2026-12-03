# Radar's feed gains a second signature, by a P-384 key, beside the Ed25519 one

```json
{
  "id": "2026-12-03-radar-feed-second-key-p384",
  "date": "2026-12-03",
  "title": "Radar's feed gains a second signature, by a P-384 key, beside the Ed25519 one",
  "kind": "security",
  "summary": "From 2026-12-03 every Radar feed file carries two SSH signatures: the Ed25519 signature it has carried since 2026-11-08, and a second one by an ECDSA key on the P-384 curve, fingerprint SHA256:jVLKZb6lhfUfpfa03hE5mcWqOS3lAk97Ez2dvtvh0OM, in feed/index.json.p384.sig and feed/feed.json.p384.sig. The new public key is listed in keys/allowed_signers beside the old one, valid from 2026-12-03, and alone in keys/allowed_signers.p384. The change follows the NSA advisory of 2026-12-02, whose inventory leaves out EdDSA and keeps P-384 as a stopgap. Both keys sign every publication while the bar and the site move to the P-384 signature; the Ed25519 key's last day will be announced as an entry.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "A reader that checks Radar's feed keeps working unchanged: the Ed25519 signatures are still published. To check the new one, pin the P-384 fingerprint and verify the .p384.sig files against keys/allowed_signers.p384, which holds that key alone.",
    "user": "Radar's feed is now signed twice, once with a key on a curve the NSA advisory keeps as a stopgap, so an application can check that the notices came from Radar.",
    "learner": "Rotating a signing key means signing with the old and the new key side by side for a while, publishing both public keys, and retiring the old one only after every reader checks the new signature."
  },
  "areas": ["radar"],
  "domains": ["security"],
  "concerns": ["trust"],
  "actions": [
    {"area": "radar", "do": "sign every feed file with a second key, ECDSA on P-384, beside the Ed25519 key; publish the public key beside the old one and alone in its own file; check both signatures before every push", "state": "done", "dates": {"proposed": "2026-12-03", "done": "2026-12-03"}},
    {"area": "radar", "do": "move the bar and the site to check the P-384 signature through the browser's Web Crypto, then announce the Ed25519 key's last day as an entry and write it in keys/allowed_signers", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "The signature (Radar's feed contract)", "url": "https://github.com/mayouni/stzradar/blob/main/docs/FEED.md#the-signature", "by": "Radar", "read": "2026-12-03"},
    {"title": "What to make of the NSA advisory", "url": "https://words.filippo.io/nsa-advisory/", "by": "Filippo Valsorda", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["radar", "signature", "key-rotation", "p-384", "post-quantum"]
}
```

## What happened

From 2026-12-03 every file of Radar's feed carries two SSH signatures, made with `ssh-keygen -Y sign` in the namespace
`radar-feed` for the principal `feed@radar`:

| | first key | second key |
|---|---|---|
| algorithm | Ed25519 | ECDSA on the P-384 curve |
| fingerprint | `SHA256:ZUij0xoxJIIEwH3AV5xrDXkJLuEklao7pUVhTxCs49I` | `SHA256:jVLKZb6lhfUfpfa03hE5mcWqOS3lAk97Ez2dvtvh0OM` |
| signature files | `feed/index.json.sig`, `feed/feed.json.sig` | `feed/index.json.p384.sig`, `feed/feed.json.p384.sig` |
| valid | from 2026-11-08 | from 2026-12-03 |

The new public key is listed in `keys/allowed_signers` beside the old one, valid from 2026-12-03, and alone in
`keys/allowed_signers.p384`, so that a check of the second signature accepts that key and no other. Radar's own check,
`haro tools/feed.haro verify`, now verifies all four signatures before every push.

## Why it matters

The NSA advisory of 2026-12-02 (Radar's entry `2026-12-03-post-quantum-now`) asks for an inventory that flags EdDSA,
the family of Ed25519, and keeps P-384 as a stopgap until post-quantum signatures are available. Radar's feed is what
applications check before they show a notice, so its signature moves first.

Readers keep working: the Ed25519 signatures are still published. Both keys sign every publication while the bar and
the site move to the P-384 signature, which browsers check natively through Web Crypto. Then the Ed25519 key's last
day is announced as an entry and written in `keys/allowed_signers`. When OpenSSH signs with ML-DSA, a post-quantum key
follows the same way.

## Check it

```sh
curl -sO https://raw.githubusercontent.com/mayouni/stzradar/main/feed/index.json
curl -sO https://raw.githubusercontent.com/mayouni/stzradar/main/feed/index.json.p384.sig
curl -sO https://raw.githubusercontent.com/mayouni/stzradar/main/keys/allowed_signers.p384
ssh-keygen -Y verify -f allowed_signers.p384 -I feed@radar -n radar-feed -s index.json.p384.sig < index.json
```

## What we do

- Done: both keys sign the feed, and Radar's check verifies all four signatures.
- Next: the bar and the site check the P-384 signature; then the Ed25519 key's last day is announced.

## Sources

- Radar, [the feed contract, "The signature"](https://github.com/mayouni/stzradar/blob/main/docs/FEED.md#the-signature).
- Filippo Valsorda, [What to make of the NSA advisory](https://words.filippo.io/nsa-advisory/), 2026-12-02.
