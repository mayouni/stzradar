# Usabilis on the ergonomics of AI agents: nine rules for how an agent behaves with its user, and a way to test it with real users

```json
{
  "id": "2026-12-02-agent-ergonomics-usabilis",
  "date": "2026-12-02",
  "title": "Usabilis on the ergonomics of AI agents: nine rules for how an agent behaves with its user, and a way to test it with real users",
  "kind": "practice",
  "summary": "Usabilis, a French user-experience consultancy, argues that projects with AI agents fail more often for reasons of ergonomics than of technology: the agent is set up for the official procedure of a job, while people do the job differently. The article lists six layers of an agent's setup (instructions, job procedures, context, tools, answer format, test cases) and nine rules for how an agent behaves with its user: announce the plan before acting, say at the start what it can and cannot do, speak the vocabulary of the job, give the decision first and the detail after, place each source beside the claim it supports, show its progress, ask agreement before any action that cannot be undone, name the information it lacks instead of inventing it, and let the user correct, cancel and understand. It proposes testing with real users on scenarios written before the prompt, and measuring the override rate: the share of the agent's proposals that the user corrects or rejects.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza builds agents: its library defines them, and Aicha is made of them. Four of the nine rules can be checked by a program on what an agent says and does: a plan before the first action, agreement before an action that cannot be undone, missing information named rather than invented, and a source beside each claim. The override rate is a figure Softanza's instruments can record for every agent.",
    "user": "An agent built with Softanza tells you its plan before it acts, asks before anything it cannot undo, says when it lacks information, and shows where each statement comes from.",
    "learner": "An agent is used well only if the people who use it understand what it does. Ergonomics, the study of how people do their work, gives the method: watch the real work, write the test cases from it, and measure how often people correct the agent."
  },
  "areas": ["aicha", "softanza"],
  "domains": ["agents", "interfaces"],
  "concerns": ["trust", "clarity"],
  "actions": [
    {"area": "stzlib.agentic", "do": "turn the four rules a program can check into checks of an agent's behaviour: a plan announced before the first action, agreement asked before an action that cannot be undone, missing information named rather than invented, and a source beside each claim; and record the override rate, the share of an agent's proposals a person corrects or rejects, for each kind of case", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "aicha", "do": "test each of Aicha's agents with the people who will use it, on scenarios written from their real work before the agent's instructions are written, including the hard cases; measure task success, review time and the override rate for each kind of case, and write the agent's answers in the vocabulary of the user's work", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "zayn", "do": "compare the nine rules with Zayn's law for agents and its planned law for agent surfaces; the law already covers confirm, cancel, undo and irreversible actions, and the candidates are a plan announced before an agent acts, the progress of a multi-step run shown, each source placed beside its claim, missing information named, and the decision given before the detail", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Ergonomie des agents IA : configurer et tester un agent pour qu'il soit adopté", "url": "https://usabilis.com/ergonomie-agents-ia/", "by": "Usabilis (Maxence Freixa)", "read": "2026-12-02"},
    {"title": "Guidelines for Human-AI Interaction", "url": "https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/", "by": "Amershi et al., CHI 2019", "read": "2026-12-02"},
    {"title": "When combinations of humans and AI are useful: a systematic review and meta-analysis", "url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC11659167/", "by": "Vaccaro, Almaatouq, Malone, Nature Human Behaviour, 2024", "read": "2026-12-02"},
    {"title": "Demystifying evals for AI agents", "url": "https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents", "by": "Anthropic", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["ergonomics", "agents", "user-testing", "override-rate", "human-oversight", "ai-act"]
}
```

## What happened

Usabilis, a French consultancy in user experience (the study of how people use a product), published a long article on
the ergonomics of AI agents. Ergonomics here means the study of how people really do their work, which often differs
from the official procedure written for it. The article's claim is that agent projects fail for this reason more than
for technical ones, and that the classic methods of ergonomics apply to agents with few changes. Its running example
is an assistant for a person who handles car insurance claims.

**Six layers of an agent's setup.** General instructions (role, tone, limits); the procedures of the job, step by step;
the context (documents, data, history); the tools and accesses, including calls through the Model Context Protocol;
the format of the answer; and the test cases used to check the agent.

**Nine rules for how an agent behaves with its user.**

| rule | what it means |
|---|---|
| announce the plan | say what it needs, what it will do and what the user must approve, before acting |
| state what it can do | list the tasks it can do and its limits at the start |
| speak the job's vocabulary | use the words of the user's work, not the words of the system |
| decision first | give the expected decision, then the detail |
| source beside the claim | place each source next to the statement it supports |
| visible progress | show the current step, the steps done and the steps left |
| agreement before the irreversible | ask before any action that cannot be undone |
| name the gaps | name the information it lacks instead of inventing it |
| correct, cancel, understand | let the user correct or cancel an action and see why the agent took it |

**How to test it.** Scenarios are taken from the real work, including the hard cases, and are written before the
agent's instructions. A reference set of cases with known answers is used to compare each version of the agent. Real
users are observed while they work with it, and five figures are measured: task success, errors, how well the user
understands the agent's limits, the time spent reviewing its work, and the override rate, the share of the agent's
proposals that the user corrects or rejects. The article warns that an override rate of zero can mean the user
approves without reading, so it is computed for each kind of case. Automated tests run several times, because an
agent does not give the same answer twice.

**The evidence it cites.** A meta-analysis of 106 experiments (Vaccaro, Almaatouq and Malone, 2024) found that a
person and an AI together do not always beat the better of the two; in one experiment the AI alone scored 73% and the
pair 69%. The article also reads article 14 of the European AI Act, on human oversight, as a design reference: the
user must understand the system's limits, read its outputs correctly, resist trusting it by habit, and be able to
stop it.

## Why it matters to Softanza

Softanza's library defines agents, and Aicha, one of Softanza's products, is made of agents that people use every
day. The nine rules are of two kinds. Four of them can be checked by a program on what the agent says and does: a
plan before the first action, agreement before an irreversible action, missing information named, and a source beside
each claim. The others ask for a person's judgement, and the test with real users is where they are checked.

The override rate is a figure Softanza's instruments can record for every agent, beside the measures of speed and
cost they record today. It tells whether people accept the agent's work, and, read for each kind of case, whether they
read it before accepting.

## What we do

- Send to the agent part of Softanza's library: make the four checkable rules into checks of an agent's behaviour, and
  record the override rate for each kind of case.
- Send to Aicha: test each agent with its future users on scenarios from their real work, written before the agent's
  instructions, and measure task success, review time and the override rate.
- Send to Zayn, Softanza's interface language: compare the nine rules with its law for agents. The law already covers
  confirming, cancelling and undoing an action; the other rules are candidates for its rules on agent surfaces.
- Look again by 2027-03-01.

## Sources

- Usabilis, [Ergonomie des agents IA : configurer et tester un agent pour qu'il soit
  adopté](https://usabilis.com/ergonomie-agents-ia/), by Maxence Freixa, read on 2026-12-02.
- Amershi and others, [Guidelines for Human-AI
  Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), CHI 2019.
- Vaccaro, Almaatouq and Malone, [When combinations of humans and AI are
  useful](https://pmc.ncbi.nlm.nih.gov/articles/PMC11659167/), Nature Human Behaviour, 2024.
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).
