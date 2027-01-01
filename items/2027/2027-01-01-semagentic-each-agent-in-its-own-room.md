# Semagentic: each agent works in its own closed room, and the plan shows where information goes

```json
{
  "id": "2027-01-01-semagentic-each-agent-in-its-own-room",
  "date": "2027-01-01",
  "title": "Semagentic: each agent works in its own closed room, and the plan shows where information goes",
  "kind": "release",
  "summary": "Semagentic is a free editor to build AI agents, join them in a plan, and open them to visitors on a web page, Telegram, Slack or Discord. Each agent runs in its own container, with its own files and tools; passwords stay outside; and a door checks every address it contacts. Radar read its documents and the main parts of its code: the separation is carefully made, and its authors write its limits plainly. One of these limits is the lesson. Every agent may respect its rights, and a private detail may still leave, passed from the agent that reads the memory to the agent that searches the web. The plan already contains this path, so a program can find it before the agents start.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "developer",
    "user",
    "maintainer"
  ],
  "notice": {
    "developer": "Draw your agents and their links. Then look for each path that goes from a private source to a tool that talks to the outside, across several agents.",
    "user": "Before you tell something personal to a public assistant, ask what it remembers, and which outside services receive your words.",
    "maintainer": "In a list of permitted addresses, decide what an empty list means, and write it. \"Nothing is permitted\" is the safe meaning."
  },
  "areas": [
    "agents",
    "security",
    "stzlib.security",
    "softanza"
  ],
  "domains": [
    "agents",
    "security"
  ],
  "concerns": [
    "trust",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "In a plan of several agents, find before the start each path from a private source to an outside recipient, and ask a person to accept it by name; give an empty list of addresses one meaning, nothing.",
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
      "title": "Semagentic, code and documents at 0631d49",
      "url": "https://github.com/semagentic/semagentic",
      "by": "semagentic",
      "read": "2027-01-01"
    },
    {
      "title": "The announcement",
      "url": "https://lnkd.in/gHAfz6MG",
      "by": "Chai Chaoweeraprasit",
      "read": "2027-01-01"
    }
  ],
  "review_by": "2027-07-01",
  "tags": [
    "agents",
    "sandbox",
    "egress",
    "workflow",
    "mcp",
    "memory",
    "telegram",
    "data-leak"
  ]
}
```

## What happened

On December 31, 2026, Semagentic published its version 0.1.0, free under the MIT licence. It is an editor: a person draws boxes, one for each agent, and joins them with arrows. Each box receives a model, its instructions,
its tools and its documents. The result can answer visitors in a web page or in a messaging service, by text or by voice, and can also work at fixed hours.

Its authors put security first in the design, and the code follows the documents.

## How the protection works

- **One closed room for each agent.** Each agent runs in its own container: its own folder, a locked system disk, no special rights. Two agents exchange messages only along the arrows that were drawn.
- **The passwords stay outside.** The agent asks another program, the gateway, to make a call. The gateway adds the password itself, so the agent never holds it.
- **One guarded exit.** Every connection to the outside passes a door with a list of permitted addresses. The door asks again at each request, so a right that is withdrawn stops at once.
- **A tool is approved as it was read.** When the name or the description of an outside tool changes, its use stops until a person reads it again.
- **A shared agent arrives with no rights.** The file that carries an agent holds the name of a password and never its value, and it holds no approval. On the new computer, a person must approve each tool again.

## The lesson: the path that no single agent shows

Take a travel assistant made of two agents. The first speaks with the visitor and remembers their preferences. The second searches the web. Each has exactly the rights it needs, and each respects them.

The visitor says: "I travel for my treatment in Lyon." The first agent passes the sentence to the second, which puts it into a search. The address of the search service is permitted, and the tool is permitted. **Every check is
green, and a private fact is now with an outside company.**

Semagentic's documents describe this case, and ask the person in charge to review every such path by eye. With three boxes this is easy. With fifteen it is work for a program: the arrows, the sources and the tools are
already written in the plan, so the program can follow them and list each path **before the agents start**.

## Two details to remember

- **The meaning of an empty list.** In the code of the door, an empty list of addresses permits everything. The documents add that the project list is never empty, and that a channel which names no address may reach all. A safer habit
  is to read an empty list as "nothing".
- **One list for the whole project.** The permitted addresses are shared by all the agents of a project, so an address opened for one is open for the others. A list for each agent would follow the same principle as the rooms.

## Why it matters to Softanza

- **The same principles, by another team.** Softanza also describes its agents as a plan that a program verifies before the start, and it keeps passwords with a separate broker.
- **A question for the plan.** Most checks follow what comes in: can a hostile text lead to an act? The same plan can answer the opposite question: can a private fact lead outside?
- **Agents that people share.** A file that carries the work and leaves the consents behind is the right form for an exchange of agents.

## What it prepares for later

An assistant in a clinic or a town hall will have several agents. Its manager could receive one page before the opening: "these two paths lead from a private record to an outside service; do you accept each of them?"

## What we do

- RADAR-PRIVATEPATH-01, to the security desk.
- Look again by 2027-07-01.

## Sources

- [Semagentic](https://github.com/semagentic/semagentic), MIT: README, the architecture document (sections 1, 7 and 9), and the code of the door, the containers and the project file, read at `0631d49`. Its tests were read by name.
- Chai Chaoweeraprasit, [the announcement](https://lnkd.in/gHAfz6MG). The travel example is Radar's.
