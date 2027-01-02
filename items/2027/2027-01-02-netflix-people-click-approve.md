# Netflix puts its agents in a sandbox, and learns that people click "approve"

```json
{
  "id": "2027-01-02-netflix-people-click-approve",
  "date": "2027-01-02",
  "title": "Netflix puts its agents in a sandbox, and learns that people click \"approve\"",
  "kind": "practice",
  "summary": "Netflix lets its developers choose their AI agents, so it protects the place where an agent runs instead of the agent itself. Each agent starts in a closed environment on the developer's own machine, without valid credentials, and a program outside it attaches the agent's identity, applies the rules and records the activity. The technical part went quickly. The rules were harder: when every new access had to be approved, most people simply approved, and the list of what was allowed kept growing. Netflix then gave the rules to one central team, which learns from the activity of all agents.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "developer",
    "maintainer",
    "user"
  ],
  "notice": {
    "developer": "Count the approvals your tool asks for in a day. A question that always receives yes protects little: turn it into a rule, or remove it.",
    "maintainer": "When you let people switch a protection off, ask for the reason and keep it. At Netflix these reasons became the list of repairs.",
    "user": "When an agent asks you to approve something you do not understand, ask what it will change before you say yes."
  },
  "areas": [
    "agents",
    "security"
  ],
  "domains": [
    "agents",
    "security"
  ],
  "concerns": [
    "trust",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Record each request for approval with its answer and the time it took, and report the approvers and the kinds of request that always receive yes.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Isolating, observing and controlling AI agents",
      "url": "https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7",
      "by": "Netflix Technology Blog",
      "read": "2027-01-02"
    },
    {
      "title": "Comment on the article",
      "url": "https://lnkd.in/p/dunqg2uT",
      "by": "Kai Waehner",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "sandbox",
    "approval",
    "agents",
    "netflix",
    "policy"
  ]
}
```

## What happened

On December 14, 2026, five engineers of Netflix described how the company protects the AI agents its developers use. An agent that works for
a developer receives the developer's rights, without the developer's judgment. And each developer may choose the agent and the model.

Netflix calls an agent secure when three things are true: it has its own identity, its activity can be seen across the company, and an important rule
can be applied everywhere at once.

The protection surrounds the agent, whichever it is:

- **A closed environment on the same machine.** It uses what the system offers: bubblewrap on Linux, seatbelt on macOS. A
  separate virtual machine is kept for work of higher risk.
- **No valid credential inside.** A program outside the environment, through which all the traffic passes, attaches the identity of the agent.
- **Rules sent from one place**, as precise as one method and one path of a web service, or the end of the agent.

## What failed, in three attempts

| Attempt | Result |
|---|---|
| Refuse everything, and ask the owner for each exception | Work was interrupted all the time, and most people approved to continue |
| Watch the agent for weeks, then write the rule from what it did | Enough new and legitimate cases remained to interrupt people again |
| Approve a command instead of a network address | Owners found it as hard to decide, and agents used the mechanism unevenly |

Netflix then moved the rules from each team to one central team. It sees the activity of all agents, and applies a rule everywhere when a real risk appears.

One decision worked well from the start. When the protection blocked a task, people could switch it off **and say why**. Most agents stayed protected, and
the reasons became a list of repairs.

## How to read it

- The article gives its lessons **in words, without figures**: the number of requests and the share of approvals are left out.
- The central method has a price. A rule written after a risk appears arrives after the first case. It suits a company that already sees everything
  and keeps credentials outside the agent.
- The advice to keep human approval for high risk comes from Kai Waehner, who comments on the article. It is a reasonable conclusion, and it is theirs.

## Why it matters to Softanza

- **The same structure.** In Softanza, an agent names a credential and the engine attaches it outside the agent; a process can run inside a boundary
  described by its supervisor; rules are judged by code.
- **A different kind of approval.** A person signs one exact plan, listed operation by operation, and the signature serves once. This answers the
  question "what did I approve?". Netflix raises the next one: "did I read it?".
- **That second question can be measured.** Ten requests, ten times yes, two seconds each: this describes a habit, and a tool can say so.

## What it prepares for later

When agents work in a shop, a school or a workshop, the person who approves has customers waiting. Few questions, asked only when the act
is hard to undo, will protect this person better than many. A monthly page could show which questions always received yes, and propose to replace
each one by a rule or to remove it.

## What we do

- Propose to the security desk a record of the requests for approval, with the answer and the time, and a report of the habits it shows.
- Propose that switching a protection off asks for a reason and keeps it.
- Look again by 2027-07-02.

## Sources

- Netflix Technology Blog, [Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7), by Alex Burnos, Ian Haken, Josh Leder, Justice Cassel and Scott Behrens
- Kai Waehner, [comment on the article](https://lnkd.in/p/dunqg2uT)
