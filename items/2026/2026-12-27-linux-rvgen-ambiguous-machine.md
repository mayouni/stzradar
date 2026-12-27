# Seven lines in Linux: a tool that checks others now refuses an ambiguous description

```json
{
  "id": "2026-12-27-linux-rvgen-ambiguous-machine",
  "date": "2026-12-27",
  "title": "Seven lines in Linux: a tool that checks others now refuses an ambiguous description",
  "kind": "practice",
  "summary": "Linux can watch itself while it runs, with small programs called monitors. A tool named rvgen writes each monitor from a drawing of the states that a part of the system may be in, and of the events that move it from one to the next. A drawing could send the same event, from the same state, to two different places, and rvgen chose one of them silently. Heath Sanchez, of MathGraph, contributed seven lines that refuse such a drawing before any monitor is written, with a test that keeps the refusal in place. Linus Torvalds merged them on 23 December 2026. The lesson applies to every program that reads a description: when it can mean two things, refuse it and say where.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "If your program holds a table of states and events, check that each pair of state and event leads to one place, and refuse the second when it is declared.",
    "maintainer": "Softanza has its own state machine. Radar tried the same case on it and proposed the same refusal, with an error for unknown states and unexpected events.",
    "learner": "A state machine is a list of situations and of what moves you between them, like a door: closed, open, locked. For one situation and one event, there must be one result."
  },
  "areas": ["softanza", "harobanda"],
  "domains": ["code", "security"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "softanza", "do": "make stzStateMachine refuse a second transition for the same state and event, and raise its errors for an unknown state and an unexpected event", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}},
    {"area": "harobanda", "do": "weigh a development build of a timed machine on a kernel that carries Linux's monitors for real-time programs, so that a page fault or an unsafe wait inside a reserved program is reported while it runs", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "verification/rvgen: Reject ambiguous state/event transitions", "url": "https://github.com/torvalds/linux/commit/13175ee140944783aa20d3457c34589e7a472098", "by": "Heath Sanchez", "read": "2026-12-27"},
    {"title": "Real-time application monitors", "url": "https://github.com/torvalds/linux/blob/master/Documentation/trace/rv/monitor_rtapp.rst", "by": "Nam Cao", "read": "2026-12-27"},
    {"title": "Merge of the runtime verifier updates", "url": "https://github.com/torvalds/linux/commit/3fc2757da5b5b408ea257b3208b060008242a150", "by": "Linus Torvalds", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["linux", "runtime-verification", "state-machine", "determinism", "refusal"]
}
```

## What happened

Take a document that is a draft. The event "send" moves it to review. Now suppose the description says two things:

| from | event | to |
|---|---|---|
| draft | send | review |
| draft | send | published |

What does "send" do? The description gives two answers, so a program that reads it has to choose.

rvgen, the tool that writes Linux's monitors, was in this position. It kept one of the two, and which one depended on the
order in which it happened to read them. The same drawing could therefore produce two different monitors, and a monitor's
work is to say whether the system behaves correctly.

The correction sorts the lines, compares each one with the line before it, and stops when a state and an event appear twice.
The message names both. Seven lines do this, and a small wrong drawing was added to the tests so that the refusal stays.
Correct drawings give the same monitors as before.

The merge brings other checks of the same kind, such as refusing an unknown type of monitor, and a new measure of the time
spent in each state.

## Why it matters to Softanza

**Who checks the checker?** The post asks this question, and the answer here is practical: the tool that judges others is
held to the same rules, with a test for each one.

**Refuse early, and say where.** An error seen when the description is read costs a minute. The same error in a running
system costs days, because both monitors look right.

**We tried it at home.** Radar gave the document above to Softanza's own state machine, in both orders. The first line
declared decides, so the result follows the order of writing. Radar proposed that the second line be refused, as Linux now
does.

**Harobanda already refuses.** In Softanza's operating system, a machine is one text file. Radar gave its checker two wrong
files. In the first, a program received two limits of memory; in the second, two programs had the same name. Both were
refused, with the line to correct.

**Harobanda can also use the monitors.** It is built on Linux, and it can reserve time for a program that must act at a fixed
rhythm, as in a robot. Recent versions of Linux carry two monitors for such programs. One reports a program that
has to wait for its memory; the other reports a program that sleeps in a way that may wake it late. They would name the
cause of a delay, where a measurement gives only its length.

## What we do

- Radar proposes this refusal to Softanza, with clear errors for an unknown state and an unexpected event.
- Radar proposes to Harobanda to try the two monitors in a development build of a timed machine.
- Look again by 2027-06-27.

## Sources

- Heath Sanchez,
  [the correction](https://github.com/torvalds/linux/commit/13175ee140944783aa20d3457c34589e7a472098), reviewed by Gabriele
  Monaco.
- Nam Cao, [the monitors for real-time programs](https://github.com/torvalds/linux/blob/master/Documentation/trace/rv/monitor_rtapp.rst).
- Linus Torvalds, [the merge](https://github.com/torvalds/linux/commit/3fc2757da5b5b408ea257b3208b060008242a150).
