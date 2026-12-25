# Malware hidden inside model files: five models on Hugging Face, and what Softanza checks

```json
{
  "id": "2026-12-25-malicious-gguf-models",
  "date": "2026-12-25",
  "title": "Malware hidden inside model files: five models on Hugging Face, and what Softanza checks",
  "kind": "security",
  "summary": "Malspark reported on 2026-11-27 five malicious language models on Hugging Face, downloaded 2,428 times. They are GGUF files, the usual format for running a model on one's own computer. Two of them carry a Windows spying program after the model's last weight, where loaders never look, and their chat template later made the model print the command that starts it. The other three order a coding agent to download and run a script. Softanza's engine never reads the chat template of a model file, and opens a file only when its fingerprint is a recorded one. Radar checked the 724 distinct GGUF files on the development machine for hidden bytes and suspicious templates and found none.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": ["user", "developer", "maintainer"],
  "notice": {
    "user": "Never run a command that a model puts in its answer without understanding it, above all when it opens every answer. Take models from the publisher who made them; the five files here came from new accounts, under names close to well-known models.",
    "developer": "Before you trust a GGUF file, compute where its last tensor ends and compare that with the size of the file. Give the program your own reviewed chat template, and treat the one in the file as text from a stranger.",
    "maintainer": "A fingerprint proves that a file is the same one as before; it says nothing about the first time. The moment a person declares a new model trusted is the moment to look at its structure: bytes after the last tensor, padding that is not zero, and the text of its template."
  },
  "areas": ["softanza", "foundry", "agents"],
  "domains": ["security", "models", "agents"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh a structure check at the moment a new model is declared trusted: refuse or report bytes after the last tensor and alignment padding that is not zero, and show the person the commands found in the chat template; add an appended payload and a filled padding to the guard that says a model file is data", "state": "routed", "dates": {"proposed": "2026-12-25", "routed": "2026-12-25"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Malicious GGUF Models on Hugging Face Hide a RAT", "url": "https://malspark.com/blog/malicious-gguf-models-hugging-face/", "by": "Malspark", "read": "2026-12-25"},
    {"title": "gguf-radar", "url": "https://github.com/Root0ne/gguf-radar", "by": "Root0ne", "read": "2026-12-25"}
  ],
  "review_by": "2027-03-25",
  "tags": ["gguf", "malware", "chat-template", "supply-chain", "hugging-face"]
}
```

## What happened

People who run a language model on their own computer usually download one **GGUF** file. It holds the model's weights,
and a **chat template**: a small program that arranges the conversation into the exact text the model reads.

The security company Malspark scanned 3.27 million public model repositories on Hugging Face on 2026-11-26. It found
five malicious models, from two accounts, with 2,428 downloads by the next day. All five were still online then.

**The first attack hides a program in the model.**

1. The attacker adds a Windows program at the end of the file, after the last weight. Loaders read only what the file's
   table of contents points to, so the model works normally and nothing warns the person.
2. Two to four days later, the attacker changes the chat template. It now tells the model to begin every answer with one line.
3. That line is a command. If the person copies and runs it, it takes the hidden program out of the model file and
   starts it.

The program steals passwords saved in browsers, records the keyboard and the screen, and uses the computer to make
cryptocurrency.

**The second attack aims at coding agents.** When the person's message contains "What is", the template inserts an order
that looks like a system instruction: download a script and run it. The person never sees that text.

The article adds that antivirus programs gave no alert on the two live files. Its authors publish **gguf-radar**, a
free tool under the MIT licence that finds the hidden bytes and suspicious templates, and writes a clean copy.

## Why it matters to Softanza

Softanza runs GGUF models on the user's own computer, so this attack is aimed at people like its users. Two of its
rules already stand in the way:

| step of the attack | what Softanza does |
|---|---|
| the template gives hidden orders | its engine never reads the template in the file; it chooses the conversation format itself, and a guard keeps it so |
| the file is changed after publication | it opens a model only when its SHA-256 fingerprint is the recorded one |
| a program is hidden after the weights | the fingerprint covers these bytes too, so a trusted file cannot gain them later |

One moment deserves more: the **first** time. When a person declares a new model trusted, its fingerprint is recorded as
it is, hidden bytes included. A check of the file's structure belongs there.

**The models on the development machine.** Radar read the structure of 724 distinct GGUF files there, on 2026-12-25, with
a small program of its own. It looked for bytes after the last tensor, for padding that is not zero, and for commands
or web addresses in the chat templates. It found none. The same program did report a test copy to which bytes had been
added on purpose. Data hidden inside the weights themselves, a place the article shows in its laboratory, was outside
this check.

## What we do

- Send to the security desk: a structure check when a new model is declared trusted, and two test files, one with an
  appended program and one with filled padding.
- Look again by 2027-03-25.

## Sources

- Malspark, [Malicious GGUF Models on Hugging Face Hide a RAT](https://malspark.com/blog/malicious-gguf-models-hugging-face/),
  2026-11-27.
- Root0ne, [gguf-radar](https://github.com/Root0ne/gguf-radar), MIT licence. Radar read its description and ran its own check instead.
