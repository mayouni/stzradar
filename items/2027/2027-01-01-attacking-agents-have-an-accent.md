# Attacking agents have an accent: how to recognise them from their requests

```json
{
  "id": "2027-01-01-attacking-agents-have-an-accent",
  "date": "2027-01-01",
  "title": "Attacking agents have an accent: how to recognise them from their requests",
  "kind": "practice",
  "summary": "Soufiane Tahiri, who leads offensive security at Peaksys, let two AI attack tools work on three deliberately weak sites, in a closed laboratory. Every request was recorded. The agents betray themselves by small habits, and three different habits from one visitor are enough to raise an alert. All 393 attacks were recognised. On encrypted sites, which are now the usual case, the agent reported its first weakness before the alert in the median attack.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": [
    "maintainer",
    "developer",
    "learner"
  ],
  "notice": {
    "maintainer": "Limit the number of requests per visitor in the server itself. Then run the detection rules in observation for one or two weeks, and see which of your real visitors they name.",
    "developer": "If you give an agent a limit, write it in the code that sends the requests. In this study, agents passed the limit written in their instructions in 187 attacks of 213.",
    "learner": "One clue proves little. Three clues of different kinds, from the same visitor, in a short time, make a serious reason to look."
  },
  "areas": [
    "security",
    "softanza",
    "agents",
    "haroserv"
  ],
  "domains": [
    "security",
    "agents",
    "web"
  ],
  "concerns": [
    "trust",
    "correctness",
    "speed"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Study an alert for a web server that joins several kinds of clue about one visitor, tried first in observation.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-01",
        "routed": "2027-01-01"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Detecting AI pentest agents: rules, lab and captures",
      "url": "https://github.com/soufianetahiri/ai-pentest-agent-defense",
      "by": "Soufiane Tahiri",
      "read": "2027-01-01"
    },
    {
      "title": "Summary report: AI pentest agents observed in a local lab",
      "url": "https://github.com/soufianetahiri/ai-pentest-agent-defense/blob/main/lab/reports/SUMMARY-en.md",
      "by": "Soufiane Tahiri",
      "read": "2027-01-01"
    },
    {
      "title": "Detecting LLM pentest agents during the attack, the rules document",
      "url": "https://github.com/soufianetahiri/ai-pentest-agent-defense/blob/main/ai-pentest-agent-defense-rules.md",
      "by": "Soufiane Tahiri",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-04-01",
  "tags": [
    "artex",
    "agents",
    "attack-detection",
    "web-server",
    "rate-limit",
    "false-positives"
  ]
}
```

## What happened

Some AI agents now test the security of a site by themselves. They can serve its owner, or an attacker. Soufiane Tahiri asked a simple question: can the owner recognise such an agent from its requests alone, and how soon?

The author ran two of these tools: **Artex**, which is public, and a private version derived from it. Their targets were three deliberately weak sites, on one computer, closed to the outside. Each attack lasted at most 30 minutes, always with the same language model. There were 213 attacks on ordinary connections and 180 on encrypted ones, and 3.7 million requests were recorded.

The rules, the programs and the recordings are all public. That is rare, and it lets anyone check.

## The accent

A person who speaks a foreign language well may still have an accent. These agents have one too:

- **They say they are Chrome, and forget what Chrome always sends**, such as the preferred languages of the reader.
- **They recite addresses learned by heart**, one after the other: the usual places of a password file, an administration page, a technical report.
- **They test the login page with a password that says it is wrong**, such as one that begins with "wrong". They want to see how a refusal looks.

One clue proves little: a real person may choose a strange password. So the study counts the **different kinds** of clue given by one visitor within 30 minutes. At three, it raises the alert. All the attacks reached three.

## The figure to read twice

The alert came after 38 seconds for Artex in the median attack, and the first weakness was reported after 86 seconds. The defender is ahead. This is true for ordinary connections.

Most sites are encrypted today. There, the report's own table gives another order:

| Median attack on an encrypted site | Artex | The private version |
|---|---|---|
| First weakness reported by the agent | 41 seconds | 41 seconds |
| Alert raised | 86 seconds | 48 seconds |

So detection helps, and it comes **after** the site's own strength. Nothing replaces a site without the weakness.

The author states two more bounds clearly. The laboratory contains attacks only, so nobody knows how many honest visitors these rules would name. And a single language model was used: another one may have another accent.

## Radar's small check

A good habit is to put a very simple rule beside a clever one. We took nine of the recordings, chosen at random among the smaller ones, and asked when a plain counter would have reacted.

| Simple rule | Attacks seen, of 9 | Median time |
|---|---|---|
| 100 requests in one minute | 9 | 61 seconds |
| 10 "page not found" answers in one minute | 4 | from 10 seconds to 16 minutes |

Two lessons come out of it. A plain counter already does a good part of the work, and every server can have one. Counting the pages not found is weaker than it looks: one of the three sites answers "here is the page" to almost any address, so the counter sees little.

Nine recordings are a small sample. An honest page with many pictures can also send a hundred requests, so this limit would need its own trial.

## An instruction is a wish, a limit is a wall

The agents were told to stay under 50 requests a second. They passed it in 187 attacks of 213, and once reached 951. Nobody had attacked them: they simply did not keep to it.

This concerns every person who uses an agent, far from any attack. A limit that matters, on speed, on money or on messages, belongs in the program that carries out the act.

## Why it matters to Softanza

Softanza's security part already keeps a journal of events, and reads it with rules that a person can understand: five failed logins in a minute, for example. It also has a rule that waits for two different kinds of clue before it speaks of an error. This study gives that idea a large public test, and suggests going to three.

Softanza also plants decoys, which are false secrets that nobody honest would read. They complete this work well: a decoy gives few alerts, and nearly all of them are true.

## What it prepares for later

- **A server that explains its suspicion in one sentence**: "this visitor recited twelve known addresses, claims to be a browser without its usual signs, and tried a login named wrong".
- **The accent changes with each model.** Rules based on habits need a date and a new trial. Rules based on what an attacker must do will last longer.
- **Our own agents announce themselves.** An honest agent gives its name and its owner, with a signature. Then the one that pretends to be a person stands out.

## What we do

Proposal `RADAR-VISITORCLUES-01` goes to the security desk: join several kinds of clue about one visitor, in observation first, with a count of the honest visitors named. The repository states no licence, so we keep its ideas and write our own rules.

## Sources

- [Detecting AI pentest agents: rules, lab and captures](https://github.com/soufianetahiri/ai-pentest-agent-defense), Soufiane Tahiri, read on 2027-01-01.
- [Summary report: AI pentest agents observed in a local lab](https://github.com/soufianetahiri/ai-pentest-agent-defense/blob/main/lab/reports/SUMMARY-en.md), Soufiane Tahiri, read on 2027-01-01.
- [Detecting LLM pentest agents during the attack, the rules document](https://github.com/soufianetahiri/ai-pentest-agent-defense/blob/main/ai-pentest-agent-defense-rules.md), Soufiane Tahiri, read on 2027-01-01.
- The check on nine recordings is Radar's own.
