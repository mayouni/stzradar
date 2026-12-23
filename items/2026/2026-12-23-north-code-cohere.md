# North Code: Cohere's coding agents for companies, with rules that a team can make stricter and never looser

```json
{
  "id": "2026-12-23-north-code-cohere",
  "date": "2026-12-23",
  "title": "North Code: Cohere's coding agents for companies, with rules that a team can make stricter and never looser",
  "kind": "release",
  "summary": "On 2026-12-17 Cohere announced North Code, a paid platform of coding agents for companies: agents that write code, review pull requests and run scheduled work, with one administration point for models, tools, commands, approvals, budgets and an audit log of every model call. It works with models from any provider and builds on the open-source projects OpenCode and T3 Code, and on the review company cubic, which Cohere acquired in November 2026. It runs today on Cohere infrastructure reserved for the customer; the customer's own cloud account and own premises are planned for 2027. The lesson for Softanza is its rule on layers: administrators set the policy, and a team or a repository can make a rule stricter, never looser. Softanza's agent files already declare guards; a folder of agents could carry guards that every agent in it inherits and none can remove. All figures are Cohere's own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "action",
  "audiences": [
    "maintainer",
    "developer",
    "user"
  ],
  "notice": {
    "maintainer": "An agent file declares its own guards today. A shared file above it, whose guards an agent can add to and never remove, lets one person set the rules for a whole folder of agents.",
    "developer": "When rules come from several levels, let each level only tighten the one above. The result is then the same whatever the order of reading, and a project file cannot open what the organisation closed.",
    "user": "When a product is called sovereign, ask where it runs today, who operates the machines and which model endpoints receive your code. The answers can differ by date and by contract."
  },
  "areas": [
    "agents"
  ],
  "domains": [
    "agents",
    "code"
  ],
  "concerns": [
    "sovereignty",
    "trust",
    "cost"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "weigh a rules file for a folder of agents: its guards, refused tools, approvals and token budget apply to every agent in the folder; an agent file may add to them or lower a budget, and one that removes or loosens a rule is refused when it is loaded, with both lines named; a refused act names the level whose rule refused it",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-23",
        "routed": "2026-12-23"
      }
    }
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {
      "title": "Introducing North Code: The sovereign AI coding platform, built for enterprise control",
      "url": "https://cohere.com/blog/introducing-north-code",
      "by": "Cohere",
      "read": "2026-12-23"
    },
    {
      "title": "North Code (product page)",
      "url": "https://cohere.com/north-code",
      "by": "Cohere",
      "read": "2026-12-23"
    }
  ],
  "review_by": "2027-03-23",
  "tags": [
    "coding-agents",
    "governance",
    "policy",
    "sovereignty",
    "cohere",
    "code-review"
  ]
}
```

## What happened

A coding agent is a program that uses a language model to write code and run commands. On 2026-12-17 Cohere, a
Canadian maker of language models, announced North Code, a platform to run such agents across a whole company.

| part | what Cohere says it does |
|---|---|
| Build | agents write features, migrate code and explain it, from an app on the developer's machine or in a cloud workspace |
| Review | an agent reviews each pull request (a proposed change), writes tests, and can check security with a Cohere model that is still private |
| Automate | agents start on a schedule, or on an event such as a failed build |
| Govern | one place sets the allowed models, tools and commands, the acts that wait for a person, the budgets, and keeps a log of every model call |

**Where it runs.** Today, on Cohere infrastructure reserved for the customer. The customer's own cloud account and own
premises are planned for 2027. Models can come from any provider, including open models on the customer's own servers.
The transcripts of agents working on a laptop stay on that laptop; prompts and code go to the model endpoints the
company has approved.

**What it is built on.** The open-source projects OpenCode and T3 Code, and cubic, a code review company Cohere
acquired in November 2026. It is sold per deployment, with the price given by the sales team.

**The figures are Cohere's own, about its own staff**: weekly users nearly tripled, and almost 9 in 10 were still using
it four weeks later.

**The rule worth keeping.** Policies come in levels: the organisation, the team, the repository. In Cohere's words,
teams and repositories can make rules "stricter, never looser".

## Why it matters to Softanza

An agent in Softanza is declared in a file, and that file can name guards: patterns of acts that are refused before
they happen. Each file speaks for its own agent. With ten agents in a folder, the person responsible has ten files to
read to know that a rule holds everywhere.

The rule of levels answers this with little code. A file for the folder holds the common rules, and an agent file can
only add to them. Two properties follow: reading one file tells what holds for all, and the order in which the files
are read changes nothing, because adding restrictions gives the same result in any order.

The second lesson is about the word "sovereign". Cohere states plainly what runs where and when, which lets a customer
judge. Softanza runs on the user's own machine, and its pages can state it in the same three facts: where the program
runs, who operates the machine, and where the model is.

## What we do

- Send to the intelligence desk: a rules file for a folder of agents, whose rules each agent can tighten and none can
  loosen.
- Look again by 2027-03-23, when Cohere's security model and the 2027 deployments are due to be described.

## Sources

- Cohere, [Introducing North Code](https://cohere.com/blog/introducing-north-code), 2026-12-17.
- Cohere, [North Code product page](https://cohere.com/north-code), read 2026-12-23.
