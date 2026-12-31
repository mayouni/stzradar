# The Starlink dish opened from the network, and the walls added after

```json
{
  "id": "2026-12-31-starlink-dish-opened-from-the-network",
  "date": "2026-12-31",
  "title": "The Starlink dish opened from the network, and the walls added after",
  "kind": "security",
  "summary": "Georg Felber and Johannes Berndorfer took full control of the Starlink dish, the antenna a customer puts on the roof, through its local network and without opening it. They showed it live at the 40C3 conference. The way in was a small service that gives updates to an accessory, the power supply: it reserved memory by multiplying two numbers sent by the visitor. From there they used a known flaw of the Linux kernel to leave the closed room the service ran in. SpaceX repaired the service the day it received the report, before the talk, then added several walls. The lesson for any device: count every service that listens, check each size a stranger sends, and close the parts of the kernel that a service never uses.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user", "learner"],
  "notice": {
    "developer": "When a visitor sends a size, compare it with a limit before you reserve memory. When two sizes are multiplied, compare the result too.",
    "maintainer": "For each service of a device, list what it asks of the system, and refuse everything else. A rule about files leaves the kernel itself within reach.",
    "user": "If you have a Starlink dish, let it update. The researchers report that software from March 1, 2026 contains the repair.",
    "learner": "A strong lock on the front door is not enough. Here the way in was a side door made for the power supply."
  },
  "areas": ["harobanda", "harobanda-edge", "security"],
  "domains": ["security", "devices"],
  "concerns": ["trust", "correctness", "sovereignty"],
  "actions": [
    {
      "area": "harobanda",
      "do": "Weigh the walls SpaceX added against those of a Harobanda world: the kernel's fast request queue closed to every world, and memory that is never writable and executable.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "A SpaceX Odyssey: Hacking the Starlink User Terminal (talk, 39 minutes)", "url": "https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal", "by": "0x6fe1be2 and berndoJ, 40C3", "read": "2026-12-31"},
    {"title": "Hacking the Starlink User Terminal", "url": "https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/", "by": "Gerfalk", "read": "2026-12-31"},
    {"title": "Security Analysis of the Starlink User Terminal (abstract)", "url": "https://gerfalk.com/research/security-analysis-of-the-starlink-user-terminal/", "by": "Georg Felber, Johannes Berndorfer", "read": "2026-12-31"}
  ],
  "review_by": "2027-03-31",
  "tags": ["starlink", "embedded", "linux-kernel", "io-uring", "sandbox", "seccomp", "40c3"]
}
```

## What happened

A Starlink dish is a small Linux computer. It is also the entrance to the network of the satellites, so SpaceX protects it with care: it starts only signed software, few of its
services can be reached, and each service runs in a closed room with a list of the files it may touch.

At the 40C3 conference in Hamburg, two researchers showed how they passed these walls with a cable to the dish's local network. Their demonstration was live, and it
gave them full control. They tested three dishes, of two generations.

## How they entered, step by step

1. **A side door.** The more expensive dishes come with a special power supply. It has its own software, and it asks the dish for its updates. A small file service answers it.
2. **A size chosen by the visitor.** The visitor says how big each piece of the file should be, and how many pieces to send at once. The service multiplied the two and reserved
   that much memory in a space too small for it. With the largest permitted values, the service crashed, and the researchers turned this crash into control of the service.
3. **Out of the closed room.** The room's rules spoke about files and programs. They did not cover `io_uring`, a fast queue through which a program sends requests to the
   Linux kernel. A flaw of this queue, already known, let them change the kernel itself, and the room disappeared.

## The walls SpaceX added

SpaceX repaired the service on the day of the report, March 1, 2026. Then it made the next attack harder:

| wall | what it does |
|---|---|
| Stack canaries | a secret value placed beside the return address; if it has changed, the program stops |
| Pointer authentication | the processor signs the return addresses and checks the signature, on the newer chips |
| A list of permitted requests, for each service | the service can ask the kernel only for what it needs (`seccomp`) |
| Memory never both writable and executable | received data cannot become code; the researchers know ways around it, and say so |
| `io_uring` removed from the kernel | the part that nobody needed is gone |

## How to read the announcement

- **"From the ground" means from the dish's own network.** The attacker connects by cable, or through the Starlink router set to pass everything. An attack from anywhere
  on the Internet would be another result.
- **The satellites are another question.** The researchers say they are still studying it, and prefer to stay silent about what they have not verified.
- **The dish was well defended.** One of them called it "probably the best secured embedded device I've ever seen". They needed about two months to go from the flaw to
  a working attack.
- **The reward of 100,000 dollars** comes from the post that shared this news.

## Why it matters to Softanza

- **Harobanda runs services in closed rooms on small machines.** This is the same design as the dish, so each of the five walls is a question worth asking of it. Harobanda
  already gives each room a list about requests to the kernel, and builds its kernels without `io_uring`.
- **The engine reads files made by strangers.** The rule of step 2 is the one it applies to pictures since this month: compare the declared size before reserving memory.
- **An accessory is a visitor too.** A battery, a sensor or a power supply that asks for updates opens a door that must be guarded like the others.

## What it prepares for later

Softanza's own devices will have accessories, and these accessories will need updates. The dish shows the safer design: the device goes to its accessory with a signed file, at a
moment it chooses, and keeps no service waiting for visitors.

## What we do

- RADAR-DISHWALLS-01, to the Harobanda desk: compare the five walls with a Harobanda room, and close what is cheap to close.
- Read the full article when its chapters appear, by 2027-03-31.

## Sources

- [A SpaceX Odyssey](https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal), 40C3, December 27, 2026, read in its subtitles.
- Gerfalk, [the brief](https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/) and
  [the abstract of the analysis](https://gerfalk.com/research/security-analysis-of-the-starlink-user-terminal/); the flaw is CVE-2026-90478, the kernel's is CVE-2025-40364.
- The news came from a [post by Dmitry Kurbatov](https://lnkd.in/p/dJ4fdnSz).
