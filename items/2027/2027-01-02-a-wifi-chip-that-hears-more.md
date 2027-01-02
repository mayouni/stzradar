# A five-dollar Wi-Fi chip that hears far more than its data sheet says

```json
{
  "id": "2027-01-02-a-wifi-chip-that-hears-more",
  "date": "2027-01-02",
  "title": "A five-dollar Wi-Fi chip that hears far more than its data sheet says",
  "kind": "practice",
  "summary": "The ESP32-C6 is a five-dollar chip sold for Wi-Fi and Bluetooth, at 2.4 GHz. A hobby program published on December 29, 2026 turns an unmodified board into a general radio receiver: it heard walkie-talkies at 433 and 446 MHz, telephone masts, and 5 GHz Wi-Fi from a phone placed beside it. It only listens. The announcement says that it tunes from 363 MHz to 7.3 GHz; the author's own table shows gaps in this range, and real reception confirmed on 1,751 MHz of the 6,299 that can be tuned. Two lessons travel far beyond radio: what a chip can do is decided by its program more than by its data sheet, and a good report says for each result whether it was seen in reality or only on invented data.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "Write beside each result how it was obtained: on a real signal, on invented data, or by calculation. Here, a decoder of aircraft messages reads 92% of the invented ones and has received no real aircraft.",
    "maintainer": "A device is limited by the program it runs. Let only signed programs in, and make the build refuse a rule that touches a part of the chip the declaration does not name.",
    "learner": "To show that a small change has an effect, switch it on and off every tenth of a second while the signal is present. Heard with it, silent without it, six times out of six: that is a proof.",
    "user": "A cheap connected object contains a radio that another program could use differently. Accept updates only from its maker."
  },
  "areas": [
    "harobanda-edge",
    "testoor",
    "security",
    "zindara"
  ],
  "domains": [
    "devices",
    "security",
    "learning"
  ],
  "concerns": [
    "trust",
    "correctness",
    "clarity"
  ],
  "actions": [
    {
      "area": "harobanda-edge",
      "do": "Propose that the build reads the behaviour written beside a device declaration, and names every access to a part of the chip that the declaration leaves out.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    },
    {
      "area": "testoor",
      "do": "Propose that a report says for each result whether it rests on a real case, on invented data or on a calculation.",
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
      "title": "esp32-multiband-sdr (code and measurements)",
      "url": "https://github.com/kbeckmann/esp32-multiband-sdr",
      "by": "Konrad Beckmann",
      "read": "2027-01-02"
    },
    {
      "title": "ESP32-C6 as a multiband SDR receiver (technical report)",
      "url": "https://kbeckmann.github.io/esp32-multiband-sdr/docs/findings.html",
      "by": "Konrad Beckmann",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of the project",
      "url": "https://lnkd.in/p/dFK4YceN",
      "by": "Radoslav Krehlik",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "esp32",
    "radio",
    "hardware",
    "firmware",
    "evidence",
    "embedded"
  ]
}
```

## What happened

Konrad Beckmann published a program for the ESP32-C6, a chip found in many small connected objects. The maker sells it for one band of
radio, 2400 to 2483.5 MHz, where Wi-Fi and Bluetooth live. With this program, and with no change to the board, the chip becomes
a **software radio**: the signal is digitised, and the program decides what to listen to.

Two earlier projects, esp-sdr and eSpDR, had found the two doors. One is a part of the chip made for its engineers, which copies the raw
signal into memory. The other is a single bit, absent from the documentation, which changes the frequency the receiver listens to. The
receiver also answers weakly to multiples of its clock, and the author uses this to reach 433 MHz and 5 GHz.

The program only receives: it switches the transmitter off and contains no function to transmit.

## What is shown, and what is calculated

The author's table is honest, and the announcement shortens it.

| Range | Status given by the author |
|---|---|
| 363 to 492 MHz | heard: walkie-talkies, with a transmitter about 1 m away |
| 1800 to 2934 MHz | heard: telephone masts, Wi-Fi, Bluetooth |
| 4879 to 5367 MHz | heard: Wi-Fi from a phone beside the board |
| four other ranges, 713 to 7321 MHz | tunable by calculation, to be confirmed with a real signal |

- **"From 363 MHz to 7.3 GHz" has gaps**: 492 to 713, 972 to 1071 and 1461 to 1800 MHz are out of reach.
- **Reception is confirmed on 1,751 MHz of 6,299**, a little more than a quarter.
- **The ear is narrow.** It follows 100 kHz at a time, enough for a voice. For wider views it jumps from place to place and listens less
  than 2% of the time, so a signal it did not show may still exist.
- **One board was measured.** Another may behave a little differently.

## The good lesson: two columns for the evidence

Each decoder in this project carries its evidence: "off the air" or "synthetic signals only". The decoder of aircraft messages reads 92%
of the messages invented for the test. The author adds that it has received no real aircraft. One line, and the reader knows what to trust.

The central discovery was also tested well. A walkie-talkie spoke six times. Every tenth of a second, the program switched the secret bit
on, then off. With the bit, the six calls appear; without it, silence; and between the calls, nothing is announced. And the report
ends with a list of what was tried and failed, which saves time for the next person.

## Why it matters to Softanza

- **A declaration and a chip are two things.** Harobanda Edge describes a small device by what it has and what it does. This project reminds
  us that the chip may hold more than the description. The build is the right place to compare the two.
- **The program is the limit.** Anyone who can replace the program of a small sensor can give it another ear. This is the strongest reason
  to accept signed programs only.
- **Invented data and real data deserve separate lines.** A test that passes on examples written by the same hand as the program
  proves less than it seems.

## What it prepares for later

Before small devices that speak by radio are installed in a workshop or a greenhouse, one five-dollar board could show how busy the place is:
which Wi-Fi, Zigbee and Bluetooth channels are full, and where to put the new devices. Counting the occupation of channels is enough; the
content of messages stays private, and each country has its law on radio reception.

## What we do

- RADAR-BEYONDSHEET-01, to the Harobanda Edge desk: the build names each access to a part of the chip that the declaration leaves out.
- RADAR-REALCASE-01, to the Testoor desk: the kind of evidence beside each result.
- Look again by 2027-07-02.

## Sources

- [The code](https://github.com/kbeckmann/esp32-multiband-sdr), GPL-3.0, a hobby project that its author will not maintain
- [The technical report](https://kbeckmann.github.io/esp32-multiband-sdr/docs/findings.html), with interactive plots
- [The announcement](https://lnkd.in/p/dFK4YceN)
- Radar read the work and did not run it; the measurements are the author's
