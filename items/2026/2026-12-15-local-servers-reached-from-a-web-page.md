# MCP servers reached from a web page: CircleCI's DNS rebinding and command injection, and FrontMCP's token check

```json
{
  "id": "2026-12-15-local-servers-reached-from-a-web-page",
  "date": "2026-12-15",
  "updated": "2026-12-29",
  "title": "MCP servers reached from a web page: CircleCI's DNS rebinding and command injection, and FrontMCP's token check",
  "kind": "security",
  "summary": "Between December 9 and 11, GitHub's advisory database added four critical advisories for CircleCI's MCP server and one high advisory for FrontMCP. A web page could reach CircleCI's local server through DNS rebinding, because it checked neither the Host nor the Origin header, and call its tools with the token the server held (fixed in 0.17.0); a file name passed to one tool ran as shell in the CI job (fixed in 0.16.1); and a client that sent Host: localhost with no Origin passed the later check (fixed in 0.19.2). FrontMCP accepted a token whatever its issuer and never checked its audience (fixed in 1.5.4).",
  "stance": "defend",
  "relevance": "medium",
  "level": "action",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A server on 127.0.0.1 is reachable from any web page the user opens: check the Origin header against a list, check the Host header, and require a token, even on loopback.",
    "maintainer": "Softanza's WebSocket server binds 127.0.0.1 by default and refuses an Origin outside its list. Give the list for every server a browser can reach."
  },
  "areas": ["stzlib", "security"],
  "domains": ["security", "agents", "web"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib", "do": "Weigh the Origin and Host checks of the engine's WebSocket server against these four advisories, with a test for each", "state": "routed", "dates": {"proposed": "2026-12-15", "routed": "2026-12-29"}},
    {"area": "security", "do": "Add a DNS-rebinding case and a missing-Origin case to the security desk's checks for every local server the estate ships, including any future MCP server", "state": "routed", "dates": {"proposed": "2026-12-15", "routed": "2026-12-29"}}
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "CircleCI MCP Server: DNS rebinding allows invocation of MCP tools using the server-held PAT (GHSA-jwj7-74jh-p5c4)", "url": "https://github.com/advisories/GHSA-jwj7-74jh-p5c4", "by": "GitHub Advisory Database", "read": "2026-12-15"},
    {"title": "CircleCI MCP Server: unauthenticated command injection in run_evaluation_tests (GHSA-m9x7-h9px-p447)", "url": "https://github.com/advisories/GHSA-m9x7-h9px-p447", "by": "GitHub Advisory Database", "read": "2026-12-15"},
    {"title": "CircleCI MCP Server: remote transport serves unauthenticated non-browser clients (GHSA-xv5j-cwgj-22r4)", "url": "https://github.com/advisories/GHSA-xv5j-cwgj-22r4", "by": "GitHub Advisory Database", "read": "2026-12-15"},
    {"title": "FrontMCP: transparent JWT issuer and audience validation bypass (GHSA-hvvp-67p3-j379)", "url": "https://github.com/advisories/GHSA-hvvp-67p3-j379", "by": "GitHub Advisory Database", "read": "2026-12-15"}
  ],
  "review_by": "2027-03-15",
  "tags": ["mcp", "dns-rebinding", "origin", "localhost", "jwt", "command-injection"]
}
```

## What happened

| advisory | package | what an attacker does | fixed in |
|---|---|---|---|
| GHSA-jwj7-74jh-p5c4, critical | CircleCI MCP server | A web page uses DNS rebinding to reach the local server, which checks neither Host nor Origin, and runs pipelines with the token the server holds. | 0.17.0 |
| GHSA-m9x7-h9px-p447, critical | CircleCI MCP server | A file name given to one tool is pasted unquoted into a shell command of the CI job, with the job's secrets. | 0.16.1 |
| GHSA-xv5j-cwgj-22r4, critical | CircleCI MCP server | The server binds every interface; a non-browser client sends `Host: localhost` and no Origin, and passes the check. | 0.19.2 |
| GHSA-hvvp-67p3-j379, high | FrontMCP | A token is accepted whatever its issuer, and its audience is never checked, so a token for one service opens another. | 1.5.4 |

The CircleCI advisories were first published by the project in July and August 2026; GitHub's database added them on
December 9 and 11, which is when most scanners see them.

## Why it matters to Softanza

These are four mistakes that any local server can make: trusting the loopback address, trusting a header the client
writes, pasting input into a shell, and checking a token's signature but not who it was made for. The local server
Softanza ships is its engine's WebSocket server, read on stzlib's main on 2026-12-15: it binds 127.0.0.1 unless told
otherwise, and refuses a handshake whose Origin is outside the list given with `SetAllowedOrigins`. A browser always
sends Origin, so that list is what closes the browser path: a program gives it for every server a browser can reach.

## What we do

- Propose to stzlib: weigh the server's Origin and Host checks against these four advisories, with a test for each.
- Propose to the security desk: a DNS-rebinding case and a missing-Origin case for every local server the estate ships.
- Look again by 2027-03-15.

## Sources

- GitHub Advisory Database, [GHSA-jwj7-74jh-p5c4](https://github.com/advisories/GHSA-jwj7-74jh-p5c4), [GHSA-m9x7-h9px-p447](https://github.com/advisories/GHSA-m9x7-h9px-p447), [GHSA-xv5j-cwgj-22r4](https://github.com/advisories/GHSA-xv5j-cwgj-22r4) and [GHSA-hvvp-67p3-j379](https://github.com/advisories/GHSA-hvvp-67p3-j379), added December 9 to 11, 2026.
