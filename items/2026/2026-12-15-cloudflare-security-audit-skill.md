# Cloudflare's security-audit skill: many small reviewers, a separate checker, and scripts that do the planning

```json
{
  "id": "2026-12-15-cloudflare-security-audit-skill",
  "date": "2026-12-15",
  "title": "Cloudflare's security-audit skill: many small reviewers, a separate checker, and scripts that do the planning",
  "kind": "practice",
  "summary": "Cloudflare published a new version of its open security-audit skill on 2026-12-09, under the MIT licence: a set of instructions and scripts a coding agent follows to audit a repository for security flaws. Scripts split the code into units, give each unit a reviewer that reads only the classes of flaw that apply to it, review every unit twice, and hand every finding to a separate checker that returns to the source and may answer \"unclear\". Run blind on the code before ten known fixes in ten Cloudflare repositories, one run found 7 of the 10 flaws and part of an eighth, for $190 in all; the two it missed sat in third-party code it did not read. Two runs agreed on nearly 90% of the known flaws they found.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza's security desk audits the engine and the agent layer by hand and by planted cases. This skill is a tested shape for an agent-run audit: scripts plan, models only review and check, and a checker may say \"unclear\" instead of guessing.",
    "developer": "A single run finds about half of what repeated runs find together, and about half of its medium and low findings were noise by the authors' own count: an audit by agents is a sample, to be repeated and checked."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "security",
    "agents",
    "code"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "run Cloudflare's security-audit skill (MIT, pinned to one commit) on the engine's boundary with callers and on the agent tool layer, in its incremental mode first; score its findings against the planted cases the security desk and Testoor already hold, and keep its \"unclear\" findings as their own list",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    },
    {
      "area": "stzlib.testoor",
      "do": "add to Testoor's gate the skill's two habits that apply to any reviewer: review each unit twice, once following the code and once looking for a check that is absent, and have a separate checker confirm every finding at the source",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "A new version of our security-audit skill",
      "url": "https://blog.cloudflare.com/new-security-audit-skill/",
      "by": "Cloudflare",
      "read": "2026-12-15"
    },
    {
      "title": "security-audit-skill (code)",
      "url": "https://github.com/cloudflare/security-audit-skill",
      "by": "Cloudflare",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "security-audit",
    "agent-skills",
    "code-review",
    "cloudflare"
  ]
}
```

## What happened

Cloudflare published a new version of its **security-audit skill** on 2026-12-09, under the MIT licence. A skill, here,
is a set of instructions and scripts that a coding agent such as Claude Code, Codex or OpenCode follows. This one
audits a repository for security flaws:

1. It reads the repository and says how many agents it will run and roughly how long it will take.
2. Scripts split the code into units. Each unit gets a reviewer that can only read, and that is shown only the classes
   of flaw that apply to that unit, out of a catalogue of about 500.
3. Each unit is reviewed twice: once following the code, once looking for a check that should be there and is not.
4. One more pass looks for flaws that cross units.
5. A separate checker takes every finding back to the source: who controls the input, what follows from it, what must
   hold. It may answer "unclear".
6. Findings are sorted into those usable at once and those that need another flaw first, and related ones are joined.

Scripts do the planning, splitting, merging and reporting; the models only review and check.

| measured by Cloudflare | result |
|---|---|
| ten known, fixed flaws in ten of its repositories, run blind on the code before each fix | 7 found, the critical part of an 8th found, 2 missed (both in third-party code it did not read); $190 in all |
| two runs on the same code | agreed on nearly 90% of the known flaws they found, against about 50% for the next most consistent open tool |
| a full audit | $15 to $100; one of 183 units ran 225 agents for about $51 in 2.5 hours |
| one run alone | finds about half of what repeated runs find together; about half of medium and low findings were noise |

## Why it matters to Softanza

Softanza's security desk checks the engine and the agent layer with planted cases: known flaws placed on purpose to
see whether a check finds them. Cloudflare's skill is the same discipline run by agents, with its weak points
measured and published. Two of its habits apply to any reviewer: looking for the check that is absent, not only the
code that is wrong, and a checker that may say "unclear".

## What we do

- Send to the security desk: run the skill on the engine's boundary with callers and on the agent tool layer, and
  score it against the planted cases.
- Send to Testoor: the double review and the separate checker, as rules of its gate.
- Look again by 2027-03-15.

## Sources

- Cloudflare, [A new version of our security-audit skill](https://blog.cloudflare.com/new-security-audit-skill/),
  2026-12-09, and [its code](https://github.com/cloudflare/security-audit-skill).
