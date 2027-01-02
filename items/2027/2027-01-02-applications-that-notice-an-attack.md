# Can a business application notice an attack against itself?

```json
{
  "id": "2027-01-02-applications-that-notice-an-attack",
  "date": "2027-01-02",
  "title": "Can a business application notice an attack against itself?",
  "kind": "idea",
  "summary": "Sébastien Brunin asks that business software take part in its own defence. An accounting or stock program knows its users, its data and the usual order of its operations, so it can notice that several permitted actions together look like an attack. The idea has a solid ancestor: the OWASP project AppSensor published a catalogue of signs to watch inside an application, and a scale of answers from a simple note to the closing of the application. Radar compared this catalogue with Softanza's own detection and proposes two additions: signs that add up, and softer answers.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "developer",
    "maintainer",
    "user"
  ],
  "notice": {
    "developer": "Begin with the signs only your application can see: a step taken out of order, a feature used far more than usual, a trap record that only an intruder would open.",
    "maintainer": "Give each sign an answer of the right size. Asking for the password again costs an honest user ten seconds; a locked account can cost a day.",
    "user": "When you choose a business program, ask its maker: how does your application notice an attack against itself, and what does it do then?"
  },
  "areas": [
    "security",
    "softanza"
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
      "area": "stzlib.security",
      "do": "Let several different weak signs of one person add up to a finding, let an application declare its own events, and add two softer answers: ask for identity again, and hold one operation.",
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
      "title": "Et si les applications apprenaient à se défendre elles-mêmes ?",
      "url": "https://lnkd.in/p/dZcy_g97",
      "by": "Sébastien Brunin",
      "read": "2027-01-02"
    },
    {
      "title": "OWASP AppSensor",
      "url": "https://owasp.org/www-project-appsensor/",
      "by": "OWASP",
      "read": "2027-01-02"
    },
    {
      "title": "AppSensor detection points",
      "url": "https://wiki.owasp.org/index.php/AppSensor_DetectionPoints",
      "by": "OWASP",
      "read": "2027-01-02"
    },
    {
      "title": "AppSensor response actions",
      "url": "https://wiki.owasp.org/index.php/AppSensor_ResponseActions",
      "by": "OWASP",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "appsensor",
    "owasp",
    "detection",
    "business-software",
    "response"
  ]
}
```

## What happened

Sébastien Brunin published, in French, a question to the makers of business software. Firewalls, access rights and security teams stay necessary. But
the application itself knows things they do not see: who its users are, which data they handle, and the usual order of their operations.

The example is a management program, of the kind called ERP. One user opens an unusual number of functions, reads much sensitive data, and calls
the program in an unusual way. Each action is permitted. **Together**, they may reveal a stolen account.

The program could then ask for identity again, hold the operation, reduce the rights of the session, or alert a person. Each decision must
be recorded, so that it can be checked.

The post is an opinion, clearly presented as one. It names products that already do a part: Salesforce Shield, SAP Business Integrity Screening and Sage
Intacct. Radar did not test them.

## The ancestor: OWASP AppSensor

The post cites AppSensor, a project of OWASP, the foundation for the security of web software. Radar read its two catalogues.

- **The signs to watch**: about sixty, in groups. Some are general, such as many failed passwords. The most interesting belong to the application: an
  intermediate step requested out of order, a form filled faster than a human can, one feature used much more than usual, or a *honey trap*, a
  false record meant to attract an intruder.
- **The answers**: fourteen, ordered by what the user feels. They start with "no response" and a more detailed record. Then come a message to an
  administrator, a slower answer, one function disabled, the end of the session, a locked account and, last, the application closed.

The reference program is under the MIT licence. Its last release dates from June 2018 and its last change from December 2022. The ideas remain useful; the
code should be read as history.

## Why it matters to Softanza

Softanza's security library already follows this path. It records events in a protected register, recognises repeated events, one event that follows another and an
unusual rate, and prepares an answer that an authorised person commits. It also has traps: a false secret that reveals who reads it.

The catalogue suggests three steps further:

- **Signs that add up.** One refused file, one refused volume of data and one failed password by the same person in five minutes deserve attention, even
  when each happens once.
- **Words of the business.** "Invoice exported" or "price changed" are events that only the application can name.
- **Softer answers.** Between writing a note and locking an account, there is room for "please confirm that it is you".

## A caution

An honest day can look strange: the end of the year, an inventory, a colleague who replaces another. AppSensor itself warns of false
alarms in its notes. So the first answer must be light and easy to undo, and the reason must be written in words a person can read.

Artificial intelligence may help to bring signs together. A rule that can be read, such as "three different signs in five minutes", is a good start,
and it can explain itself.

## What it prepares for later

Shops, schools and workshops work without a security team. For them, the program is the only witness. Software built with Softanza could arrive with a small set of signs for its own trade, and say in
one sentence what it noticed, what it did, and how to undo it.

## What we do

- Propose to the security desk signs that add up, events declared by an application, and two softer answers.
- Look again by 2027-07-02.

## Sources

- Sébastien Brunin, [Et si les applications apprenaient à se défendre elles-mêmes ?](https://lnkd.in/p/dZcy_g97)
- OWASP, [AppSensor](https://owasp.org/www-project-appsensor/), its [detection points](https://wiki.owasp.org/index.php/AppSensor_DetectionPoints) and its [response actions](https://wiki.owasp.org/index.php/AppSensor_ResponseActions)
- [The reference program](https://github.com/jtmelton/appsensor), MIT
