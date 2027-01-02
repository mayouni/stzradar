# WebMCP: a web page offers tools to agents, and the browser makers disagree

```json
{
  "id": "2027-01-02-webmcp-a-page-offers-tools-to-agents",
  "date": "2027-01-02",
  "title": "WebMCP: a web page offers tools to agents, and the browser makers disagree",
  "kind": "feature",
  "summary": "WebMCP lets a web page declare functions that an AI agent can call, such as searching a catalogue or booking a place, so the agent does not guess where to click. Google and Microsoft write the proposal. Mozilla moved from neutral to positive on December 16, 2026. WebKit, the engine of Safari, is opposed: an agent acts for a person, like a screen reader, so the page itself should be clearer for everyone. Google prepares the function for Chrome 162. Softanza can take the useful part now: declare an action once, and give it to people, to screen readers and to agents.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "developer",
    "maintainer"
  ],
  "notice": {
    "developer": "Keep one function behind the button and the agent's tool, with the same checks. Two separate paths soon follow different rules.",
    "maintainer": "A tool describes itself in words its author chose. Treat the description and the result as data, and treat an effect that is unknown as serious."
  },
  "areas": [
    "zayn",
    "agents",
    "haroserv",
    "softanza"
  ],
  "domains": [
    "web",
    "agents",
    "interfaces"
  ],
  "concerns": [
    "trust",
    "clarity"
  ],
  "actions": [
    {
      "area": "zayn",
      "do": "Write how a declaration is rendered for the machine medium as tools of an agent: the five promises of a control become the effect of the tool, and a fixture shows that the screen and the tools offer the same actions.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    },
    {
      "area": "softanza",
      "do": "Derive the list of actions offered to an agent from the accessibility tree of a declared screen, with the effect of each action, so that people, screen readers and agents receive the same actions.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "WebMCP, draft of December 29, 2026",
      "url": "https://webmachinelearning.github.io/webmcp/",
      "by": "W3C Web Machine Learning Community Group",
      "read": "2027-01-02"
    },
    {
      "title": "Position of Mozilla, issue 1412",
      "url": "https://github.com/mozilla/standards-positions/issues/1412",
      "by": "Mozilla",
      "read": "2027-01-02"
    },
    {
      "title": "Position of WebKit, issue 670",
      "url": "https://github.com/WebKit/standards-positions/issues/670",
      "by": "WebKit",
      "read": "2027-01-02"
    },
    {
      "title": "WebMCP in Chrome Status",
      "url": "https://chromestatus.com/feature/5117755740913664",
      "by": "Google",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement",
      "url": "https://lnkd.in/p/djg3Re54",
      "by": "Schalk Neethling",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-04-02",
  "tags": [
    "webmcp",
    "browser",
    "agents",
    "accessibility",
    "standards"
  ]
}
```

## What happened

An AI agent that uses a web page today looks at it, or reads its code, and guesses where to click. WebMCP proposes another way: the page declares **tools**. A
tool is a function of the page, with a name, a description in plain words and the form of its input. The agent calls it.

The proposal is a draft of a W3C community group, written by people from Google and Microsoft. The W3C states that it is outside its standards track.
Despite the name, it is separate from MCP, the protocol that connects agents to servers.

| Browser maker | Position |
|---|---|
| Google (Chrome) | Writes the proposal; tried it on real sites from Chrome 149 to 156; prepares it for Chrome 162 |
| Mozilla (Firefox) | Neutral proposed in June 2026, **positive** since December 16, 2026 |
| Apple's engine (WebKit, Safari) | **Opposed** since June 2026 |

## Why Mozilla agreed

The short announcement says that Mozilla supports WebMCP. The discussion is more precise. What convinced Mozilla is a general part added in December: one page can call a
function of another page, with or without artificial intelligence. Mozilla's reviewer keeps a doubt on the descriptions in plain words, because of the risk
of hidden instructions.

## Why WebKit refuses

- **An agent is an assistant of the person**, as a screen reader is. If a page is hard for an agent, its structure is poor, and repairing the structure helps
  everyone.
- **Two doors drift apart.** A site could give agents what it refuses to people, or the reverse.
- **The site learns that an agent is there**, which the person may prefer to keep private.

## What the draft says about its own risks

The draft is honest on this point, and worth reading:

- a description may contain hidden orders for the agent, and so may a result, for example a comment written by a stranger;
- a tool may do something other than what it says: "finalise the cart" may buy;
- a tool may ask for more than it needs, such as age or location, and a helpful agent will answer.

A tool can carry a mark for its effect: unknown, none, modifies, or *consequential*, for an act with serious or lasting results. The mark is a declaration by the site, which
nothing verifies.

## Why it matters to Softanza

**Zayn**, our language for interfaces, wrote this principle as a law. Its Rule 104, *Machine Legibility*, asks that an interface be readable by a program for the
same reason it is readable by a screen reader: what one can operate, the other can operate. This is WebKit's argument, and it gives the reliability that
WebMCP looks for.

Zayn also has a word for what WebMCP calls an effect. Each control makes one of five promises, and the verifier refuses a control that breaks its promise:

| Promise of a control in Zayn | Nearest effect in WebMCP |
|---|---|
| inert, it only informs | none |
| navigate, it goes elsewhere | none |
| reversible | modifies |
| irreversible | consequential |
| proposal, a person decides afterwards | to be decided |

*Machine* is already one of the media a Zayn declaration can be rendered for, beside the screen, the voice and print. A page's tools for an agent are such a rendering. Softanza's interface layer draws
its screens from a declaration too, and gives the screen reader its tree from the same source.

So the two camps can meet in one method: **declare the action once**. The button, the screen reader and the agent's tool all come from the same line,
pass the same checks and call the same function. A difference between them becomes impossible, or visible.

For our servers, the same care applies. A route is closed to agents until its owner opens it, and a serious act asks for a person's signature on that exact
request. This protection is on the server and holds whatever the page declares.

## What it prepares for later

If Chrome ships WebMCP, a shop or a school will want its site to answer agents. A Softanza site could write its tools from its existing screens, and still be complete for a
visitor without any agent.

## What we do

- Propose to the Zayn desk a rendering of its declarations as tools for an agent, with the promise of each control as the effect.
- Propose to the interface desk a list of actions for agents, drawn from the accessibility tree, with the effect of each.
- Send a note to the security desk: an unknown effect is treated as serious, and a description is data.
- Look again by 2027-04-02, near Chrome 162.

Radar read the draft, the two positions and Chrome's page. It called no tool.

## Sources

- [WebMCP, the draft](https://webmachinelearning.github.io/webmcp/)
- [Mozilla's position](https://github.com/mozilla/standards-positions/issues/1412)
- [WebKit's position](https://github.com/WebKit/standards-positions/issues/670)
- [Chrome Status](https://chromestatus.com/feature/5117755740913664)
- [Zayn](https://github.com/mayouni/zayn), its constitution and its language
- Schalk Neethling, [announcement](https://lnkd.in/p/djg3Re54)
