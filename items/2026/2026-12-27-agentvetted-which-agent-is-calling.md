# Agentvetted: which agent is knocking at the door of your server?

```json
{
  "id": "2026-12-27-agentvetted-which-agent-is-calling",
  "date": "2026-12-27",
  "title": "Agentvetted: which agent is knocking at the door of your server?",
  "kind": "release",
  "summary": "AI agents now call websites and services for us, and anyone can write the name of a famous agent on a request. Agentvetted, a free tool by Abdul Haseeb Dharwarwala, checks who is calling. It verifies the agent's signature, following a method called Web Bot Auth that the internet's standards body is preparing. For an agent that does not sign, it compares the address of the caller with the list that its company publishes. Its best idea is its honesty: it never calls an agent trusted, it lists what was proved, and the owner's own rules decide. Softanza's servers check signatures between machines that already share a secret; meeting an unknown agent is the next case.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A signature says who sends the request. It leaves open what the request asks and whether the agent may do it. Decide those with your own rules, for each route.",
    "maintainer": "Keep three answers apart: proved by a signature, matched by its address, unknown. One word such as trusted hides the difference."
  },
  "areas": ["softanza", "agents", "haroserv"],
  "domains": ["agents", "security", "web"],
  "concerns": ["trust"],
  "actions": [
    {"area": "stzlib.security", "do": "weigh a check of unknown agents at the application server: read a Web Bot Auth signature, say what was proved, and let a rule for each route decide", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "agentvetted", "url": "https://github.com/abdulhaseeb-dharwa/agentvetted", "by": "Abdul Haseeb Dharwarwala", "read": "2026-12-27"},
    {"title": "HTTP Message Signatures for automated traffic, draft 01", "url": "https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/", "by": "IETF, Web Bot Auth working group", "read": "2026-12-27"},
    {"title": "RFC 9421, HTTP Message Signatures", "url": "https://www.rfc-editor.org/rfc/rfc9421.txt", "by": "IETF", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["agents", "identity", "signatures", "web-bot-auth", "rfc-9421", "open-source"]
}
```

## What happened

A request on the web carries a line where the caller writes its name. Anyone can write "ClaudeBot" or "Googlebot" there.
Agentvetted, published on 2026-12-24, checks the name in two ways.

| the caller | how it is checked | the answer |
|---|---|---|
| signs its request | the signature is verified with the public key that the agent publishes on its own site | verified |
| gives a known name, unsigned | its address is compared with the list that the company publishes | matched, or wrong and always refused |
| gives no known name | nothing to compare | unknown |

The method of the signature is called **Web Bot Auth**. A working group of the IETF, which writes the internet's standards,
is preparing it; the text is a draft. It rests on RFC 9421, a finished standard for signing web requests.

The owner of the server then writes rules in a small file: this company may enter here, that key is refused, anything else
is refused by default.

The tool is written in Rust and can be used from Rust, Python and JavaScript, under free licences. The project is two weeks
old, with one author. Its repository holds about 300 tests, and its list of companies, read on 2026-12-27, names Google,
Microsoft's Bing, Apple, OpenAI, Perplexity and Anthropic.

## What a signature proves

It proves **who** sends, and to which site. In the requests that this tool signs, it covers the site, the action and the
path. The content of the request and the part of the address after the question mark stay outside. So a signed "book a room"
proves the agent, and the details of the booking rest on the encrypted connection.

It also leaves the main question open: did a person ask this agent to do this? For a payment, the server needs that answer
too.

## Why it matters to Softanza

Softanza already signs requests between machines that know each other: both hold the same secret, the content is covered, and
a copied request is refused. An unknown agent arrives with no shared secret. It brings a public key, so the server needs to
fetch it, check it, and say what it proved.

The same tool serves the other side. When a Softanza agent visits a service, a signature lets the service know it.

## What it prepares for later

- **A door for agents** in Softanza's application server, with a rule for each route: reading is open to known agents,
  ordering asks for a signature, paying asks for a person's agreement.
- **A name for each Softanza agent**, published by the person or the company that runs it.
- **Three words in every report**: proved, matched, unknown.

## What we do

- Send to the security desk: a check of unknown agents at the server.
- Look again by 2027-06-27, for the progress of the standard.

## Sources

- [agentvetted](https://github.com/abdulhaseeb-dharwa/agentvetted), Abdul Haseeb Dharwarwala, read at version 1.0.1.
- [HTTP Message Signatures for automated traffic](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/),
  IETF draft 01, 2026-10-29.
- [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.txt), HTTP Message Signatures.
- First seen in the author's LinkedIn post of 2026-12-26.
