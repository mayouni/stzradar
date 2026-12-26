# Alderson: a small attack detector, and which model earned its score

```json
{
  "id": "2026-12-26-alderson-attack-detector",
  "date": "2026-12-26",
  "title": "Alderson: a small attack detector, and which model earned its score",
  "kind": "release",
  "summary": "On 2026-12-23 Divergent Laboratories released Alderson, an open model that reads web requests, cloud records and host records, and flags attackers. It is small: about 35 MB of weights, running on an ordinary processor in the owner's own servers. Its headline is 99.6% on the SOCBench Detection test with zero false alarms. The project's own method page, published two days later, explains that a different version of the model, trained on SOCBench data, earned that score; the version people download reads other kinds of records and detects none of the attacks in that test. On the kinds of traffic it is made for, the released model catches between 65% and 100% of attackers, with zero false alarms in the authors' tests. On attack recordings from sources kept out of training, a rule that only counts connections did better than the neural model.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's own detections already judge an identity against its own history. If a learned detector is ever weighed beside them, compare it first with a plain count and a classic statistical model, on recordings from sources it never saw.",
    "developer": "Before trusting a model's score, check that the file you download is the one that was tested. Then run it beside your existing protection, in observation only, and read what it would have blocked.",
    "user": "A detector that runs on your own servers keeps your records at home. The authors call this version a research preview and advise watching its verdicts before letting it block anyone.",
    "learner": "Zero false alarms in a test has a size. With 543 harmless cases and none flagged, the true rate can still be as high as about 1 in 180. With 21,645 cases, it can be about 1 in 7,200."
  },
  "areas": ["softanza", "security", "agents"],
  "domains": ["security", "models"],
  "concerns": ["trust", "correctness", "sovereignty"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "SOCBench Detection Evaluation Methodology, in the Alderson repository", "url": "https://github.com/divergentlabsxyz/alderson/blob/main/evals/SOCBENCH.md", "by": "Divergent Laboratories", "read": "2026-12-26"},
    {"title": "Alderson, the repository", "url": "https://github.com/divergentlabsxyz/alderson", "by": "Divergent Laboratories", "read": "2026-12-26"},
    {"title": "Alderson v1, the model page", "url": "https://huggingface.co/divergentlabs/alderson", "by": "Divergent Laboratories", "read": "2026-12-26"},
    {"title": "Alderson reaches 99.6% balanced accuracy on SOCBench Detection", "url": "https://www.tryelliot.app/blog/introducing-alderson/", "by": "Nick Vernij, Elliot", "read": "2026-12-26"}
  ],
  "review_by": "2027-06-26",
  "tags": ["attack-detection", "small-models", "benchmarks", "false-positives", "local-first"]
}
```

## What happened

Alderson watches a server's activity and gives each client a level of suspicion. It keeps a summary of 2 KB for each
client, so a new request is judged together with what the same client did before. The authors say why from their own
decoy servers: one scanner claimed to be four different browsers in under eight seconds, always from the same address.
Request by request it looked varied; grouped by address, the pattern was plain.

It runs on an ordinary processor, in about 1.6 thousandths of a second for one request on the authors' Apple M5 Pro, and
the records stay on the owner's servers. Code and weights are under the Apache 2.0 licence.

**The headline score belongs to another version.** SOCBench Detection is made of network flows: summaries of who
connected to whom, and how much was sent. The released model reads web, cloud and host records. The project's method
page states that the released model catches 0% of the attacks on SOCBench, and that the 99.6% comes from a version with
the same design trained on SOCBench data. The launch article and the model page, as read on 2026-12-26, give the score
without this distinction.

**The same page compares with simple methods.** Balanced accuracy is the average of two shares: attacks caught, and
harmless cases left alone.

| method | test cases from the same sources as training | attack recordings from other sources |
|---|---|---|
| a rule: more than 7 connections | 96.4% | 96.0% |
| a classic model on word counts (LightGBM) | 99.9% | 92.2% |
| Alderson's design, trained on SOCBench | 99.6% | 75.3% |

On the other sources, Alderson's design kept its zero false alarms and caught 50.6% of the attacks. The simple rule
caught far more, and wrongly flagged 6% of the harmless cases.

**The released model on its own kinds of traffic**, in the authors' tests:

| records | attackers caught | false alarms |
|---|---|---|
| web requests, live | 100% | 0% |
| web requests, kept out of training | 84% | 0% |
| host | 82% | 0% |
| cloud | 65% | 0% |

**Automatic blocking follows written rules.** In the code Radar read, a request is blocked automatically when it matches
a written pattern of attack, such as a database command inside a web address. The model's own suspicion raises an alert
for a person. So the zero false blocks counted over 21,645 web requests describe the written rules. In the two days after
the release, the authors corrected cases where harmless text containing database words, and harmless addresses, were
blocked.

The authors deserve credit for the method page: they published the figures that reduce their own headline.

## Why it matters to Softanza

**Ask which file was tested.** A design, a version trained for a test and the file offered for download are three
things. A score belongs to one of them.

**Put a simple rule beside every model.** The rule that counts connections shows how much of the test a count can
answer. A learned model earns its place by what it adds to that, on sources it never saw.

**Written rules block, the model alerts.** This is a sound division: a rule can be read and corrected the same day, as
happened here. Softanza's detections follow the same line, with rules a person can read, and one that compares an
identity with its own past.

## What we do

- Keep the entry as an example for reading security scores.
- Look again by 2027-06-26, for tests by others on the released model.

## Sources

- Divergent Laboratories, [the SOCBench method page](https://github.com/divergentlabsxyz/alderson/blob/main/evals/SOCBENCH.md),
  [the repository](https://github.com/divergentlabsxyz/alderson) and
  [the model page](https://huggingface.co/divergentlabs/alderson). The figures are the authors' own.
- Nick Vernij, [the launch article](https://www.tryelliot.app/blog/introducing-alderson/), 2026-12-23.
- The rates in the learner's notice are Radar's calculation, at 95% confidence.
