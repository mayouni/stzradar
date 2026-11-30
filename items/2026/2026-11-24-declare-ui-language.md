# Declare, a language for user interfaces written by AI models and checked by its compiler: half the lines of React and eleven hidden checks of eleven in one run; Softanza measures Zayn and Haro's error messages the same way

```json
{
  "id": "2026-11-24-declare-ui-language",
  "date": "2026-11-24",
  "updated": "2026-11-30",
  "title": "Declare, a language for user interfaces written by AI models and checked by its compiler: half the lines of React and eleven hidden checks of eleven in one run; Softanza measures Zayn and Haro's error messages the same way",
  "kind": "release",
  "summary": "Declare, by David Temkin (co-founder of Laszlo Systems, which made OpenLaszlo), is a declarative language for user interfaces under the MIT licence: the program describes what the screen should be, and the system works out how to draw it. It is described as a UI language for you and your AI. Square brackets hold the tree of views (the parts of the screen, nested inside each other) and braces hold TypeScript, a typed form of JavaScript. A value written in braces is a constraint: the compiler finds what it depends on, and a change to any of those makes it recompute. There is no CSS, the separate style language of web pages. The same tree can be drawn in a web page, on a single drawing surface, or as a native Mac window, and runs in Node or the browser without a separate build step. It ships instructions for AI coding agents, a verifier in six stages, and error messages that each name the change that fixes them. In the author's comparison, done once, a ticket-buying app took 1,279 lines against 2,666 in React, a widely used library for web interfaces, and its first version that ran passed eleven hidden checks of eleven against six for React. The figures are the author's own.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "Code a model writes is usually judged by whether it looks right. A language whose structure the compiler can check, and whose every error message names its fix, lets the model correct itself before a person reads the result.",
    "maintainer": "Softanza has its own system for user interfaces (Zayn) and its own programming language (Haro), both meant to be written by models. Declare measures what that gives: lines written, compiler errors per build, and hidden checks passed by the first version that runs. The same three figures apply to a Zayn screen, and an error message that names its fix is a form whose share Haro can count."
  },
  "areas": ["zayn", "haro"],
  "domains": ["interfaces", "code"],
  "concerns": ["correctness", "clarity"],
  "actions": [
    {"area": "zayn", "do": "give a model one small Zayn application to build under hidden checks of its behaviour, as Declare's ticket-buying test does, and record the lines written, the compiler errors per build, and the checks passed by the first version that runs", "state": "routed", "dates": {"proposed": "2026-11-24", "routed": "2026-11-24"}},
    {"area": "haro", "do": "count, over a sample of sessions where an AI agent writes Haro, the share of Haro's error messages that name the change that fixes them, and give that form to the most frequent ones", "state": "in-progress", "dates": {"proposed": "2026-11-24", "routed": "2026-11-24", "in-progress": "2026-11-27"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "Declare", "url": "https://davidtemkin.github.io/declarelang/", "by": "David Temkin", "read": "2026-11-24"},
    {"title": "declarelang (repository)", "url": "https://github.com/davidtemkin/declarelang", "by": "David Temkin", "read": "2026-11-24"}
  ],
  "review_by": "2027-02-24",
  "tags": ["declare", "ui-language", "declarative", "constraints", "coding-agents", "diagnostics", "openlaszlo"]
}
```

## What happened

David Temkin, co-founder of Laszlo Systems and lead of the OpenLaszlo team, publishes Declare under the MIT licence,
which lets anyone use and change it. Declare is a declarative language for user interfaces: the program describes
what the screen should be, and the system works out how to draw it. It is presented as a UI language for you and your
AI.

Its argument: code that an AI model writes is usually checked by whether it looks like correct code, and looking
right is not the same as being right. In a small language where the views, the data they show, what depends on what,
and the layout are each part of the language itself, the compiler can check them.

```
App [ width = 400, height = 140,
    count: number = 0,
    onClick() { count = count + 1 },
    Text [ x = center, y = center,
        text = { `Clicked ${count} times` } ]
    ]
```

- **Structure and code are kept apart.** Square brackets hold the tree of views, the parts of the screen nested inside
  each other. Braces hold TypeScript, a form of JavaScript whose types are checked. A value written in braces is a
  constraint: the compiler finds what it depends on, and a change to any of those makes it recompute. In the example,
  the text changes each time `count` changes. There is no CSS, the separate style language of web pages, and so none
  of its selectors (rules that pick which parts a style applies to) or its cascade (the order in which styles override
  each other).
- **One tree, several places to draw it.** A web page, a single drawing surface (a canvas), or a native Mac window. It
  runs in Node, which runs JavaScript outside a browser, or in the browser, with no separate build step before it runs.
- **Made for AI models.** Declare ships a skill (instructions for AI coding agents) and an AGENTS.md file with the same
  purpose, a verifier that checks a program in six stages, an inspector that explains the values on a running screen,
  and error messages that each name the change that fixes them.

The author's figures: a calendar of 568 lines, 177 KB when compressed for sending, built with AI; a tracker holding
1,000,000 issues in 1,508 lines; and a ticket-buying app built by a model in both Declare and React, a widely used
library for web interfaces. The author marks the app's results as single runs: 1,279 lines against React's 2,666, and
a first version that ran passed eleven hidden checks of eleven against React's six. Over a hundred runs of that app,
build time went from 48 to 24 minutes and compiler errors per build from 32 to 6. The project describes itself as young
and changing quickly; the repository shows 906 commits, recorded changes.

## Why it matters to Softanza

Softanza holds the same conviction in two places: Zayn, its system for user interfaces, and Haro, its programming
language, are both meant to be written by models and checked by tools. Declare turns that conviction into three
figures a reader can compare: lines written, compiler errors per build, and hidden checks passed by the first version
that runs. A Zayn screen built by a model under hidden checks gives Softanza the same three figures.

An error message that names its own fix is the shortest path from an agent's error to its correction. Haro can count
how many of its error messages already have that form, and give it to the most frequent ones.

## What we do

- Route to Zayn: one small application built by a model under hidden checks of its behaviour, with the three figures.
- Route to Haro: the share of error messages that name their fix, over a sample of sessions where an agent writes Haro.
- Look again by 2027-02-24.

## Sources

- David Temkin, [Declare](https://davidtemkin.github.io/declarelang/) and its
  [repository](https://github.com/davidtemkin/declarelang), read 2026-11-24. The opening of the home page and the
  README were read in full, the rest of the home page through a summary; the language reference, the tour and the
  evaluation reports are kept for a second reading. All figures are the author's own.
