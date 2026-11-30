# Two MCP clients let a malicious server obtain a token meant for another server

```json
{
  "id": "2026-11-08-mcp-oauth-resource-check",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "Two MCP clients let a malicious server obtain a token meant for another server",
  "kind": "security",
  "summary": "MCP (Model Context Protocol) is a standard way for an AI agent, the client, to use tools offered by programs called MCP servers. Two security advisories published on November 5, 2026 describe the same flaw in two MCP clients, the Go library mcp-go before 1.2.1 and the ChatCLI agent before 1.215.2. When it asked for a token, a string that proves the user signed in, the client took the resource the token was for from the server's own description of itself, without checking that this resource matched the server it had connected to. A malicious MCP server could name another server that uses the same sign-in service, have the user sign in, and reuse the token it received to act on that other server.",
  "stance": "defend",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "If you use mcp-go or ChatCLI, update to mcp-go 1.2.1 or ChatCLI 1.215.2, and sign in only to MCP servers you chose yourself.",
    "maintainer": "Before an MCP client asks for a token, it must check that the resource the server declares is the server address it connected to."
  },
  "areas": ["stzlib", "haro"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib", "do": "record as a requirement for any MCP client Softanza builds: the declared resource is checked against the configured server address before a token is requested, with a guard, a test that runs with the library, showing that a server whose resource does not match is refused", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "GHSA-h3x9-8c36-m89w: mcp-go OAuth protected resource metadata not validated", "url": "https://github.com/advisories/GHSA-h3x9-8c36-m89w", "by": "GitHub Advisory Database", "read": "2026-11-08" },
    { "title": "GHSA-2gm2-hpg7-78f2: ChatCLI MCP OAuth resource indicator", "url": "https://github.com/advisories/GHSA-2gm2-hpg7-78f2", "by": "GitHub Advisory Database", "read": "2026-11-08" },
    { "title": "MCP specification 2026-07-28: Authorization", "url": "https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization", "by": "Model Context Protocol", "read": "2026-11-08" }
  ],
  "review_by": "2027-02-08",
  "tags": ["mcp", "oauth", "agents", "tokens"]
}
```

## What happened

Some words first. **MCP**, the Model Context Protocol, is a standard way for an AI agent to use tools: the agent's
program is the **client**, and each program that offers tools is an MCP **server**. Some servers ask the user to sign
in. They use **OAuth**, a common standard for signing in: the user signs in at an **authorization server**, a separate
service that checks who they are, and the client receives a **token**, a string that proves the sign-in and is valid
for one named **resource**, one server.

When an MCP client meets a server that needs a sign-in, it reads the server's protected resource metadata, a short
description the server publishes about itself, which names the resource the token is for. The client then asks the
authorization server for a token for that resource.

A security advisory is a public notice of a flaw in a program. A CVE number is the shared identifier given to such a
flaw, and a CVSS score rates how serious it is, from 0 to 10. The two advisories (CVE-2026-123272 for mcp-go,
CVE-2026-123271 for ChatCLI, both CVSS 5.1, unreviewed by GitHub at the time of reading) say both clients used the
declared resource as given. A malicious server could declare a different, legitimate server as its resource. The
user's sign-in then produced a token valid on that other server; the malicious server received it and could replay
it, that is, use it again on the server it was really for. The fixes check the declared resource against the server
address the client was set up with.

We also read the current MCP authorization specification, the document that defines how sign-in works in MCP. It
requires a client to send the server's canonical URI (its one official address) as the resource in its requests for
a token, and to check the issuer, the name of the authorization server that gave the token. In the pages we read, it
does not state the comparison of the declared resource with the server address as a separate requirement. That is our
reading of the pages, not a statement from the specification's authors.

## Why it matters to Softanza

Softanza's programmers use MCP clients every day through their coding agents, and Softanza may build its own client.
We propose it as a requirement for every MCP client Softanza builds: the declared resource is checked against the
configured server address, with a guard, a test that runs with the library, that proves a server whose resource does
not match is refused. It costs one sentence and one guard.

## What we do

- Propose to stzlib, Softanza's library, through Central (the session that coordinates Softanza's work across its
  repositories), the requirement and the guard above, for any MCP client it builds.

## Sources

- GitHub Advisory Database, [GHSA-h3x9-8c36-m89w](https://github.com/advisories/GHSA-h3x9-8c36-m89w) and
  [GHSA-2gm2-hpg7-78f2](https://github.com/advisories/GHSA-2gm2-hpg7-78f2), published November 5, 2026, read 2026-11-08.
- Model Context Protocol, [Authorization, revision 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization),
  with its pages on server discovery and security considerations, read 2026-11-08.

## Corrections

- 2026-11-09: the paragraph on Softanza now says what holds and what is proposed, in affirmative sentences; the facts are unchanged.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
