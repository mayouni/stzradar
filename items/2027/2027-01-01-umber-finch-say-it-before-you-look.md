# Umber Finch: a program says what it looks at, before it looks

```json
{
  "id": "2027-01-01-umber-finch-say-it-before-you-look",
  "date": "2027-01-01",
  "title": "Umber Finch: a program says what it looks at, before it looks",
  "kind": "security",
  "summary": "In December 2026, the Claude Desktop application carried a locked file named Umber Finch. On some personal accounts, Anthropic's server sent the key, and the file then examined the computer: its identifiers, its antivirus, its disk encryption, its network. Anthropic says this was a test against fraud, has stopped it, and is deleting the data. The lesson for anyone who makes software is simple: tell the person before you look.",
  "stance": "learn",
  "relevance": "high",
  "level": "action",
  "audiences": [
    "user",
    "developer",
    "maintainer"
  ],
  "notice": {
    "user": "If you use Claude Desktop, install its latest version, then restart it. On a phone, install the next update of the application too.",
    "developer": "Write, on one page, each thing your program reads on a person's computer and each thing that leaves it. Publish that page before the version that does it.",
    "maintainer": "Look inside what you install for files that nobody can read. Ask the publisher what each one does, and when its key arrives."
  },
  "areas": [
    "security",
    "softanza",
    "aicha",
    "harobanda",
    "agents"
  ],
  "domains": [
    "security",
    "society",
    "devices"
  ],
  "concerns": [
    "trust",
    "sovereignty",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "Study a stricter reading of everything that arrives inside an agent's skill.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-01",
        "routed": "2027-01-01"
      }
    },
    {
      "area": "softanza",
      "do": "Weigh one common page for each product: what it reads on the machine, what leaves it, and why.",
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
      "title": "Umber Finch: What Claude Could See",
      "url": "https://symbioticarc.substack.com/p/umber-finch-what-claude-could-see",
      "by": "Eric Davis, Symbiotic Arc",
      "read": "2027-01-01"
    },
    {
      "title": "Removing a fraud prevention test from Claude",
      "url": "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude",
      "by": "Anthropic",
      "read": "2027-01-01"
    },
    {
      "title": "Chat titles and location data erroneously shared with our fraud prevention provider",
      "url": "https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider",
      "by": "Anthropic",
      "read": "2027-01-01"
    },
    {
      "title": "Analysis of Claude Desktop for macOS",
      "url": "https://objective-see.org/blog/blog_0x8B.html",
      "by": "Patrick Wardle, Objective-See",
      "read": "2027-01-01"
    },
    {
      "title": "An interactive map of the fields of Umber Finch",
      "url": "https://symbolic.software/blog/2026-12-29-umber-finch/",
      "by": "Symbolic Software",
      "read": "2027-01-01"
    },
    {
      "title": "umber-finch-check, a reader of the traces left on a computer",
      "url": "https://github.com/LayoutXML/Umber-Finch-check",
      "by": "Rokas (LayoutXML)",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-02-01",
  "tags": [
    "anthropic",
    "claude-desktop",
    "privacy",
    "fingerprinting",
    "transparency",
    "consent",
    "fraud"
  ]
}
```

*Radar is prepared with the help of Claude, a model made by Anthropic, the company this entry is about. We therefore rely on what Anthropic itself published and on what independent researchers showed, and we say which is which.*

## What happened

**A locked file.** Some versions of the Claude Desktop application of December 2026 contained an encrypted file, named Umber Finch. Encrypted means that nobody can read it without a key. The key stayed on Anthropic's server. For some accounts, the server sent it, and the program inside then examined the computer.

On Christmas night, a programmer known as LiteLoaderCC noticed the exchange, studied it, and published the account. Others checked it on Windows and on a Mac.

**What Anthropic says.** It was a test against people who create accounts in bulk and resell them. It ran from December 15 to 27, on fewer than one in ten personal accounts that used the application. It collected identifiers of the machine, turned into codes before they were sent, and also the hardware, the antivirus and disk encryption status, the network type, and the presence of certain tools. It did not read conversations, documents or anything typed. Anthropic also admits that "this code was broader than the test required". The test is stopped, the code is removed, and the data is being deleted, except where the law requires keeping it.

**What the researchers add.** Symbolic Software counted 185 possible pieces of information in the program, over the three systems. This is what the code *could* read; what was really sent for each person is another question. Patrick Wardle, who studies Mac security, found that it could count key presses for five seconds, without seeing which keys. He would not call it spyware in the usual sense, and he finds the explanation about fraud plausible. He still wants to know what was asked from his own Mac.

**What Eric Davis adds.** He looked for an announcement made to users before the test, and found none. He also compared with other products, and found none that joined a locked program, a key sent later, and an examination of the computer's protections.

## A second announcement

A page that Anthropic updated on January 1, 2027 tells of another fact. The titles of conversations, projects and artifacts were sent by mistake to **Sift**, a company that detects fraud for it. This lasted from June 2024 to December 2026, for the web and desktop applications, on all plans. A title is often a short summary, and it can repeat the words of a request. In limited cases, the location of a phone was shared as well.

Whole conversations were not sent. Anthropic says that Sift is deleting the data.

Two complaints were filed in a court in California on December 30. The judges have everything still to decide.

## What each of us can do

1. Update Claude Desktop, then restart it. Anthropic names version 20.3155.2 or later on the ordinary channel.
2. Write no secret in the title of a conversation. This is a good habit with any online service.
3. If you want to know what was collected about you, ask in writing. Anthropic's privacy policy gives the address.

Finding a file with this name on a computer does not prove that the examination took place. Anthropic says so, and the author of an independent checking tool explains it in the same way.

## The lesson, beyond one company

Fighting fraud is legitimate. A company may also keep the exact rules of its fight to itself, because a cheater would use them. But two things are different:

| It may stay private | It must be said |
|---|---|
| how the signs are combined to recognise a cheater | which things are read on the person's machine |
| at which point an account is examined | that an examination takes place, and when |

The silence cost more than the announcement would have. A sentence in the release notes gives nothing useful to a cheater. Its absence makes honest people wonder what else is there.

There is a second lesson, about code. The program carried a text in English saying that describing it would help criminals. Several readers think that it was addressed to the AI assistants that people use to study a program. The reason for it is not established. But the situation is new and general: **a file can now try to persuade the one who examines it.** A reviewer, human or machine, reads such a text as one more thing to report, never as an instruction.

## Why it matters to Softanza

Softanza's promise is that a person's data stays with them. This case shows that the promise must be visible, and checkable by someone who does not trust us. Three rules follow from it, and we propose them to every desk:

- **No locked code.** Each file that a product installs has a name, a purpose and a public source.
- **The list before the act.** A product writes what it reads, and what leaves the machine, before the version that does it.
- **A program that states its doors.** Haro, our language, lets a program show which parts of the machine it reaches: files, network, clock. A page written from that answer would be worth more than a promise written by hand.

## What it prepares for later

- **A "what I look at" page made by the machine.** Each product produces it from its own code, and the test of a new version fails when the page and the code disagree.
- **A box on a customer's site that can be questioned.** The owner asks "what left this box yesterday?" and receives a list.
- **Fraud without spying.** When Softanza sells a licence, it checks a signature, and leaves the customer's computer alone.

## What we do

Two proposals leave today. `RADAR-LOCKEDFILE-01` asks the security desk for a stricter reading of what arrives inside an agent's skill. `RADAR-SAYSFIRST-01` asks Central to weigh one common page for every product: what it reads, what leaves, and why. We read the subject again by February 1, because the facts are recent and may change.

## Sources

- [Umber Finch: What Claude Could See](https://symbioticarc.substack.com/p/umber-finch-what-claude-could-see), Eric Davis, Symbiotic Arc, read on 2027-01-01.
- [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), Anthropic, read on 2027-01-01.
- [Chat titles and location data erroneously shared with our fraud prevention provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider), Anthropic, read on 2027-01-01.
- [Analysis of Claude Desktop for macOS](https://objective-see.org/blog/blog_0x8B.html), Patrick Wardle, Objective-See, read on 2027-01-01.
- [An interactive map of the fields of Umber Finch](https://symbolic.software/blog/2026-12-29-umber-finch/), Symbolic Software, read on 2027-01-01.
- [umber-finch-check, a reader of the traces left on a computer](https://github.com/LayoutXML/Umber-Finch-check), Rokas (LayoutXML), read on 2027-01-01.
