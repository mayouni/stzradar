# NVIDIA FLARE 2.9.1 admits a site to shared training only after its hardware and software match what all parties approved; Softanza's federation learns the admission rule

```json
{
  "id": "2026-11-14-nvidia-flare-confidential",
  "date": "2026-11-14",
  "updated": "2026-11-30",
  "title": "NVIDIA FLARE 2.9.1 admits a site to shared training only after its hardware and software match what all parties approved; Softanza's federation learns the admission rule",
  "kind": "release",
  "summary": "NVIDIA FLARE 2.9.1, released on November 12, 2026 under the Apache-2.0 licence, is a framework for federated learning, in which several organisations train one model together while each keeps its own data. It adds confidential computing as an optional technical preview: training runs in machines whose memory the processor keeps encrypted, so that even the site's own administrator cannot read it. These confidential virtual machines or containers run on Intel TDX or AMD SEV-SNP processors, with or without NVIDIA confidential GPUs, on a site's own servers, on Kubernetes or on Azure, all in one federation. The application's image, code, configuration and secrets sit in an encrypted vault. Its key is released by the Trustee key broker only after the machine's measurements at start-up match approved reference values. Sites then check each other's evidence when they register and again on a period; a site that fails is refused or quarantined, set apart from the work.",
  "stance": "learn",
  "relevance": "low",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Two decisions protect a computation shared by several parties. The key that opens the workload is released only to a machine whose measurements match an approved list. And each participant checks the others' evidence when they join and again while they run. A valid proof says which code runs; it says nothing about whether that code is safe.",
    "maintainer": "Softanza's compute federation, a group of machines that serve each other's calls, admits a host by its name, its address and the services it offers, then governs, signs and encrypts each call. The admission rule adds what the host runs: its engine build and the hashes (short fingerprints) of its model files, compared with a list every party approved. The check is made at joining and on a period, and each refusal is written to the security ledger, Softanza's record of security events."
  },
  "areas": ["softanza"],
  "domains": ["security", "models"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    { "area": "stzlib.security", "do": "give the compute federation an admission rule: a joining host presents a signed statement of the engine build and the model hashes (fingerprints of the model files) it runs; the federation compares it with an approved reference list, repeats the check on a period, retires a host whose statement stops matching, and writes each refusal to the security ledger; the rule's own text states that the host declares the statement itself and that evidence signed by the hardware is the stronger form", "state": "done", "dates": { "proposed": "2026-11-14", "routed": "2026-11-14", "done": "2026-11-14" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "NVIDIA FLARE 2.9.1 release notes", "url": "https://nvflare.readthedocs.io/en/2.9.1/release_notes/flare_291.html", "by": "NVIDIA", "read": "2026-11-14" },
    { "title": "NVIDIA FLARE: confidential computing architecture", "url": "https://nvflare.readthedocs.io/en/2.9.1/user_guide/confidential_computing/architecture.html", "by": "NVIDIA", "read": "2026-11-14" },
    { "title": "Release 2.9.1: Confidential computing and security enhancements", "url": "https://github.com/NVIDIA/NVFlare/releases/tag/2.9.1", "by": "NVIDIA", "read": "2026-11-14" },
    { "title": "NVIDIA Confidential Computing", "url": "https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/", "by": "NVIDIA", "read": "2026-11-14" }
  ],
  "review_by": "2027-02-14",
  "tags": ["nvidia", "flare", "federated-learning", "confidential-computing", "attestation", "trustee"]
}
```

## What happened

NVIDIA released FLARE 2.9.1 on November 12, 2026. FLARE is a framework, published under the Apache-2.0 licence, for
federated learning: several organisations train one model together while each keeps its own data on its own
machines. Two questions slow such projects. Is my model safe at a partner's site? Does every site run the code we
agreed on? Version 2.9.1 answers both with confidential computing, offered as an optional technical preview (a
feature released for trial).

In confidential computing, the processor keeps a machine's memory encrypted and can sign a report of what the machine
started, so that even the site's own administrator cannot read the work or change it unseen. Training runs inside a
confidential virtual machine (a computer simulated in software) or a confidential container (a packaged environment
for one program). It runs on processors with Intel TDX or AMD SEV-SNP, the two makers' versions of this protection,
with the processor alone or together with NVIDIA confidential GPUs. One set-up interface covers three ways to deploy:
a site's own servers, Kubernetes (a system that runs containers across many machines), and Azure (Microsoft's cloud
service). One federation can mix all three.

The design separates two decisions.

- **The release of a key.** The application's image, code, configuration and secrets are sealed in an encrypted
  vault. They are kept apart from a general virtual machine, which is measured once for each kind of processor and
  GPU. When a machine starts, it records a measurement, a hash (a short fingerprint) of each piece it loads. The
  Trustee services, an open-source verifier and key broker, hold the approved values of these measurements. They
  release the vault's key only when the machine's measurements match.
- **The check between participants.** Each side checks the other's evidence; this check is called attestation. The
  server refuses a client whose evidence fails when it registers. A client that rejects the server's evidence exits.
  Running work is checked again on a period, and quarantined, set apart from the work, if it fails.

The documentation states in its own words what the guarantee covers: confidential computing shows which code runs.
Whether that code is safe, whether a model's outputs stay private, and whether the service stays available are
separate questions. The only performance figure is on NVIDIA's own page on confidential computing, which names its
Rubin, Blackwell and Hopper GPUs and reports up to 98% of the performance of a deployment without this protection;
that figure is NVIDIA's.

The same release ties each administrative request to its caller, its route and its job, and keeps the paths of model
checkpoints (saved copies of a model during training) inside the application's directory.

## Why it matters to Softanza

Softanza has a compute federation: a group of machines that serve each other's calls. Hosts join a named group
(Softanza calls it a constellation) with their address and the services they offer. Each call is found, cleared by a
bond (an agreement between the parties) and by governance rules, signed, carried over mutual TLS (an encrypted
connection where both sides prove who they are), and written in the security ledger, Softanza's record of security
events, when it is refused. Softanza also has an attestation that seals a ledger, so that an auditor can verify who
exported it and that no record changed.

FLARE shows the rule that decides who may enter such a federation: a host is admitted for what it runs, as well as
for who it is. The approved list is a shared, signed object. The check is made at joining and repeated. A failure has
one defined outcome. Softanza's parts already name each of these: a model is known by the hash of its file, the
federation can retire a host and bring it back, and a refusal is a line in the ledger. Joined together, they give a
designer a federation whose members can show each other which engine and which models answer a call.

## What we do

- Send to the security part of Softanza's library an admission rule for the compute federation: a signed statement
  of what a host runs, compared with an approved list at joining and on a period.
- Look again by 2027-02-14.

## Sources

- NVIDIA, [FLARE 2.9.1 release notes](https://nvflare.readthedocs.io/en/2.9.1/release_notes/flare_291.html) and
  [confidential computing architecture](https://nvflare.readthedocs.io/en/2.9.1/user_guide/confidential_computing/architecture.html),
  read 2026-11-14.
- NVIDIA, [Release 2.9.1 on GitHub](https://github.com/NVIDIA/NVFlare/releases/tag/2.9.1), November 12, 2026.
- NVIDIA, [Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/),
  read 2026-11-14. The 98% figure is NVIDIA's own.

## Corrections

- 2026-11-14: the admission rule is built in Softanza's security module. A host joins a federation when its
  statement is signed with its own key and matches a reference list that an approver signed. The statement holds the
  digest (fingerprint) of the engine build, the SHA-256 hash of each model the host serves, and a one-time challenge,
  a random value that makes each statement usable only once. A host with one changed byte in a model is refused at
  joining, a host changed after joining is retired at the next check, and a replayed statement (an old one sent
  again) is refused. Admission and the repeated check take 0.76 ms each. The statement is marked as declared by the
  host, and the threat model, the document that lists the attacks the design guards against, states that evidence
  from the hardware takes the same place.
