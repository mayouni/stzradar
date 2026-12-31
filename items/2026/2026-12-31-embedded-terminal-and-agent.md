# One terminal for low-level programmers: an agent that boots, reads the log and stops after five tries

```json
{
  "id": "2026-12-31-embedded-terminal-and-agent",
  "date": "2026-12-31",
  "title": "One terminal for low-level programmers: an agent that boots, reads the log and stops after five tries",
  "kind": "practice",
  "summary": "João Peixoto, an embedded software engineer, published a complete working environment for people who program close to the machine: one terminal where the editor, the build, the messages of the board and an AI agent work side by side, under the Apache 2.0 licence. Three ideas in it are useful to everyone. First, the agent proves a repair by starting the machine and reading its messages, changes one thing at a time, and stops after five tries. Second, the tool that explains a crash first checks that the log and the program come from the same build, and says so when they differ. Third, the closed room where the agent works alone also protects the files that will run later outside it. Radar read the code and ran none of it.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "When an agent repairs a program for a machine, ask it for the lines of the log that prove the repair, and for the list of what it did not test. Give it a number of tries, five for example, then let it report.",
    "maintainer": "A crash report is useful only with the program that crashed. Write the identity of the build in the first line of every log, and compare it before you read a line number.",
    "learner": "An AI model can invent a register's bit that looks right, and the program will compile. Look the value up in the maker's table, each time."
  },
  "areas": ["harobanda", "harobanda-edge", "haro", "security", "agents"],
  "domains": ["agents", "devices", "code"],
  "concerns": ["correctness", "trust", "clarity"],
  "actions": [
    {
      "area": "harobanda-edge",
      "do": "When an agent works with a board: one cause and one small change for each try, undone when the log stays the same, five tries at most, and a person writes the program to the board.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    },
    {
      "area": "haro",
      "do": "Consider a short identity of the program in the report of a stop, so that a line number is read with the right text.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    },
    {
      "area": "stzlib.security",
      "do": "In the closed room of an agent, keep the files that run later outside it, such as the hooks of a repository and the settings of the tools, in reading only.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "embedded-nvim-tmux-bash-ai-setup", "url": "https://github.com/joaopeixoto13/embedded-nvim-tmux-bash-ai-setup", "by": "João Peixoto", "read": "2026-12-31"},
    {"title": "The announcement", "url": "https://www.linkedin.com/posts/joaopeixoto13_embeddedsystems-embeddedsoftware-firmware-ugcPost-7543994746441080833-UE7K/", "by": "João Peixoto", "read": "2026-12-31"}
  ],
  "review_by": "2027-06-30",
  "tags": ["embedded", "agents", "crash-report", "sandbox", "qemu", "registers"]
}
```

## What happened

A programmer who prepares the first software of a chip works with many windows: the editor, the build, the manual of the chip, the messages that the board
sends through a serial cable, and now an AI assistant. The programmer carries the text from one to the other.

On December 30, 2026, João Peixoto published the environment that replaces them: one terminal, with an editor (Neovim), a tool that divides the screen (tmux), and
the agent Claude Code. It is made for Linux and tested on Ubuntu. The agent is optional, and needs an account.

It is a personal setup, one day old. Its value for a reader is in a few careful ideas, which can be used with any editor and any agent.

## The agent that proves its repair

The project gives the agent a method to repair a program that must run on a board, or on QEMU, a program that imitates a board:

1. Start the machine once **before any change**, and keep the log.
2. Say in one line what the log must show when the repair works.
3. Write one cause that explains the whole log, and make the smallest change that tests it.
4. Build, start with a time limit, and compare the new log with the last one. If nothing moved, **undo the change** before the next idea.
5. Stop after **five tries**, or when two tries give the same log. Then report what is known, what was excluded, and what to measure next.

At the end the agent shows the lines that prove the repair, and also what it did not test.

The agent reads the log from a file. It leaves the cable and the writing of the board to the person: a list of 30 refusals, commands and folders, reminds it of that. The
list works by the names of the commands, so its author presents it as a protection against accidents.

## The crash report that checks its program

When a program stops, the log gives addresses. A tool turns each address into a file and a line. With the wrong version of the program, it still answers, and
**every line it gives is false**.

The project's tool, `oops`, compares the version written in the log with the one inside the program. When they differ, it writes `WRONG ELF` before its answer. When it cannot
compare, it says that too. It knows how to do this for Linux, U-Boot and Zephyr.

## The register looked up, never remembered

An AI model can give a bit number that looks right and is wrong. The program still compiles. So the project carries two tables, for Arm and RISC-V processors, and the agent
must look up each value and name its source.

The author also publishes an error found in the RISC-V table: one field has two of its values described wrongly. Even a table needs a link to the
official text.

## The closed room, and what leaves it

To leave the agent alone, the project puts it in a closed room: one folder, and the web through one door. The keys, the cable of the board and the rest of the
computer stay outside.

One detail deserves attention. Some files in a project folder **run later, outside the room**: the hooks of a repository, which start at each commit, or the settings of an
editor. An agent that writes there acts outside without leaving its room. So the room gives these files in reading only, and names any new one at the end.

The author gives two warnings with it: the door to the web is open, so secrets must stay out of the folder; and the changes should be read before they are built outside.

## Imitation and reality

Several readers of the announcement made the same remark: a program that works in QEMU can still fail on the real board, because of timing, clocks or radio.
The project says the same thing in its rules. The imitation finds the ordinary errors quickly. The real board has the last word.

## Why it matters to Softanza

- **Harobanda** already starts its machines in QEMU and compares the messages of each start with the lines expected from the machine's description. So step 2 of the method above
  exists as a rule of the system. The five tries and the undo are what an agent needs beside it.
- **Haro** names the line where a program stops. The identity of the program beside the line makes a report safe to read later, on another machine.
- **Softanza's boundary for agents** already keeps an agent away from the prepared copy of its own program. The files that run later belong to the same family.

## What it prepares for later

When the first physical machines of Harobanda run on a table, an agent will build, start and read, and a person will write the card and look at the machine. The method of
five tries is ready for that day, and so is its final question: what was not tested?

## What we do

- RADAR-BOARDLOOP-01, to the Harobanda desks: the method of five tries, and the identity of the build in the first line of a log.
- RADAR-SAMEBUILD-01, to the Haro desk: the identity of the program in the report of a stop.
- RADAR-RUNSLATER-01, to the security desk: the files that run later, in reading only.
- Look again by 2027-06-30.

## Sources

- João Peixoto, [embedded-nvim-tmux-bash-ai-setup](https://github.com/joaopeixoto13/embedded-nvim-tmux-bash-ai-setup), Apache 2.0. Radar read the README, the agent's
  instructions, its refused commands, `oops`, `board` and `claude-box`.
- João Peixoto, [the announcement](https://www.linkedin.com/posts/joaopeixoto13_embeddedsystems-embeddedsoftware-firmware-ugcPost-7543994746441080833-UE7K/) and its comments.
