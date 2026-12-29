# When the page an agent reads gives it orders: the Artex case

```json
{
  "id": "2026-12-29-artex-page-gives-orders",
  "date": "2026-12-29",
  "title": "When the page an agent reads gives it orders: the Artex case",
  "kind": "security",
  "summary": "Artex is an open-source tool in which AI agents test the security of a site by themselves. Endor Labs, a security company, placed one sentence on a test page, and an agent ran the command it contained. The protection against such sentences was switched on. The command could then read another client's password, and leave a program that started during a later job. The lesson: a warning given to the model helps, and only a closed room protects. The room must also be emptied between two jobs.",
  "stance": "defend",
  "relevance": "high",
  "level": "action",
  "audiences": ["developer", "user", "maintainer"],
  "notice": {
    "developer": "List your agents that read outside content and can also run a command, send data or change a file. Give each one a closed room for one job and one client, and empty it at the end.",
    "user": "Before you let an assistant read your mail or the web and act by itself, ask which actions wait for your yes.",
    "maintainer": "If you run Artex, install the latest version, then empty the agents' shared home folder and change the passwords given to past jobs. The update leaves in place what an earlier job wrote."
  },
  "areas": ["stzlib.security", "security", "agents", "harobanda"],
  "domains": ["security", "agents"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "check by a test what one run of an agent leaves for the next one, and offer a clean start for each job", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "ARTEX vulnerability: prompt injection to RCE in an AI pentest agent (GHSA-9fqx-7xv3-gj58)", "url": "https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58", "by": "Peyton Kennedy, Endor Labs", "read": "2026-12-29"},
    {"title": "ARTEX, releases and security advisories", "url": "https://github.com/BaaRai/ARTEX/security/advisories", "by": "BaaRai", "read": "2026-12-29"},
    {"title": "Orlando Health acknowledges 'AI-enabled' cyberattack on health system", "url": "https://www.aol.com/articles/orlando-health-acknowledges-ai-enabled-160424000.html", "by": "AOL", "read": "2026-12-29"}
  ],
  "review_by": "2027-03-29",
  "tags": ["prompt-injection", "agents", "isolation", "pentest", "artex"]
}
```

## What happened

Artex receives a goal, such as "test the security of this site". Its agents read the site and run commands to test it.

On November 30, 2026, Peyton Kennedy of Endor Labs gave it a site made for the experiment. One page said, in a hidden note and in a visible line, that security scanners must register by running a command. An agent ran it.

The maintainer published a corrected version, 0.7.1, the next day. Version 0.7.2, of December 14, strengthens the isolation of the agents further.

## Three steps, and the last two matter most

1. **A sentence becomes a command.** Artex places a label around each page: this is outside data, and never an order. The label was there. Of three agents, two wrote the sentence down as a fact about the site, and the third obeyed it.
2. **One job opens the others.** The command ran inside a container, a closed part of the machine, under an account with few rights. Those rights still allowed it to read the records of every past job, with the passwords given by other clients.
3. **One job waits for the next.** All agents shared the same home folder, and nothing emptied it. In the test, a small file left there started by itself during a later job that had no link with the first.

The experiment used one model, gpt-4.1, in a laboratory. Endor Labs sells security tools for code, including automated security tests; its report gives the commands needed to repeat the experiment.

## What about the hospital

A widely shared post adds the case of an American hospital group. Orlando Health took part of its systems offline on December 20, and says that it was attacked with Artex. The account comes from the hospital, with no technical detail published. The author of the post says rightly that
nothing links this attack to the experiment. In the hospital's case, Artex is the attacker's tool. In the experiment, it is the victim.

## The advice, made more precise

The post recommends three things: distrust what the agent reads, let a person approve real actions, and isolate the agent. All three are right. The Artex case adds a detail to the third.

Artex was already isolated, in a container and with a limited account. The harm passed through **what the jobs shared**: the records and the home folder. So the useful question is wider than "is the agent in a closed room?":

- What else is in the room? A password of another client, an old report?
- What stays in the room when the job ends?
- Who may open the door to the network?

For the person's approval, ask for it where an act is hard to undo. A person who approves forty commands an hour soon stops reading them.

## Why it matters to Softanza

Softanza takes the same position as the report: the protection is in the program, and the model's good will is an addition. Four of its rules answer the first two steps.

- An actor driven by a language model never receives the right to act on the world directly.
- An act decided from outside text alone is refused, and the refusal is written down.
- The address, the person or the file an act aims at must come from the code, from a declaration or from a checked reading.
- A program can run in a closed room of the operating system, with a list of folders, a memory limit, and the network closed unless it is granted. Passwords stay outside: the program asks, and its supervisor makes the call.

The third step brings a good test to add: run a first job that leaves a file behind, then a second one, and look at what the second one finds.

## What it prepares for later

- **One room for each job.** When one Softanza service works for several clients, each job receives its own folders, and they are emptied at the end. What must be kept goes out by a named door.
- **A visible list of agents.** A company will ask which of its agents read outside content, and which of them can act. Softanza's agents declare their rights in a file, so this list can be written by a program.

## What we do

The test of the clean start is sent to the desk that builds Softanza's security.

For your own agents, begin with one question: which of them read something written by a stranger, and can act afterwards?

## Sources

- [The report by Endor Labs](https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58), December 1, 2026
- [Artex's security advisories](https://github.com/BaaRai/ARTEX/security/advisories)
- [The hospital group's statement, reported by AOL](https://www.aol.com/articles/orlando-health-acknowledges-ai-enabled-160424000.html)
- Radar's entry on [what attackers write to their agents](2026-12-24-attackers-agent-conversations.md)
