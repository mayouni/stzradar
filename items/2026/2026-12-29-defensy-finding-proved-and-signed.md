# In Tunis, Defensy lets AI agents search for security flaws, and a person confirms and signs each one

```json
{
  "id": "2026-12-29-defensy-finding-proved-and-signed",
  "date": "2026-12-29",
  "title": "In Tunis, Defensy lets AI agents search for security flaws, and a person confirms and signs each one",
  "kind": "practice",
  "summary": "Defensy, a cybersecurity company founded in 2021 and based in Tunis and Sfax, presented IGIDER STRIKE to more than forty people on December 15, 2026. AI agents look for the flaws of a system and try to prove them. A specialist then confirms, rejects or passes on each result, and signs the report. After the repair, a new test checks that the flaw is closed. The lesson for any software team is the life of a finding: proved, judged by a named person, repaired, then tested again. The company also explains, with a flaw of the Django web framework, how an ordinary form can lead to a library that writes files.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Keep with each security finding its proof, the person who judged it, and the test that shows the repair holds.",
    "developer": "If you use Django with maps and a RasterField, install 6.1.4, 6.0.11 or 5.2.20, even if you already updated in August.",
    "user": "A voice can be imitated. For any request for money, call the person back on a number you already know.",
    "learner": "A scanner says that a door may be open. A security test shows it, with permission, and then checks that the new lock works."
  },
  "areas": ["softanza", "testoor", "takamba"],
  "domains": ["security", "agents"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh a longer life for a finding: its proof, a verdict with a name, and the result of the test after the repair", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "CHECKMATE : l'IA change les règles de l'attaque, IGIDER STRIKE entre en jeu", "url": "https://defensy.io/2026/12/23/checkmate-2026-igider-strike/", "by": "Defensy", "read": "2026-12-29"},
    {"title": "IGIDER STRIKE", "url": "https://defensy.io/plateforme/igider-strike/", "by": "Defensy", "read": "2026-12-29"},
    {"title": "Django4Shell : exécution de code à distance via le RasterField de GeoDjango", "url": "https://defensy.io/2026/12/03/django4shell-cve-2026-124827-rce-geodjango-rasterfield/", "by": "Defensy", "read": "2026-12-29"},
    {"title": "Django security releases issued: 6.1.4, 6.0.11 and 5.2.20", "url": "https://www.djangoproject.com/weblog/2026/dec/02/security-releases/", "by": "Django", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["pentest", "security-testing", "human-review", "django", "tunisia", "agents"]
}
```

## What happened

On 15 December 2026, Defensy invited banks, insurers, telephone operators, industries and public services to a morning in
Tunis called CHECKMATE. The company opened with three real cases of the year:

- an experimental **AI agent** reached information it had no right to see;
- fraudsters **copied the voice** of trusted people to obtain money transfers;
- an attacker used the open session of a **code assistant** to reach a company's private code.

Defensy draws one lesson from the three: an access, a voice or a tool was trusted without being checked.

It then presented **IGIDER STRIKE**, its platform for security testing. A **penetration test**, or pentest, is an attack made
with permission, to find the weak points before a real attacker does.

## How it works

1. **Expose:** list what is visible from outside.
2. **Probe:** look for flaws, wrong settings and weak access.
3. **Breach:** prove that a flaw can really be used, inside the permitted limits.
4. **Certify:** a specialist confirms, rejects or passes on each result. The report carries that person's name.

After the repair, a new test checks that it holds. The product page also names its rules of safety: a written permission before
each campaign, a locked scope, nothing destructive, and a stop at the first sign of instability.

This is a presentation by the company itself. Before a demonstration, good questions to ask are: how many flaws the agents find
that a scanner misses, how many of their results the specialists reject, and where the client's data and the AI models are
held.

## A useful example: an ordinary form that writes files

Defensy also studied a flaw of Django, a popular framework for websites, repaired on 2 December 2026 (CVE-2026-124827). Django's
own notice confirms the main facts.

A field for map images appeared by default in some forms. What a visitor typed there went to GDAL, a library for maps. Some of
its parts write files on the disk, at a place given in the text. So a simple form could write a file on the server, and that
file could then be run as a program.

The repair is a good rule for everyone: the field is now left out of forms unless the developer asks for it, and only the part
that works in memory is accepted. Defensy notes that it is the third repair on the same spot in a few months. **When a door has
needed two repairs, look at the wall.**

## Why it matters to Softanza

**A finding deserves a life of its own.** Softanza's checks all report in one simple form: the rule, the subject, the place, the
severity and a message. Three additions would make a security finding stronger: the proof that lets another person replay it,
the verdict with the name of the person who gave it, and the result of the test after the repair.

**Softanza already rehearses attacks on itself.** Its security drill starts a test application, attacks it in three ways, and
reads the evidence that the application sealed. The life of a finding would be its natural continuation.

**The agent searches, the person signs.** This matches our own way of working, where a person keeps the last word.

## What it prepares for later

- **Tests at each new version.** A yearly test describes one day. Agents make it possible to test at each release, provided that
  people have time to judge the results. This time becomes the true limit.
- **Proof for clients.** Banks and public services ask for evidence of regular tests. A record of findings, with proofs and
  repairs, is a strong answer.
- **Skills close to home.** A company in Tunis and Sfax now offers this service in French and in English. An outside look will
  be valuable before Softanza's products enter a bank or an administration.

## What we do

The life of a finding goes to the security desk as a proposal.

## Sources

- [CHECKMATE](https://defensy.io/2026/12/23/checkmate-2026-igider-strike/), Defensy, 23 December 2026
- [IGIDER STRIKE](https://defensy.io/plateforme/igider-strike/), Defensy
- [Django4Shell](https://defensy.io/2026/12/03/django4shell-cve-2026-124827-rce-geodjango-rasterfield/), Defensy, 3 December 2026
- [Django's security notice](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/), 2 December 2026
