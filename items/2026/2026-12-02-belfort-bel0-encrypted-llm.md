# Belfort's Bel-0: a language model that answers a prompt it cannot read, by fully homomorphic encryption

```json
{
  "id": "2026-12-02-belfort-bel0-encrypted-llm",
  "date": "2026-12-02",
  "title": "Belfort's Bel-0: a language model that answers a prompt it cannot read, by fully homomorphic encryption",
  "kind": "release",
  "summary": "Belfort, a company from the cryptography lab behind AES at KU Leuven, released Bel-0 on 2026-11-30, a research preview of a language model that runs entirely on encrypted data. The prompt is encrypted on the user's device, the server runs Llama 3.1 8B on the encrypted text by fully homomorphic encryption (FHE), and only the key holder can read the answer. On eight NVIDIA B200 GPUs it returns the first token after 4.8 seconds, then 1.7 tokens per second, about 20 times faster than the best academic system, and its chosen tokens differ from the unencrypted model's in 0.028% of cases. At its cheapest an encrypted token costs about 2,000 times more than the same model run unencrypted on a company's own card. The preview takes 128-token prompts and 513 tokens in all, serves one user at a time, and all its users share one secret key, so it is for test data only. Bel-1, a model designed for encryption, is planned for 2027 and a dedicated chip for 2029.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "Belfort names three ways to use AI on sensitive data: run the model in-house, run it in a protected hardware enclave, or compute on encrypted data. Softanza is built on the first: its engine runs models on the user's own machine, and its rules decide which model may see which data. Bel-0 adds a third kind of destination to weigh in those rules, with its own conditions: a key generated on the user's device and a cost about 2,000 times the local one today.",
    "user": "With Bel-0 a server can answer a prompt it never reads. Today it answers short prompts slowly and costs far more than a local model, and it suits batch work such as classifying or summarising documents.",
    "learner": "Fully homomorphic encryption lets a computer add and multiply encrypted numbers and get an encrypted result that decrypts to the right answer, so a server can run a whole model without ever seeing the data. Its cost is speed: every operation on encrypted numbers is far slower."
  },
  "areas": ["softanza"],
  "domains": ["security", "models"],
  "concerns": ["sovereignty", "trust", "cost"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh adding a destination kind, computed under encryption, to the rules that decide which model may see which data, with its conditions (the secret key generated on the user's device, the request's time, address and size still visible to the server, no proof that the server ran the stated model), and look again when Bel-1 serves many users with their own keys", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "stz-business", "do": "use Belfort's own figure as evidence for the local offer: the same model run unencrypted on a company's own card gives about 2,000 times more tokens per dollar than encrypted cloud inference, and keeps the data in the company", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Bel-0 never sees your prompt. It still knows the answer.", "url": "https://belfortlabs.com/blog/bel-0", "by": "Belfort", "read": "2026-12-02"},
    {"title": "Introducing Bel-0: an LLM that runs on encrypted data (results and limitations)", "url": "https://bel.belfortlabs.com/about", "by": "Belfort", "read": "2026-12-02"},
    {"title": "Belfort, encrypted computing at practical speed", "url": "https://belfortlabs.com/", "by": "Belfort", "read": "2026-12-02"}
  ],
  "review_by": "2027-06-01",
  "tags": ["fhe", "homomorphic-encryption", "privacy", "encrypted-inference", "llm", "sovereignty"]
}
```

## What happened

On 2026-11-30 Belfort, a company spun out of COSIC, the KU Leuven cryptography lab behind AES, released Bel-0, a
research preview of a language model that runs entirely on encrypted data.

**How it works.** Fully homomorphic encryption (FHE) lets a computer add and multiply encrypted numbers and obtain an
encrypted result that decrypts to the right answer. Bel-0 uses it to run a whole language model: the prompt is
encrypted on the user's device, the server runs Llama 3.1 8B on the encrypted text without decrypting it, and the
answer comes back encrypted, readable only with the secret key.

**What it achieves today**, on eight NVIDIA B200 GPUs, at a 128-bit security level:

| measure | Bel-0 | best academic system before it |
|---|---|---|
| time to first token | 4.8 s | 20 s |
| generation speed | 1.7 tokens per second | 0.083 tokens per second |
| tokens per dollar | 2,800 | 87 |

Its chosen next token differs from the unencrypted model's in 0.028% of cases, each time between two near-equal
choices. Belfort compares the cost honestly: the same model unencrypted on a company's own RTX PRO 6000 card gives
5.6 million tokens per dollar, 2,000 times more, and runs 52 times faster.

**The preview's scope**, as Belfort states it: prompts up to 128 tokens and 513 tokens in all; one prompt per
conversation; one user at a time; and one secret key shared by every user of the preview, so it is for test data
only. Testers have already run it with their own keys, and each user's evaluation keys take about 45 GB on the
server. Encryption hides what a request says, not its time, address and size, and the server proves nothing about
which model it ran.

**What comes next:** Bel-1 in 2027, a model designed for encrypted computing that serves many users, and Bel-2 in
2029, on Belfort's own chip, aiming to make encrypted AI cheaper than running models in-house. Belfort's eML service
already runs small PyTorch models on encrypted data, an image classifier in 29 milliseconds.

## Why it matters to Softanza

Belfort names three ways to use AI on sensitive data: run the model in-house, run it in a protected hardware enclave
in the cloud, or compute on encrypted data. Softanza is built on the first. Its engine runs language, speech and
vision models on the user's own machine, and its rules decide which model may see which data, and record every run.

Bel-0 makes the third way real for a language model, at a price:

| way | where the data is readable | cost per token, Belfort's figures |
|---|---|---|
| in-house, Softanza's way | only on the user's machine | the reference |
| encrypted cloud, Bel-0 | only on the user's device, with the key | about 2,000 times the in-house cost |

For Softanza this adds a third kind of destination to weigh in its data rules, for the day a task needs a model larger
than the user's machine holds: computed under encryption, with its own conditions, the key made on the user's
device. And Belfort's own figure supports Softanza's local offer: in-house inference keeps the data at home and costs
far less.

## What we do

- Send to Softanza's security desk: weigh "computed under encryption" as a destination kind in the rules on which
  model sees which data, with its conditions, and look again when Bel-1 serves many users with their own keys.
- Send to Softanza's business desk: use the 2,000-times figure as evidence for the local offer.
- Look again by 2027-06-01.

## Sources

- Belfort, [Bel-0 never sees your prompt. It still knows the answer.](https://belfortlabs.com/blog/bel-0), 2026-11-30.
- Belfort, [Introducing Bel-0](https://bel.belfortlabs.com/about), the white paper, chapters on results and
  limitations, read on 2026-12-02.
- Belfort, [home page and technology](https://belfortlabs.com/).
