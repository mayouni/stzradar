# A 26-year-old hole in Linux: one name forgotten in a list

```json
{
  "id": "2027-01-01-glibc-the-forgotten-name-in-a-list",
  "date": "2027-01-01",
  "title": "A 26-year-old hole in Linux: one name forgotten in a list",
  "kind": "security",
  "summary": "On most Linux systems, a person with an ordinary account could become the administrator without a password. AI agents of the company Wakefield found it in glibc, the basic library that almost every Linux program uses, and the repair is available since December 8, 2026. The cause is small: glibc keeps a list of settings that a powerful program must ignore, and one name, OUTPUT_CHARSET, was absent from it since 1999. Two changes of 2020, each correct alone, made the omission dangerous. Alpine and the other systems built on musl are safe, and so is Harobanda. Two lessons stay: write what is permitted, because a list of what is forbidden always misses a name; and test the error messages of a program in another language.",
  "stance": "defend",
  "relevance": "medium",
  "level": "action",
  "audiences": [
    "developer",
    "user",
    "maintainer"
  ],
  "notice": {
    "developer": "When you start another program, give it only the settings it needs, by name. Avoid passing everything and removing the dangerous ones.",
    "user": "If you use Linux, install the updates of your system today. On Ubuntu, versions 22.04 and later have the repair.",
    "maintainer": "Search your servers for glibc older than the repaired version of your system. Begin with machines where several people or services have an account, and with the official PostgreSQL container images."
  },
  "areas": [
    "security",
    "testoor",
    "harobanda",
    "stzlib.security"
  ],
  "domains": [
    "security",
    "code"
  ],
  "concerns": [
    "trust",
    "correctness"
  ],
  "actions": [
    {
      "area": "testoor",
      "do": "Consider a family of tests that runs a command's error messages under another language and an unusual character set.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-01",
        "routed": "2027-01-01"
      }
    },
    {
      "area": "stzlib.security",
      "do": "Keep the environment given to a started program as a list of permitted names, and make that list the usual way.",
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
      "title": "A 26-year-old glibc bug gives you root without a password",
      "url": "https://wakefield.co/research/glibc-local-privilege-escalation",
      "by": "Yigit Colakoglu, Toon Kling, Ozgun Kultekin, Taha Biyikli, Wakefield",
      "read": "2027-01-01"
    },
    {
      "title": "CVE-2026-136270",
      "url": "https://ubuntu.com/security/CVE-2026-136270",
      "by": "Ubuntu",
      "read": "2027-01-01"
    },
    {
      "title": "CVE-2026-136270",
      "url": "https://security-tracker.debian.org/tracker/CVE-2026-136270",
      "by": "Debian",
      "read": "2027-01-01"
    },
    {
      "title": "AI agents find a 26-year-old Linux flaw that gives any user full control",
      "url": "https://thenextweb.com/news/glibc-flaw-ai-agents-linux-wakefield",
      "by": "Ana Maria Constantin, The Next Web",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-07-01",
  "tags": [
    "linux",
    "glibc",
    "privilege-escalation",
    "ai-agents",
    "environment",
    "locale",
    "cve-2026-136270"
  ]
}
```

## What happened

On Linux, the command `su` lets a person become the administrator, after the password. The company Wakefield showed that an ordinary user could get there **before the password is asked**. Its AI agents found the way
in November 2026, in glibc, the library of basic code under almost every Linux program. The repair came on December 8, and the details on December 29.

The attacker needs an account on the machine first. So the danger is greatest where many people or services share one computer, and after another attack has already opened a small door.

## How one name was forgotten

1. A program receives **settings** from the person who starts it: for instance the language of its messages, and their character set.
2. A program with special powers must distrust these settings. glibc keeps **a list of names to remove** before such a program starts. In its latest version the list has 34 names.
3. The setting `OUTPUT_CHARSET`, which chooses the character set of the messages, arrived in 1999. It was **never put on the list**.
4. With a very old character set, UTF-7, the mark that ends a message is written as ordinary letters. The program reads past the end, into text that the attacker prepared.
5. In 2020, two repairs of other problems placed the attacker's text exactly there. Each repair was right alone. Together with the forgotten name, they opened the door.

The correction adds one name to the list, and makes the library ignore this setting in programs with special powers.

## What is exact in the story

- **Age.** The omission dates from 1999. This attack works since the changes of 2020, so the newest systems were concerned and some older ones escape.
- **Price.** The "couple of cents" pay for the attack program only, according to Wakefield. The search itself is another cost.
- **Reach.** Wakefield succeeded on Debian, Ubuntu Desktop, Red Hat, Fedora, Amazon Linux 2023, openSUSE and Arch. Each try may fail, and it can be repeated: some seconds on Ubuntu, about half an hour on average for the slowest.
- **Safe systems.** Alpine and the others built on musl; Ubuntu Server without a language pack; most container images. The official PostgreSQL images do contain translations, so they need the update.

## What to do

Install the updates of your system. The repaired versions are, for Ubuntu, 2.35-0ubuntu3.19 (22.04), 2.39-0ubuntu8.13 (24.04) and 2.43-2ubuntu2.8 (26.04); for Debian, 2.36-9+deb12u15 (12) and 2.41-12+deb13u6 (13). Ubuntu 20.04 and older are still
listed as vulnerable.

## Why it matters to Softanza

- **Harobanda stands outside this flaw.** Its programs are built on musl, and it starts each of them with a rule of the kernel that forbids gaining powers on the way.
- **The good list is the list of what is permitted.** A list of forbidden names must be completed each time somebody invents a setting. A list of permitted names is right from the first day. Softanza's security plane already has such a list for
  the programs it confines.
- **The other languages are real paths of the program.** This error appeared in German and with an old character set. Softanza works in Arabic and French: these paths are daily life, and deserve the same tests as English.

## What it prepares for later

AI agents now read old and trusted code with patience. More discoveries of this kind will come, so a product should know which version of each basic library it carries, and be able to replace it in one day.

## What we do

- RADAR-ODDSETTINGS-01, to the Testoor desk and the security desk, with a note to Harobanda.
- Look again by 2027-07-01.

## Sources

- Wakefield, [the research article](https://wakefield.co/research/glibc-local-privilege-escalation), December 29, 2026, read in full.
- [Ubuntu](https://ubuntu.com/security/CVE-2026-136270) and [Debian](https://security-tracker.debian.org/tracker/CVE-2026-136270), for the repaired versions.
- The Next Web, [the news article](https://thenextweb.com/news/glibc-flaw-ai-agents-linux-wakefield), December 31, 2026.
