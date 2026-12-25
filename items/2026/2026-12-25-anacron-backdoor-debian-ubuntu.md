# A backdoor in Debian's anacron: one year inside a trusted package, hidden in an error message

```json
{
  "id": "2026-12-25-anacron-backdoor-debian-ubuntu",
  "date": "2026-12-25",
  "title": "A backdoor in Debian's anacron: one year inside a trusted package, hidden in an error message",
  "kind": "security",
  "summary": "Google's security researchers found a backdoor, a hidden way in, in anacron, a small program that runs scheduled tasks on Linux. It entered Debian's package in December 2025 through a contribution that claimed to add a safety check, and affects versions 2.3-46 to 2.3-53. Ubuntu 26.10 installs it by default on desktops; the long-term versions of Ubuntu and the stable versions of Debian are not affected. The hidden code runs a file from the shared temporary folder with full rights over the machine, if the file has one exact fingerprint. Debian fixed it in 2.3-53.1 and Ubuntu in 2.3-50ubuntu1.1. The Linux system on Softanza's development machine is Ubuntu 26.04 and does not contain anacron.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": ["user", "developer", "maintainer"],
  "notice": {
    "user": "If you use Ubuntu 26.10, or a testing version of Debian, install today's updates. The package named anacron must read 2.3-50ubuntu1.1 on Ubuntu, or 2.3-53.1 on Debian, or a later version.",
    "developer": "Never run a file because it sits in a shared temporary folder under a name you expect. Another program can put it there first. Keep such a script inside your program, or compare its content with your own copy each time.",
    "maintainer": "The patch solved a problem reported by its own author, added a feature few people needed, and arrived by private mail. Ask three questions of any contribution: who needs it, what does every new constant hold, and which new line can start a program?"
  },
  "areas": ["softanza", "security", "harobanda", "haroserv"],
  "domains": ["security", "code"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh two reading rules for the library's own code and for every update of an included outside library: a long encoded text inside a message or an error string is reported, and so is any path that runs a file found in a temporary folder without comparing its content", "state": "routed", "dates": {"proposed": "2026-12-25", "routed": "2026-12-25"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "backdoor in upstream anacron since Dec 2025", "url": "https://www.openwall.com/lists/oss-security/2026/12/24/12", "by": "Charlie Schaezlein, Google", "read": "2026-12-25"},
    {"title": "CVE-2026-159651, Debian security tracker", "url": "https://security-tracker.debian.org/tracker/CVE-2026-159651", "by": "Debian", "read": "2026-12-25"},
    {"title": "CVE-2026-159651, Ubuntu", "url": "https://ubuntu.com/security/CVE-2026-159651", "by": "Canonical", "read": "2026-12-25"},
    {"title": "Re: backdoor in upstream anacron since Dec 2025", "url": "https://www.openwall.com/lists/oss-security/2026/12/24/24", "by": "Shmulik Cohen, Apiiro", "read": "2026-12-25"}
  ],
  "review_by": "2027-01-08",
  "tags": ["linux", "debian", "ubuntu", "backdoor", "supply-chain", "anacron"]
}
```

## What happened

**anacron** is a small Linux program. It runs the daily and weekly tasks that a computer missed while it was switched
off, and it runs them as **root**, the account that can do everything on the machine.

On 2026-12-24 Charlie Schaezlein, of Google, reported a **backdoor** in it: hidden code that lets one person in. The
team found it while auditing Debian's packages. It had been there since December 2025.

| system | state |
|---|---|
| Ubuntu 26.10 | affected, anacron installed by default on the desktop; fixed in 2.3-50ubuntu1.1 |
| Debian testing and unstable, versions 2.3-46 to 2.3-53 | affected; fixed in 2.3-53.1 |
| Debian 12 and 13 | not affected |
| Ubuntu 26.04, 24.04, 22.04 and older long-term versions | not affected |

**How it entered.** Someone reported to Debian that anacron could not tell whether a script had changed. The same
person then offered the solution, a check of fingerprints, and it was accepted. The hidden code came with it.

**How it hides.**

1. The code looks in the shared temporary folder for a file named `anacron-` and seven characters, of exactly 4 KB.
2. It compares the file's fingerprint with a secret one. That fingerprint is written inside an ordinary error message, where it
   looks like an example of use.
3. If they agree, it runs the content of the file as root, through the part of the program that sends mail.
4. Another change keeps this task out of the log.

**What limits it.** The attacker must already be able to write a file on the machine, and only someone who holds the
exact file can use the door. The content of that file and the author of the door are unknown, and the reports read
here describe no known use.

## Why it matters to Softanza

**The development machine.** Radar looked at its Linux system on 2026-12-25: Ubuntu 26.04, without anacron. The workflow
files Radar read in the family's repositories ask for GitHub's standard Ubuntu machine, a long-term version.

**The lesson for a library.** The fault was easy to miss because each piece looked ordinary: a safety check, an error
message, a mail function. Softanza includes outside libraries in its engine and records the fingerprint of each one. A
fingerprint shows that nobody changed the copy here; it says nothing about a door that was already in the original.
That takes reading, and two signs can be searched for automatically: a long encoded text inside a message, and a
program started from a temporary folder.

## What we do

- Send to the security desk: two reading rules for Softanza's own code and for each update of an outside library.
- Look again by 2027-01-08, for the content of the hidden file and the history of the contribution.

## Sources

- Charlie Schaezlein, Google, [report on the oss-security list](https://www.openwall.com/lists/oss-security/2026/12/24/12), 2026-12-24, and
  [the answer of Shmulik Cohen](https://www.openwall.com/lists/oss-security/2026/12/24/24) on the affected desktops.
- [Debian](https://security-tracker.debian.org/tracker/CVE-2026-159651) and
  [Ubuntu](https://ubuntu.com/security/CVE-2026-159651) on CVE-2026-159651, read 2026-12-25.
