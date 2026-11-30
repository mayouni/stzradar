# A tool bridge open to the network: ruflo's MCP bridge ran commands for anyone who could reach it, and a block list guarded one route of three; Softanza checks every route to a tool the same way

```json
{
  "id": "2026-11-29-ruflo-mcp-bridge-rce",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "A tool bridge open to the network: ruflo's MCP bridge ran commands for anyone who could reach it, and a block list guarded one route of three; Softanza checks every route to a tool the same way",
  "kind": "security",
  "summary": "On November 24, 2026 GitHub published a critical security advisory, a public notice of a flaw (GHSA-c4hm-4h84-2cf3, CVE-2026-59726), for ruflo, a package on npm that coordinates AI agents. Its default Docker Compose settings, the file that starts its services in containers, made an MCP bridge (a server that lets an agent call tools over the Model Context Protocol) and a MongoDB database answer on every network interface of the machine. The bridge's /mcp route asked for no credential, so anyone who could reach the port could call the terminal tool, read every model provider key (the secret keys that pay for AI services) in the container, and write a pattern into the database that steers later answers for all users. A block list that named the terminal tool was applied in one flow, and the two /mcp routes went around it. Version 3.16.3 answers only on the machine itself (loopback) by default, requires a bearer token, a secret sent with each request, for a public address, allows the terminal tool only by a setting on the server, and turns the database's login on.",
  "stance": "defend",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user"],
  "notice": {
    "developer": "A rule that blocks a tool belongs at the one place every call passes through. Count the routes that reach a tool, then call the blocked tool through each one.",
    "user": "If you run ruflo below 3.16.3 with its Docker Compose file, close ports 3001 and 27017, upgrade, replace your model provider keys, and review the stored patterns: an upgrade leaves a planted pattern in place.",
    "maintainer": "The package's name appears nowhere in Softanza's code. The advisory gives two guards, tests that run with the library, for any Softanza service that listens on a port: a start with default settings answers only on the machine itself (loopback), and a start on every network interface with no credential set is refused."
  },
  "areas": ["security", "agents", "haroserv"],
  "domains": ["agents", "security", "web"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "add a guard for each Softanza service that listens on a port: started with its default settings it answers only on the machine itself (loopback), and a start on every network interface with no credential set is refused before the port opens", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}},
    {"area": "stzlib.agentic", "do": "show with a guard that a tool an agent file forbids is refused through every route that can reach it, by calling it once through each route", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "ruflo MCP bridge allows unauthenticated remote code execution in default Docker Compose deployments (GHSA-c4hm-4h84-2cf3)", "url": "https://github.com/advisories/GHSA-c4hm-4h84-2cf3", "by": "GitHub Advisory Database", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["mcp", "advisory", "remote-code-execution", "defaults", "agent-orchestration", "memory-poisoning"]
}
```

## What happened

GitHub's advisory database, its public list of security flaws in software packages, published GHSA-c4hm-4h84-2cf3 on
November 24, 2026, rated critical, for `ruflo`. The same flaw is also listed as CVE-2026-59726, the number given to it
in the shared catalogue of known flaws. `ruflo` is a package distributed on npm, the main store of JavaScript
packages, that coordinates AI agents, programs in which a model acts by calling tools. Every version below 3.16.3 is
affected.

The package ships a Docker Compose file, which starts its services in containers (separate packaged environments).
Among its services is an MCP bridge: a server that offers tools to an agent over the Model Context Protocol (MCP), a
standard way for an agent to call tools. With the file's default settings:

- **The bridge listened on every network interface.** The MCP bridge and the MongoDB database behind it answered on
  all network addresses of the host machine, so other machines could reach them, and not only the machine itself.
- **The route asked for no credential.** `POST /mcp` accepted a tool call from any sender, with no password or token.
  One of the tools runs a terminal command inside the bridge's container.
- **The block list guarded one route.** A list that named the terminal tool was checked in the autopilot flow, one of
  the package's ways of running tools; the two `/mcp` routes went around it.

A sender who reached the port could run commands as the container's user, read every model provider key (the secret
keys that pay for AI services) from its settings, start groups of agents that spend the victim's keys, and write a
pattern into the learning store, the database whose stored patterns steer later answers, for every user of that
installation. The advisory is explicit on the last point: installing the fixed version leaves a planted pattern where
it is, so operators check the store and remove such patterns.

Version 3.16.3 answers only on loopback by default, the address reachable from the same machine alone. It refuses a
public address set without a bearer token, a secret the caller sends with each request, and compares that token in
constant time, so the time of the check reveals nothing about it. It allows the terminal tool only when a setting on
the server says so, turns the database's login on, runs the container read-only, and adds checks of the Compose
defaults to the tests that run on every change to its code.

## Why it matters to Softanza

Softanza's agents act through tools, and its servers listen on ports, so the three faults are three questions any of
its services can be asked. What was checked on November 29, by reading the main branch of Softanza's library:

- The package's name appears nowhere in Softanza's library.
- Radar's own MCP tool, the one through which agents read this news service, talks over standard input and output,
  the text channels of a program started on the same machine; it opens no port.
- Softanza's application backend answers on the network address its caller names, documents the difference between
  loopback and every interface, and signs with a key held in an environment variable.

The advisory's lesson is about where a rule is placed. A block list written beside one flow protects that flow. A rule
placed where every call passes protects the tool. Softanza's governed actor, the part that checks each act of an agent
against rules, decides each act at the moment it is asked for; the guard proposed here, a test that runs with the
library, shows that with a call through every route. The second lesson is about memory: a store that shapes later
answers is part of what an attacker can write to, so recovering from an intrusion includes reading that store.

## What we do

- Propose to the security part of the library a guard on default network settings: loopback by default, and a refused
  start for a public address with no credential.
- Propose to the agents part of the library a guard that calls a forbidden tool through every route.
- Look again by 2027-02-28.

## Sources

- GitHub Advisory Database, [GHSA-c4hm-4h84-2cf3](https://github.com/advisories/GHSA-c4hm-4h84-2cf3)
  (CVE-2026-59726), published November 24, 2026, read 2026-11-29 in full through GitHub's advisory API. The finding
  is credited there to a researcher at Noma Security.
