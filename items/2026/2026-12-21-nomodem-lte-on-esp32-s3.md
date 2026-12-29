# NoModem: a $5 ESP32-S3 joins an LTE network in software, with no modem chip and no SIM card

```json
{
  "id": "2026-12-21-nomodem-lte-on-esp32-s3",
  "date": "2026-12-21",
  "updated": "2026-12-29",
  "title": "NoModem: a $5 ESP32-S3 joins an LTE network in software, with no modem chip and no SIM card",
  "kind": "release",
  "summary": "Jonathan Muller published NoModem on 2026-12-17 (AGPL-3.0, ESP-IDF 6.1.1). It turns the Wi-Fi radio of an ESP32-S3, a $5 microcontroller with two 240 MHz cores and 512 KB of internal memory, into a software-defined radio that receives and transmits raw LTE signal, and runs the whole LTE phone stack on the chip, with parts of srsRAN, and a SoftSIM (a SIM profile kept as a file) for authentication. The board signs in to an operator's network, gets an IP address and offers ordinary UDP and TCP sockets through ESP-IDF's standard network interface; in the latest test 24 of 24 runs signed in and exchanged DNS, UDP and TCP traffic, on a lab cell on band 1, 10 MHz wide, connected to the operator's core network. Sending a small packet takes 0.4 to 2 seconds and a link holds about a minute, after which it reconnects by itself. A receive-only cell scanner, whose build carries no transmit code, runs on any ESP32-S3. Transmitting uses licensed frequencies, so the project supports it only in a lab with permission, and it is off by default in every build.",
  "stance": "watch",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "A sensor board that reaches the internet over LTE with no modem chip and no SIM card would make Softanza's edge devices cheaper in places without Wi-Fi. NoModem is a lab proof today: one band, links of about a minute, AGPL-3.0, and transmission only with an operator's permission.",
    "learner": "A software-defined radio turns a radio into numbers a program computes. NoModem shows how far that goes: a chip made for Wi-Fi runs a whole mobile-phone stack, including the 4 ms answer deadline LTE sets, in software."
  },
  "areas": ["harobanda-edge"],
  "domains": ["devices"],
  "concerns": ["cost", "sovereignty"],
  "actions": [
    { "area": "radar", "do": "watch NoModem for more bands, links that last, and a version tested on a public network with an operator's agreement; then weigh it for Softanza's edge sensors where Wi-Fi does not reach", "state": "in-progress", "dates": { "proposed": "2026-12-21", "in-progress": "2026-12-29" } }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "jonathanmuller/NoModem (README)", "url": "https://github.com/jonathanmuller/NoModem", "by": "Jonathan Muller", "read": "2026-12-21" }
  ],
  "review_by": "2027-03-21",
  "tags": ["esp32", "lte", "sdr", "softsim", "iot", "edge", "srsran"]
}
```

## What happened

On 2026-12-17 Jonathan Muller published NoModem, an open-source project under the AGPL-3.0 licence. It makes an
ESP32-S3, a microcontroller that costs about $5 and normally does Wi-Fi and Bluetooth, work as a 4G LTE phone, with
no modem chip and no SIM card. Four parts do it:

1. **The radio.** The S3's Wi-Fi radio is used as a software-defined radio: the program reads the raw radio signal as
   numbers (I/Q samples, 16 to 40 million per second) and, added by this project, sends computed samples out of the
   transmitter, tuned to LTE frequencies. It builds on the esp-sdr project.
2. **The phone stack.** All of LTE runs on the chip's two 240 MHz cores and 512 KB of internal memory: signal
   processing, the protocol layers up to network sign-in, SIM authentication and encryption, with parts of srsRAN,
   the open-source LTE software. LTE answers must leave exactly 4 ms after the tower grants a slot, and the board's
   imprecise crystal is corrected against the tower's own signal.
3. **The SIM.** A SoftSIM, a SIM profile kept as a file, from a provider such as Monogoto or Onomondo.
4. **The result.** A standard ESP-IDF network interface: an IP address and DNS server from the operator, and plain UDP
   and TCP sockets, so existing network code works unchanged.

In the latest test, 24 of 24 runs signed in, got an IP address and exchanged DNS, UDP and TCP traffic through the
operator's network. The radio side was always a lab cell on band 1, 10 MHz wide, cabled to the board and connected to
the operator's core network. A small packet takes 0.4 to 2 seconds, a link holds about a minute and reconnects by
itself, and 20 MHz cells are experimental.

A receive-only cell scanner runs on any ESP32-S3 with a USB cable: it lists nearby cells, their operator and area,
and calibrates the board's crystal. Its build is checked to contain no transmit code. Transmitting uses licensed
frequencies, so the project supports it only in a shielded or cabled lab with permission to transmit, and it is off
by default in every build. The README asks AI coding agents to confirm those conditions with the user before
building anything that transmits.

## Why it matters to Softanza

Harobanda's edge desk builds Softanza for small devices, and Maqeen is Softanza's appliance. A sensor that reaches
the internet over a mobile network usually needs a modem chip and a SIM card. A board that does it in software, on a
$5 chip, would lower the cost of telemetry where there is no Wi-Fi. NoModem is a lab proof: one band, links of about
a minute, a licence (AGPL-3.0) that reaches any firmware built from it, and transmission only with an operator's
permission. It is worth watching, not building on.

## What we do

- Watch for more bands, links that hold, and a test on a public network with an operator's agreement.
- Look again by 2027-03-21.

## Sources

- Jonathan Muller, [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) (AGPL-3.0, main at
  894ad5ba5fbc), README read 2026-12-21.
- First seen in a LinkedIn post by Richard Klein (French), 2026-12-20, which also cites MakeUseOf, Hackaday and
  Adafruit.
