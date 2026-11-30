# A tool bridge open to the network: ruflo's MCP bridge ran commands for anyone who could reach it, and a block list guarded one route of three; Softanza checks every door of a tool the same way

```json
{
  "id": "2026-11-29-ruflo-mcp-bridge-rce",
  "date": "2026-11-29",
  "updated": "2026-11-30",
  "title": "A tool bridge open to the network: ruflo's MCP bridge ran commands for anyone who could reach it, and a block list guarded one route of three; Softanza checks every door of a tool the same way",
  "kind": "security",
  "summary": "On November 24, 2026 GitHub published a critical advisory (GHSA-c4hm-4h84-2cf3, CVE-2026-59726) for ruflo, an agent orchestration package on npm. Its Docker Compose defaults bound an MCP bridge and a MongoDB store to every network interface, and the bridge's /mcp route asked for no credential, so anyone who could reach the port could call the terminal tool, read every model provider key in the container, and write a pattern into the store that steers later answers for all users. A block list that named the terminal tool was applied in one flow and bypassed by the two /mcp routes. Version 3.16.3 binds loopback by default, requires a bearer token for a public bind, gates the terminal tool on the server, and turns the store's authentication on.",
  "stance": "defend",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user"],
  "notice": {
    "developer": "A rule that blocks a tool belongs at the one place every call passes through. Count the routes that reach a tool, then call the blocked tool through each one.",
    "user": "If you run ruflo below 3.16.3 with its Docker Compose file, close ports 3001 and 27017, upgrade, replace your model provider keys, and review the stored patterns: an upgrade leaves a planted pattern in place.",
    "maintainer": "Softanza's code is clear of the package. The advisory gives two guards for any Softanza service that listens: a default start answers on loopback only, and a start on every interface with no credential set is refused."
  },
  "areas": ["security", "agents", "haroserv"],
  "domains": ["agents", "security", "web"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "add a guard for each Softanza service that listens on a port: started with its defaults it answers on loopback only, and a start on every interface with no credential set is refused before the port opens", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-30"}},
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

GitHub's advisory database published GHSA-c4hm-4h84-2cf3 on November 24, 2026, rated critical, for `ruflo`, an agent
orchestration package distributed on npm. Every version below 3.16.3 is affected.

The package ships a Docker Compose file. With its defaults:

- **The bridge listened on every interface.** The MCP bridge and the MongoDB store behind it were bound to all
  network interfaces of the host.
- **The route asked for no credential.** `POST /mcp` accepted a tool call from any sender. One of the tools runs a
  terminal command inside the bridge's container.
- **The block list guarded one route.** A list that named the terminal tool was applied in the autopilot flow; the
  two `/mcp` routes went around it.

A sender who reached the port could run commands as the container's user, read every model provider key from its
environment, start agent swarms on the victim's keys, and write a pattern into the learning store that steers
later answers for every user of that instance. The advisory is explicit on the last point: a patched redeploy
leaves a planted pattern where it is, so operators audit and purge the store.

Version 3.16.3 binds loopback by default and refuses a public bind made without a token, compares the bearer token in
constant time, gates the terminal tool on the server behind an explicit setting, turns the store's authentication
on, runs the container read-only, and adds regression checks on the Compose defaults to its continuous integration.

## Why it matters to Softanza

Softanza's agents act through tools, and its servers listen on ports, so the three faults are three questions any
of its services can be asked. What was checked on November 29, read-only, on the library's main branch:

- The package's name appears nowhere in Softanza's library.
- Radar's own MCP tool speaks over standard input and output; it opens no port.
- The application backend binds the interface its caller names, documents loopback against every interface, and
  signs with a key held in a variable.

The advisory's lesson is about where a rule lives. A block list written beside one flow protects that flow. A rule
placed where every call passes protects the tool. Softanza's governed actor decides each act at the moment it is
asked for; the guard proposed here shows that with a call through every route. The second lesson is about memory:
a store that shapes later answers is part of what an attacker can write to, so recovering from an intrusion
includes reading that store.

## What we do

- Propose to the security side a guard on listening defaults: loopback by default, and a refused start for a
  public bind with no credential.
- Propose to the agents side a guard that calls a forbidden tool through every route.
- Look again by 2027-02-28.

## Sources

- GitHub Advisory Database, [GHSA-c4hm-4h84-2cf3](https://github.com/advisories/GHSA-c4hm-4h84-2cf3)
  (CVE-2026-59726), published November 24, 2026, read 2026-11-29 in full through GitHub's advisory API. The finding
  is credited there to a researcher at Noma Security.
