# ArchiGuideX: a student in Niamey builds an advisor that reasons with written rules

```json
{
  "id": "2026-12-27-archiguidex-expert-system",
  "date": "2026-12-27",
  "title": "ArchiGuideX: a student in Niamey builds an advisor that reasons with written rules",
  "kind": "practice",
  "summary": "Mahamadou Ousmane Hassane, of the EMIG engineering school in Niamey, Niger, closed a series of seven lessons on the Prolog language with a working application. A person describes a software project in sixteen answers, and ArchiGuideX advises an architecture, a working method, a database, tests and a list of risks. The advice comes from rules that a person wrote and that anyone can read, and each architecture is shown with its reasons. Such rules have a useful property: every possible case can be listed in advance. Radar wrote the architecture rules again for Softanza's logic engine, which went through all 131,220 combinations in a fraction of a second and showed where more rules would help.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["learner", "developer", "maintainer"],
  "notice": {
    "learner": "Seven short lessons, then one complete application: a good way to learn a language. Read the rules file first; each rule can be read almost as a sentence.",
    "developer": "When advice comes from rules over a few lists of choices, count every combination before publishing. You will know which cases have a rule, and which ones receive a default answer.",
    "maintainer": "Softanza's logic engine already gives the answer and its proof. Counting the cases that no rule covers would turn a set of rules into something that can be checked as a whole."
  },
  "areas": ["softanza", "aicha", "zindara"],
  "domains": ["learning", "code"],
  "concerns": ["clarity", "correctness", "trust"],
  "actions": [
    {"area": "softanza", "do": "weigh, for a set of rules over declared lists of choices, one call that counts every combination, and returns the number that a rule answers with a few examples of those that none answers", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "ArchiGuideX, the repository", "url": "https://github.com/mahamadouousmanehassanechabami-eng/archiguidex", "by": "Mahamadou Ousmane Hassane", "read": "2026-12-27"},
    {"title": "ArchiGuideX, the application", "url": "https://archiguidex-frontend.vercel.app/", "by": "Mahamadou Ousmane Hassane", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["expert-systems", "prolog", "logic-programming", "rules", "education", "niger"]
}
```

## What happened

Prolog is a language in which one writes facts and rules, and asks questions. The computer finds the answers that follow
from them. After six lessons on its foundations, Mahamadou Ousmane Hassane published the seventh as an application, in
French, open in a browser.

The person gives sixteen facts about a project: its type, the size and experience of the team, the budget, the deadline, the
security it needs, and so on. The rules then conclude. One of them says, in ordinary words:

> Advise one well-divided program when the team is small and the deadline short, unless the load is high or answers are
> needed at once.

The work is carefully arranged: 605 lines of rules in twelve sections, a Python program around them, and documents that
explain the choices.

## Why this way still matters

A language model can also advise on an architecture. The two differ in what a reader can verify.

| | written rules | a language model |
|---|---|---|
| where the advice comes from | a rule that one can read | numbers learned from many texts |
| the same question twice | the same answer | the answer can vary |
| a case nobody thought of | found by counting the cases | often receives a confident answer |
| ordinary language | needs a form to fill | understood directly |

They work well together: the model understands the question, and the rules decide.

## What we tried

Written rules allow a check that learned numbers do not. The architecture advice depends on eleven of the sixteen answers,
which gives 131,220 combinations. Radar wrote these rules again in its own words, and counted twice, with two separate
programs.

- 88,746 combinations receive an architecture from a rule.
- 42,474, about one in three, are waiting for a rule, and the application gives them its default architecture.

Any set of rules begins this way, because its author thinks of the usual cases first. The count shows where to write the next
rule, and a default shown as a default tells the reader how much to rely on it. Softanza's logic engine made the count in
about two tenths of a second, and printed, for the application's own test project, the rule and the facts behind the
advice.

## Why it matters to Softanza

**Softanza has the same tools.** Its logic engine reads facts and rules, refuses a wrongly written rule before it runs, and
gives the proof of each answer. Aïcha, its assistant, answers from facts with their source.

**A useful addition.** Counting every combination took a small program written for the occasion. One ready call would let
anyone who writes rules see which cases remain.

**A path for learners.** Lessons first, then an application that others can use: this is how a language is truly learned, and
it was done here in Niamey.

## What we do

- Radar proposes this ready call to Softanza.
- Look again by 2027-06-27.

## Sources

- Mahamadou Ousmane Hassane, [ArchiGuideX](https://github.com/mahamadouousmanehassanechabami-eng/archiguidex) and
  [its application](https://archiguidex-frontend.vercel.app/).
