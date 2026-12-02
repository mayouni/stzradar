# Laravel for Rust: a web framework that turns its safety rules into compile errors, for code agents write

```json
{
  "id": "2026-12-02-laravel-for-rust",
  "date": "2026-12-02",
  "title": "Laravel for Rust: a web framework that turns its safety rules into compile errors, for code agents write",
  "kind": "release",
  "summary": "Laravel, the PHP web framework, released the first beta of Laravel Rust on 2026-12-01: routing, middleware, sessions, authentication, database models, queues, mail, durable workflows and testing helpers, near parity with Laravel PHP, built on Axum and Tokio and measured 18 times faster than Laravel PHP on Laravel Cloud. Its stated premise is that people will increasingly neither write nor read application code at scale, so guardrails, a strict compiler and built-in conventions matter more. Every request input must declare who may submit it or the code does not compile; passwords and their hashes are types that stay redacted in logs and cannot be sent in a response; values written inside a raw SQL query become bound parameters at compile time; related records are loaded only when asked for; and every new application ships with skills that tell coding agents how to write and test it.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza already holds several of these rules: a secret object that redacts itself in every output and reveals its value only to an effectful actor, agents governed by declared rules, and a library meant to be written correctly by agents. Laravel's lesson is where the rule lives: in the compiler, where a missing authorization or a secret sent to a log is refused before the program runs. For Softanza that place is Haro's checker.",
    "learner": "A web framework gives an application its common parts: routes from addresses to code, forms, a database layer, queues for background work. A compile-time guarantee is a rule the compiler checks before the program runs, so the mistake never reaches users; a run-time check catches it only when that line runs."
  },
  "areas": ["softanza", "haro"],
  "domains": ["code", "web", "agents"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "haro", "do": "weigh two checker rules after Laravel Rust: a secret type whose value the checker refuses to pass to output, logs or serialisation (the rule Softanza's secret object applies today when the program runs), and a request input that must name who may submit it, or the file does not pass haro check", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "stzlib", "do": "the SQL desk: weigh a query form where a value written inside the query text always becomes a bound parameter, a list expands into one parameter per item, and text is never joined into the SQL, so injection is excluded by the form itself", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "softanza", "do": "Central: weigh shipping, with every new Softanza or Haro project, the skills that tell a coding agent how to write and test code in it, as Laravel does for every new application", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Introducing Laravel for Rust", "url": "https://laravel.com/blog/introducing-laravel-for-rust", "by": "Taylor Otwell, Laravel", "read": "2026-12-02"},
    {"title": "Laravel Rust documentation", "url": "https://laravel.com/rust/docs", "by": "Laravel", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["laravel", "rust", "web-framework", "compile-time-checks", "agent-skills", "sql-injection"]
}
```

## What happened

On 2026-12-01 Laravel, the PHP web framework, released the first beta of Laravel Rust. It brings Laravel's parts to
Rust: routing, middleware, sessions, authentication, database models, queues, mail, event broadcasting over
WebSockets, durable workflows and testing helpers, near parity with Laravel PHP. It is built on Axum and Tokio, so
every handler, query, queue and HTTP call is asynchronous, and Laravel measured it 18 times faster than Laravel PHP on
its own cloud.

**Its premise.** The post states that people will increasingly neither write nor read application code at scale, and
that in that world strong guardrails, strict compilers and built-in conventions matter more. Every new application
ships with skills that tell coding agents how to write and test idiomatic Laravel Rust.

**Rules the compiler enforces:**

| rule | how |
|---|---|
| every request input declares who may submit it | anyone, signed-in users, or a custom function; without it the code does not compile |
| input is validated before the handler runs | the handler receives only a struct that passed every rule |
| a form fills only the columns it declares | extra fields sent by a client are ignored, so mass assignment is excluded |
| passwords stay secret | `Password` and `PasswordHash` types are redacted in logs and cannot be serialised into a response |
| raw SQL is injection-free | values written inside `db::query!` become bound parameters at compile time; a list becomes one parameter per item |
| related records load only when asked | no silent lazy loading, so a page cannot issue one query per row by accident |
| route names are checked | a link is built from the handler function, so renaming a path leaves no broken link |

**Also built in:** migrations compiled into the binary, durable workflows that save each step's result and resume
after a restart on the existing queue workers, automatic OpenTelemetry traces, and tests that boot an isolated
application with an in-memory database and a controllable clock.

## Why it matters to Softanza

Softanza already holds several of these rules, at run time:

| Laravel Rust | Softanza |
|---|---|
| `Password` redacted in logs and responses | a secret object that redacts itself in every output and reveals its value only to an effectful actor, never to a model |
| guardrails for code agents write | a library and a language designed to be written correctly by agents, with declared, governed agents |
| skills shipped with every application | the estate's skills and agent notes, per desk |
| durable workflows that resume | workflows, and agents ticking on a host |

Laravel's lesson is where each rule lives. A rule checked by the compiler refuses the mistake before anything runs,
for every path, including the paths no test reaches. Softanza's place for that is Haro's checker, `haro check`: a
secret passed to a log, or a request input without its authorization, becomes a refused file.

## What we do

- Send to Haro: weigh a secret type the checker keeps out of output and serialisation, and a request input that must
  name who may submit it.
- Send to Softanza's SQL desk: weigh a query form where every value inside the query becomes a bound parameter.
- Send to Central: weigh shipping agent skills with every new Softanza or Haro project.
- Look again by 2027-03-01.

## Sources

- Taylor Otwell, Laravel, [Introducing Laravel for Rust](https://laravel.com/blog/introducing-laravel-for-rust),
  2026-12-01.
- Laravel, [Laravel Rust documentation](https://laravel.com/rust/docs).
