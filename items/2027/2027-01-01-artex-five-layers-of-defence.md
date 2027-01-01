# Defending a bank against Artex: begin inside, then guard the door

```json
{
  "id": "2027-01-01-artex-five-layers-of-defence",
  "date": "2027-01-01",
  "title": "Defending a bank against Artex: begin inside, then guard the door",
  "kind": "practice",
  "summary": "Artex is a program in which AI agents attack a computer system by themselves. An article by Yury Niño gives four measures to protect a bank on Google Cloud. They are good, and two of them guard the outer door. Google's own investigators add the essential fact: in several attacks, Artex entered with a real password, already stolen. So the strongest measures are inside: passwords that expire quickly, small rights for each program, a ceiling on powerful actions, and error messages that tell a stranger nothing.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": [
    "developer",
    "maintainer",
    "user"
  ],
  "notice": {
    "developer": "Send a stranger a short error and a reference number. Keep the details in your own log: an attacking agent reads each error and corrects its next try.",
    "maintainer": "Begin with three checks: administration pages reachable from the internet, passwords and keys that never expire, and test systems that share a key with the real one.",
    "user": "Use a passkey or a second proof of identity. Many of these attacks begin with a stolen password."
  },
  "areas": [
    "security",
    "stzlib.security",
    "agents",
    "haroserv"
  ],
  "domains": [
    "security",
    "agents"
  ],
  "concerns": [
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Review what a stranger reads when a request fails, block for a time a visitor who fails too often, and set a ceiling on powerful actions.",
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
      "title": "Defending the Bank against the Artex Threat Being an AppMod Engineer",
      "url": "https://yurynino.medium.com/defending-the-bank-against-the-artex-threat-5d59914b84a0",
      "by": "Yury Niño",
      "read": "2027-01-01"
    },
    {
      "title": "ARTEX and Friends: Enter Agentic Offensive Frameworks",
      "url": "https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks",
      "by": "Google Threat Intelligence Group and Mandiant",
      "read": "2027-01-01"
    },
    {
      "title": "Adaptive Protection overview",
      "url": "https://docs.cloud.google.com/armor/docs/adaptive-protection-overview",
      "by": "Google Cloud",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-04-01",
  "tags": [
    "artex",
    "agents",
    "bank",
    "rate-limit",
    "error-messages",
    "credentials",
    "defence"
  ]
}
```

## What happened

Artex was made to test the security of a system with the owner's permission. Attackers took it. A person gives a goal, and six kinds of agents share the work: look, try, correct, continue.

Yury Niño published, at the end of December 2026, a short guide to protect a bank that runs on Google Cloud. It rests on a longer report by Google's investigators, of October 30, 2026. We read both.

## The four measures of the article

1. **Slow down and ban.** A visitor who asks too often for a sensitive page, such as the login or the payment, is refused for a time.
2. **Learn what is normal.** A tool watches the traffic and warns when it changes.
3. **Separate the test system from the real one.** They share no password, no key and no network path.
4. **Close the machine itself.** The program cannot modify its own files, and it cannot call the internet except where allowed.

The third and the fourth are the strongest: they still work when the attacker is already inside.

## What Google's documents make more precise

**The attacker often has a key.** In several cases, people gave Artex a stolen name and password, and it continued from there. For the outer door, this visitor looks like an employee.

**The second measure watches for floods.** Google's page says that the tool needs at least one hour to learn what is normal, and then reports requests in great number. Full alerts come with the paid edition. An attack of a few well-chosen requests is the work of other measures.

**These agents are fast and noisy.** Google saw 27 actions in 23 seconds, and another attempt that left 240 lines in the log. It can be detected. Detection must then act by itself, because a person reads the alert too late.

## The five layers of Google's report

| Layer | In plain words |
|---|---|
| 1. Administration | The pages that control the system are reachable only from a trusted place. |
| 2. Identities | Keys expire quickly, and each program receives only the rights it needs. |
| 3. Configuration | Fewer weak points, and errors that explain nothing to a stranger. |
| 4. Applications | A ceiling on powerful actions: messages sent, accounts created, data read. |
| 5. Behaviour | An alert when an identity suddenly does much more than usual. |

Two details deserve attention.

- **An error message teaches the attacker.** A person gets tired after ten errors. An agent reads each one and corrects its next try in a second.
- **A normal function can become a weapon.** In one case, Artex used the company's own notification system, and more than 1,300 employees received a test message. Every step was permitted. A simple limit on the number of recipients would have stopped it.

## Why it matters to Softanza

- Softanza can already limit the requests of each visitor and block one for a given time. Its programs can run in a closed room, with the network shut unless it is granted.
- **Attack at machine speed asks for a defence at machine speed.** The limits must be in the program from the first day, and act before a person is called.
- **The ceiling on powerful actions protects against our own agents too.** An honest agent that misunderstands can also write to 1,300 people.

## What it prepares for later

A Softanza agent will one day send messages, place orders and pay invoices for a small company. Each of these actions should declare its ceiling in the same file as its permission: for instance, 20 recipients a day, and a person's yes above that.

## What we do

- RADAR-QUIETERROR-01, to the security desk: errors shown to strangers, a pause for the visitor who fails too often, a ceiling on powerful actions.
- Look again by 2027-04-01.

## Sources

- Yury Niño, [Defending the Bank against the Artex Threat](https://yurynino.medium.com/defending-the-bank-against-the-artex-threat-5d59914b84a0), December 2026.
- Google Threat Intelligence Group and Mandiant, [ARTEX and Friends](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), October 30, 2026.
- Google Cloud, [Adaptive Protection overview](https://docs.cloud.google.com/armor/docs/adaptive-protection-overview).
- Radar's entry on [the day Artex itself was the victim](../2026/2026-12-29-artex-page-gives-orders.md).
