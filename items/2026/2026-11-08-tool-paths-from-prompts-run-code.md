# A prompt library ran any function a template named: tools must come from a registry

```json
{
  "id": "2026-11-08-tool-paths-from-prompts-run-code",
  "date": "2026-11-08",
  "updated": "2026-11-30",
  "title": "A prompt library ran any function a template named: tools must come from a registry",
  "kind": "security",
  "summary": "banks is a Python library for writing prompts, the text sent to an AI model, as templates. Up to version 2.4.2 it read a tool's import path, the name that locates a piece of code, from the text of a prompt template, and loaded and called whatever that path named when the model asked for the tool (CVE-2026-61536, rated high). Whoever could write a template, in a shared store of prompts or in a prompt fetched from elsewhere, could run code inside the application. Version 2.4.3 looks tools up only in a registry, a fixed list of tools that the program fills when it prepares the prompt.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "If your agent finds a tool from a name or path written in a prompt or a configuration file, look it up only in a list of tools you registered in your code.",
    "maintainer": "Check that every way an agent finds a tool goes through an explicit registry, never through loading code by a name built from text."
  },
  "areas": ["stzlib", "stzlib.intelligence", "stzlib.security"],
  "domains": ["agents", "security"],
  "concerns": ["trust"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "check that agents described in text find their tools only among tools registered in code, and add a guard, a test that runs with the library, showing that a tool named only in the agent's text is refused", "state": "routed", "dates": { "proposed": "2026-11-08", "routed": "2026-11-08" } }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    { "title": "GHSA-64vx-6h2c-rjh7: banks CompletionExtension tool import path", "url": "https://github.com/advisories/GHSA-64vx-6h2c-rjh7", "by": "GitHub Advisory Database", "read": "2026-11-08" },
    { "title": "The fix: resolve tool callables from an explicit registry", "url": "https://github.com/masci/banks/commit/e443f112b80a20ac24438afe4eb8f8a746a8396d", "by": "banks maintainers", "read": "2026-11-08" }
  ],
  "review_by": "2027-02-08",
  "tags": ["agents", "tools", "code-execution", "prompt-templates"]
}
```

## What happened

banks is a Python library for writing prompts, the text given to an AI model, as templates: texts with blanks that
the program fills before sending them. A template can declare the tools a model may call, that is, functions of the
program the model may ask to run. Each tool carried an import path, the name Python uses to find a module (a file of
code) and a function inside it. When the model asked for that tool, banks loaded the module the path named, took the
function, and called it with the arguments the model gave. Nothing checked the path.

A security advisory is a public notice of a flaw in a program. This one was published in the GitHub Advisory Database
on November 5, 2026 (CVE-2026-61536, the flaw's shared identifier; CVSS 7.5, a score of how serious it is, from 0 to
10). It names who could control the path: anyone who can write the body of a template, for example through a shared
store of prompts, files on shared storage, or prompts fetched over the network. An earlier fix, for a related flaw
in the same library, did not cover this path.

The fix in 2.4.3 registers each tool's function by name when the template is filled in, looks tools up only in that
registry, no longer loads anything named in text, and stops sending the path to the model.

## Why it matters to Softanza

Softanza has declarative agents: an agent described as text, which names the tools it may use. The pattern that
failed here is general. When text names code, and the program finds that code by the name while it runs, whoever
writes the text chooses the code. The remedy is general too, and it is the one the maintainers chose: the text may
only pick among tools that the program's code registered beforehand.

The action asks the part of Softanza that owns its agents to confirm that they find their tools this way, and to keep
a guard, a test that runs with the library, that proves a tool named only in text is refused.

## What we do

- Propose to the intelligence part of stzlib, Softanza's library, through Central (the session that coordinates
  Softanza's work across its repositories), the check and the guard above.

## Sources

- GitHub Advisory Database, [GHSA-64vx-6h2c-rjh7](https://github.com/advisories/GHSA-64vx-6h2c-rjh7), published there
  on November 5, 2026 (the maintainers' advisory dates from June 26, 2026), read 2026-11-08.
- The fix, [masci/banks@e443f11](https://github.com/masci/banks/commit/e443f112b80a20ac24438afe4eb8f8a746a8396d),
  read 2026-11-08.

## Corrections

- 2026-11-09: the paragraph on Softanza now says what holds and what is proposed, in affirmative sentences; the facts are unchanged.
- 2026-11-09: placed on the estate map, with the domains and concerns it touches; the facts are unchanged.
- 2026-11-09: each proposal now carries the day it reached each stage, read from this repository's history; the facts are unchanged.
