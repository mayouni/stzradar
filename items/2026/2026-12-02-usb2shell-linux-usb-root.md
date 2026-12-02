# usb2shell (CVE-2026-98232): a USB device takes root on Linux through lengths the kernel trusted

```json
{
  "id": "2026-12-02-usb2shell-linux-usb-root",
  "date": "2026-12-02",
  "title": "usb2shell (CVE-2026-98232): a USB device takes root on Linux through lengths the kernel trusted",
  "kind": "security",
  "summary": "Drivesec, an Italian security company, published usb2shell on 2026-11-30: a flaw in the Linux kernel's SCSI code, present from Linux 6.5, by which a USB device that presents itself as storage can make the kernel run a command of its choice as root. It happens during the automatic scan of the new device, with nobody logged in and nothing mounted. The kernel read a mode page from the device into a 64-byte stack buffer and used the lengths in the device's reply without checking them: an unsigned subtraction could wrap, and a pointer could land past the buffer. Drivesec turned this into root on a stock Debian kernel over a real USB port. The fix is in Linux 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3; Red Hat rates it 8.4 out of 10. Google's AI code reviewer Sashiko reported the same bug on the kernel's mailing list six weeks before Drivesec's report.",
  "stance": "defend",
  "relevance": "high",
  "level": "advice",
  "audiences": ["maintainer", "user", "learner"],
  "notice": {
    "maintainer": "The bug is a length read from outside and trusted. Softanza's engine is built in Zig's ReleaseSafe mode, which checks bounds and overflow at run time, so this shape of bug in Softanza's own Zig stops with a clean error. Its vendored C libraries that read lengths from outside data, image and font decoders, compression, QR codes and network code, are where the same class lives; four of them are fuzzed with the sanitiser's traps today, and model files are fuzzed and read through one checked Zig reader.",
    "user": "Update the kernel of every Linux machine and device you run to a fixed version. Where a machine has a USB port strangers can reach and no use for USB storage, keep the storage drivers from loading.",
    "learner": "A length field is a number in incoming data that says how long the next part is. If code trusts it without checking it against the real size, a crafted value makes the code read or write outside its buffer. Here the incoming data came from a USB device, before any user saw it."
  },
  "areas": ["softanza", "harobanda"],
  "domains": ["security", "devices"],
  "concerns": ["trust", "correctness"],
  "actions": [
    {"area": "stzlib.security", "do": "list the vendored C libraries in the engine that read lengths from outside data (stb, libwebp, quirc, zlib, harfbuzz, curl, nghttp2, mbedtls), mark which have a fuzz harness and the sanitiser's traps, and give each a fuzz case where the lengths disagree with each other, a total shorter than its own header, the exact shape of this bug; and weigh an AI review pass over those length checks, the way Sashiko found this one first", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}},
    {"area": "harobanda", "do": "where a declared machine runs a Linux kernel with USB ports, let the machine file declare the USB classes it accepts (storage off unless declared, unknown devices left unauthorised), and check at boot that the kernel carries the fix for CVE-2026-98232", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "usb2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)", "url": "https://usb2shell.com/", "by": "Drivesec", "read": "2026-12-02"},
    {"title": "CVE-2026-98232: scsi: core: Validate MODE SENSE lengths in scsi_cdl_enable()", "url": "https://www.cve.org/CVERecord?id=CVE-2026-98232", "by": "Linux kernel CNA", "read": "2026-12-02"},
    {"title": "USB2Shell : une clé USB peut prendre le contrôle d'un PC Linux, même verrouillé", "url": "https://www.cyberattaque.org/usb2shell-linux-cle-usb-cve-2026-98232/", "by": "Cyberattaque.org", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["linux", "usb", "cve", "kernel", "embedded", "fuzzing", "ai-code-review"]
}
```

## What happened

On 2026-11-30 Drivesec, an Italian company that tests the security of connected products, published usb2shell,
CVE-2026-98232. A USB device that presents itself as storage can make the Linux kernel run a command of its choice
with root rights, the highest rights on the system. Nobody needs to log in, mount the device or click anything, and a
locked screen does not stop it: the flaw is reached while the kernel scans the new device automatically.

**The bug.** Linux 6.5 added Command Duration Limits (CDL), a way to bound how long a storage command may take. When a
device says it supports CDL, the kernel reads one of its settings pages into a 64-byte buffer on the stack, using the
lengths that the device's own reply gives. Those lengths were used unchecked:

- the reply's total length minus its header lengths is an unsigned subtraction, which wraps to a huge number when the
  device reports a total shorter than its own header; the result was then capped at 64;
- the start of the page was computed from the same lengths, so it could point past the end of the buffer.

A crafted device can therefore read up to 64 bytes of the kernel's stack and clear one byte at an offset it chooses.
Drivesec used the leak to defeat address randomisation and the one-byte write to build a controlled write, and ran a
command as root on a stock Debian kernel through a real USB port. The attack is probabilistic, and a failed attempt
does not crash the machine.

| Linux branch | first fixed release |
|---|---|
| 6.6 | 6.6.158 |
| 6.12 | 6.12.112 |
| 6.18 | 6.18.54 |
| 7.2 | 7.2.8 |
| mainline | 7.3 |

The fix is upstream commit 3d676e458fe0, committed on 2026-09-09; Red Hat rates the flaw 8.4 out of 10. Debian 12's
standard kernel is older than 6.5 and outside the flaw. On Android the bug only leaks memory: the kernels checked use
compiler bounds checks that keep the write inside the buffer.

**Who is exposed.** A machine with Linux 6.5 or later without the fix, USB storage support, and a USB port someone
can reach. Drivesec lists car infotainment units, electric vehicle chargers, payment terminals, kiosks, in-flight
entertainment, industrial control panels and smart-home hubs, whose kernels are often updated only by their maker.

**An AI found it first.** Sashiko, Google's automated code reviewer built on Gemini models, reported the bug on the
kernel's SCSI mailing list on 2026-07-17, six weeks before Drivesec found it independently, wrote the fix and built
the exploit. Google reported on 2026-11-18 that Sashiko was credited in the fixes of 528 kernel vulnerabilities this
year.

## Why it matters to Softanza

**The lesson is a class of bug: a length read from outside and trusted.** Softanza's engine reads many such lengths:
in images, fonts, compressed data, QR codes, network messages, and the model files it loads.

| part of the engine | how it meets this class |
|---|---|
| Softanza's own Zig code | built in ReleaseSafe mode, which checks bounds and integer overflow at run time, so a wrapped subtraction or an index past a buffer stops with a clean error |
| pcre2, utf8proc, sqlite, mbedtls | fuzzed, with the C sanitiser set to trap |
| model files (GGUF) | fuzzed by rewriting real models case by case, and read through one checked Zig reader |
| stb and libwebp (images), quirc (QR codes), zlib, harfbuzz (fonts), curl and nghttp2 (network) | C code reading outside lengths, the place to add fuzz cases of this exact shape |

The Android result makes the same point from the other side: compiler bounds checks turned a takeover into a leak.

**Declared machines.** Harobanda describes a whole machine in one text file and checks every boot against it. Where
such a machine runs a Linux kernel with USB ports, the USB classes it accepts belong in that file, with storage off
unless declared, and the boot check can confirm that the kernel carries this fix.

## What we do

- Send to Softanza's security desk: list the vendored C libraries that read outside lengths, mark their fuzzing and
  sanitiser state, and give each a fuzz case where the lengths disagree with each other; and weigh an AI review pass
  over those length checks.
- Send to Harobanda: declare the accepted USB classes in the machine file, and check the kernel fix at boot.
- Look again by 2027-03-01.

## Sources

- Drivesec, [usb2shell: Root on Linux from a USB Plug-In](https://usb2shell.com/), 2026-11-30, read on 2026-12-02.
- Linux kernel CNA, [CVE-2026-98232](https://www.cve.org/CVERecord?id=CVE-2026-98232), published 2026-10-06.
- Cyberattaque.org, [USB2Shell : une clé USB peut prendre le contrôle d'un PC Linux, même verrouillé](https://www.cyberattaque.org/usb2shell-linux-cle-usb-cve-2026-98232/),
  2026-12-02, with the distributions' advisories and the Sashiko figure.
