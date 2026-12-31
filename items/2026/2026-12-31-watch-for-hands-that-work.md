# A watch for people whose hands are busy

```json
{
  "id": "2026-12-31-watch-for-hands-that-work",
  "date": "2026-12-31",
  "title": "A watch for people whose hands are busy",
  "kind": "practice",
  "summary": "Many trades keep both hands busy: a cook, a mechanic, a farmer, a nurse. For them a phone stays in the pocket, and a watch is already in place. A study followed 11 factory workers during four weeks of normal work: all 11 preferred the watch to the phone, because they felt its vibration through work clothes and noise. The parts to build such a watch are now open or cheap: complete designs, systems and boards that can be worn. A recent post by Taiting Lu, a researcher who builds sensing devices, announces open designs for rings, watches and glasses, and it is a good occasion to look at the whole subject.",
  "stance": "adopt",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "user", "learner", "maintainer"],
  "notice": {
    "developer": "On a watch, show one fact and ask for one gesture. Let the message leave by itself when the problem is solved. Send few messages, and give a way to silence them.",
    "user": "If your work keeps your hands busy, a watch that vibrates can tell you what matters while your phone stays in your pocket. Near a machine that turns, wear it only if your safety rules allow it.",
    "learner": "A good tool fits the body and the work. The same message, on the wrist or in the pocket, does not have the same value.",
    "maintainer": "Read the licence of an open hardware design before you build a product on it. Some designs are open for study and closed for sale."
  },
  "areas": ["softanza", "harobanda-edge", "aicha"],
  "domains": ["devices", "interfaces"],
  "concerns": ["clarity", "speed", "sovereignty"],
  "actions": [
    {
      "area": "harobanda-edge",
      "do": "Weigh a wrist device as a use case of the small-machine line, with vibration, a button and voice before touch.",
      "state": "routed",
      "dates": {"proposed": "2026-12-31", "routed": "2026-12-31"}
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Ubiquitous Machinery Monitoring: A Field Study on Manufacturing Workers' User Experience", "url": "https://doi.org/10.1145/3546733", "by": "Müller, Baldauf, Seeliger (2022)", "read": "2026-12-31"},
    {"title": "Smart Digital Assistance Devices for the Support of Machine Operation Processes", "url": "https://zenodo.org/records/6523901", "by": "Czerniak and others, RWTH Aachen (2020)", "read": "2026-12-31"},
    {"title": "EITWatch hardware", "url": "https://github.com/XuanyouLiu/EITWatch_Hardware", "by": "Liu, Alam, Ahuja (UIST 2026)", "read": "2026-12-31"},
    {"title": "T-Watch Ultra, hardware", "url": "https://github.com/Xinyuan-LilyGO/LilyGoLib/blob/master/docs/hardware/lilygo-t-watch-ultra.md", "by": "LilyGO", "read": "2026-12-31"},
    {"title": "ESP32-C6-Touch-AMOLED-2.06", "url": "https://www.waveshare.com/esp32-c6-touch-amoled-2.06.htm", "by": "Waveshare", "read": "2026-12-31"},
    {"title": "VisRing", "url": "https://github.com/TaitingLu/VisRing", "by": "Taiting Lu and others", "read": "2026-12-31"}
  ],
  "review_by": "2027-03-31",
  "tags": ["smartwatch", "wearables", "manual-work", "open-hardware", "haptics", "factory", "voice"]
}
```

## What happened

Taiting Lu has built, with colleagues, many devices worn on the body: rings, watches, glasses, earphones, and a sensor for the mouth. A post of
December 2026 announces their designs as open, for anyone to build.

On the day of reading, two of these designs were found on the author's page of code: a ring with a small screen, and the mouth sensor. Both are free for study and closed for sale. For
a watch, other projects offer more freedom, and they are listed below.

## What workers say about a watch

**In a real factory.** In 2022, researchers followed 11 workers during four weeks of production. Each used a phone, then a watch, or the reverse, to receive the incidents of the
machines. Every one of the 11 preferred the watch. Their reasons are practical:

- The vibration on the wrist is felt. In a pocket it is lost, under thick trousers and in movement. A sound is lost in the noise, or behind ear plugs.
- A look at the wrist is enough. The phone must first be taken out.
- After a few days, they forgot that they were wearing it.

They also said what to avoid:

- **Questions.** Choosing a reason on the screen after each incident took too long.
- **Too many messages.** They feared the day when every machine would be connected.
- **A plastic strap,** which makes the wrist sweat.
- **Danger.** One worker feared that the strap might be caught in a machine.

**In a laboratory.** With 33 people who assembled parts and watched machines at the same time, a watch or smart glasses made reactions faster and the effort feel lighter. The glasses also raised
the number of parts assembled. The watch was found easier to use.

## The rules this gives

1. **Vibration first, then one short sentence, then voice.** A finger on the glass comes last: gloves, water and flour defeat it.
2. **One real button,** which a gloved finger can find without looking.
3. **The message leaves by itself** when the problem is solved.
4. **Silence is a right:** during a break, and after work.
5. **The strap opens under force, and the watch can leave the wrist.** Near a turning machine or in a food workshop, the rules may forbid anything on the wrist. The same device then clips to a
   pocket or to the arm.
6. **The watch follows the work, and never the worker.** Steps, heartbeat and position belong to the person.

## What one can build on today

| project | what it is | freedom |
|---|---|---|
| T-Watch Ultra (LilyGO) | a finished watch to program: vibration, microphone, loudspeaker, NFC, long-range radio, protected against dust and water jets; around 80 to 95 dollars in the shops | the maker's library is MIT |
| ESP32-C6 watch (Waveshare) | a board in the shape of a watch, 29 dollars; its page lists sound and movement, and says nothing of vibration | examples under Apache 2.0 |
| PebbleOS (Core Devices) | the complete system of a known watch | Apache 2.0 |
| ZSWatch | a complete watch, electronics and software | GPL 3.0: what is built on it and sold is shared too |
| EITWatch | a watch back with eight contacts that recognises hand gestures through the skin | CERN-OHL-P for the board, Apache 2.0 for the software |

EITWatch deserves attention. It reads the gesture inside the wrist, so in principle a gloved hand could answer "yes" with two fingers. Whether it works with sweat, dust and a
tight sleeve is the question for a trial.

## Why it matters to Softanza

- **The person at the centre of the work often has both hands taken.** An intelligent system that speaks only through a screen and a keyboard leaves this person out.
- **The watch can stay simple.** It feels, listens, vibrates and shows one line. The thinking happens in a computer on the site, which keeps the data in the house.
- **The parts exist.** Radar read this month of speech recognition that fits in 31 MB and works in Arabic and in French, small enough for a computer beside the machine.
- **The small-machine line can aim at it.** Harobanda Edge describes a device in one readable file and makes its program. A watch is a device like the others.

## What it prepares for later

First a ready-made watch, to learn from ten real people what they need on their wrist. Then a board of our own, once these people have shown which button, which vibration and
which words they use every day. The electronics are the easy part; the right gestures are the discovery.

## What we do

- RADAR-WORKWATCH-01, to the desks concerned: a plan in four steps, from a trial with a ready-made watch to a watch of our own.
- Look again by 2027-03-31, for the author's watch designs and for the first trial.

## Sources

- Müller, Baldauf and Seeliger, [the field study](https://doi.org/10.1145/3546733), 2022, read in full; Czerniak and others, [the laboratory study](https://zenodo.org/records/6523901), 2020, read in full.
- [EITWatch](https://github.com/XuanyouLiu/EITWatch_Hardware), [T-Watch Ultra](https://github.com/Xinyuan-LilyGO/LilyGoLib/blob/master/docs/hardware/lilygo-t-watch-ultra.md) and
  [its price](https://www.cnx-software.com/2026/04/20/lilygo-t-watch-ultra-an-ip65-rated-esp32-s3-smartwatch-with-2-01-inch-amoled-lora-and-gnss/) as found by a search, [the Waveshare watch](https://www.waveshare.com/esp32-c6-touch-amoled-2.06.htm),
  [PebbleOS](https://github.com/coredevices/PebbleOS), [ZSWatch](https://github.com/ZSWatch/ZSWatch).
- [VisRing](https://github.com/TaitingLu/VisRing) and [InvisiSpeech](https://github.com/TaitingLu/InvisiSpeech-Hardware), the two designs of [Taiting Lu](https://www.taitinglu.com/) found on the day.
  The news came from [the author's post](https://lnkd.in/p/dG8xiPv2).
