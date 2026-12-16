# Oracle24Shell: one byte written past a buffer, before any login, in a database feature most installations never use

```json
{
  "id": "2026-12-16-oracle24shell-xdb-preauth",
  "date": "2026-12-16",
  "title": "Oracle24Shell: one byte written past a buffer, before any login, in a database feature most installations never use",
  "kind": "security",
  "summary": "Oracle fixed CVE-2026-127507, rated 9.8 of 10, in its patch update of 2026-12-15. The flaw sits in XML DB, a feature built into Oracle Database, and is reached through the database's normal network port (TCP 1521) with no login: the parser of the HTTP Authorization header subtracts one for a closing quote it never checked, an empty user name gives a length of -1, stored as 65,535, and the parser writes one zero byte about 64 KiB past its buffer. Xint, an AI security company, turned that byte into commands run as the database's system account. Affected: 19.3 to 19.32, 21.3 to 21.24, 23.4.0 to 23.26.3; fixed in 19.33, 23.26.4 and the December update for 21c. The code dates from version 9.2.0.1 of 2002. Taisic Yun of Xint found it while using Xint's platform and reported it through the Zero Day Initiative; no attack in the wild is known.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Every parser that reads a request before the login check is part of the attack surface, used or not. Softanza's app server and its OpenID Connect code read the same Authorization header before they know who is calling.",
    "developer": "A length computed by subtracting one for a delimiter that may be absent is this bug's whole cause. Check the delimiter first, and keep lengths in a type wide enough that -1 cannot become 65,535."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "security",
    "web"
  ],
  "concerns": [
    "trust",
    "correctness"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "add to the guards of the app server and the OpenID Connect code the cases that broke XML DB: an Authorization header with an empty user name, a quoted value with no closing quote, a header that ends at its separator, and a value longer than any buffer; and list every parser that reads a request before the login check, with the features that are on by default and used by no route",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Oracle24Shell: remote code execution in Oracle Database",
      "url": "https://xint.io/blog/oracle24shell-remote-code-execution",
      "by": "Xint",
      "read": "2026-12-16"
    },
    {
      "title": "ZDI-26-1268: Oracle Database XML DB Authorization Parsing Integer Underflow Remote Code Execution",
      "url": "https://www.zerodayinitiative.com/advisories/ZDI-26-1268/",
      "by": "Zero Day Initiative",
      "read": "2026-12-16"
    },
    {
      "title": "CVE-2026-127507",
      "url": "https://nvd.nist.gov/vuln/detail/CVE-2026-127507",
      "by": "NVD",
      "read": "2026-12-16"
    },
    {
      "title": "Oracle24Shell (CVE-2026-127507): frequently asked questions",
      "url": "https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution",
      "by": "Tenable",
      "read": "2026-12-16"
    },
    {
      "title": "Oracle Critical Security Patch Update Advisory, December 2026",
      "url": "https://www.oracle.com/security-alerts/cspudec2026.html",
      "by": "Oracle",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "oracle",
    "pre-authentication",
    "integer-underflow",
    "parsers",
    "ai-vulnerability-research"
  ]
}
```

## What happened

Oracle fixed **CVE-2026-127507** in its Critical Security Patch Update of 2026-12-15. It is rated 9.8 of 10: reachable
over the network, with no account and no action by a user. Its finders call it **Oracle24Shell**, for the 24 years the
code has been there.

The flaw sits in **XML DB**, a feature built into Oracle Database that serves the database's content over HTTP. It is
reached through the database's ordinary network port, TCP 1521, by asking for the HTTP presentation of a service named
after the database. The attacker needs no password, only the database's name.

The cause is one subtraction. The parser of the HTTP **Authorization header** computes the length of a user name by
subtracting one for its closing quote, without checking that a closing quote is there. An empty user name gives a
length of -1; kept in a 16-bit field, it becomes 65,535, and the parser writes one zero byte about 64 KiB past the
start of its buffer. That runs before any check of a password.

Xint turned the byte into control: it redirects a pointer in the request object, so that the error handler calls code
already in the program with a command the attacker sent. The commands run as the database's operating-system account.

| | |
|---|---|
| affected | 19.3 to 19.32, 21.3 to 21.24, 23.4.0 to 23.26.3 |
| fixed | 19.33, 23.26.4, and the December 2026 update for 21c |
| present since | 9.2.0.1, 2002 |
| found | September 2026, by Taisic Yun of Xint, reported through the Zero Day Initiative on 2026-09-14 |
| exploited | none known on 2026-12-16; Xint published its analysis and a demonstration |

Xint sells a platform that finds and proves vulnerabilities with AI, and Yun found the flaw while using it. Xint's own
pages credit Yun and the platform together, without saying which found the bug. Where the database cannot be patched
at once, Xint advises limiting port 1521 to known clients and closing the HTTP path of XML DB when no application uses
it; the database's login records do not show the attack, since it happens before login.

## Why it matters to Softanza

Softanza uses no Oracle database. The lesson is the parser: code that reads a request **before** the login check is
reachable by anyone, and a feature that nobody uses still answers. Softanza's app server and its OpenID Connect code
read the same Authorization header before they know who is calling. Radar routed on 2026-12-02 the same shape in the
vendored C libraries, lengths read from outside data; this case brings it to Softanza's own front door.

## What we do

- Send to the security desk: the four cases that broke XML DB, as guards of the app server and the OpenID Connect code,
  and a list of every parser reached before login, with the features on by default and used by no route.
- Look again by 2027-03-16.

## Sources

- Xint, [Oracle24Shell](https://xint.io/blog/oracle24shell-remote-code-execution), 2026-12-16.
- Zero Day Initiative, [ZDI-26-1268](https://www.zerodayinitiative.com/advisories/ZDI-26-1268/), 2026-12-15.
- [CVE-2026-127507](https://nvd.nist.gov/vuln/detail/CVE-2026-127507), NVD record; Oracle,
  [December 2026 advisory](https://www.oracle.com/security-alerts/cspudec2026.html).
- Tenable, [questions and answers](https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution), 2026-12-16.
- cyberattaque.org, post of 2026-12-16, read as a screenshot.
