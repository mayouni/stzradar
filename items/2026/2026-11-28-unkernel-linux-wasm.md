# unkernel compiles the Linux 7 kernel, the core of the Linux system, into one WebAssembly module that a web browser can run, starts it to a command prompt in under a second in a browser tab or in Node, and runs unchanged Alpine and Debian programs for Arm processors on an imitated processor

```json
{
  "id": "2026-11-28-unkernel-linux-wasm",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "unkernel compiles the Linux 7 kernel, the core of the Linux system, into one WebAssembly module that a web browser can run, starts it to a command prompt in under a second in a browser tab or in Node, and runs unchanged Alpine and Debian programs for Arm processors on an imitated processor",
  "kind": "release",
  "summary": "unkernel, by Pooya Parsa and paid for by Vercel's open source programme, builds the Linux 7.x kernel, the core of the operating system, as a single WebAssembly module. WebAssembly is a compact code format that web browsers and Node (a program that runs JavaScript outside a browser) can run safely. The kernel keeps real memory management, with page tables and an MMU, the part that gives each program its own view of memory. It grew from Joel Severin's arch/wasm port of Linux. The kernel is compiled, not imitated. The programs that run on it are unchanged Linux programs built for 64-bit Arm processors (aarch64). They run on kwemu, an imitated processor written in the Zig language and built into the kernel. Its JIT, a part that turns often-used code into faster code while the program runs, translates that code to WebAssembly. The kernel reaches its first program (/init) in about 70 ms, and an Alpine Linux command prompt appears 0.3 s after Node starts. Asking the system for the parent program's number (getppid) takes about 170 ns, against 110 on a real machine; starting a program, ending it and waiting for it (fork, exit and wait) takes about 60 microseconds. Several imitated processors run side by side on shared memory, and 4 of them make parallel work about 3 times faster. The files come from a read-only image in the erofs format under a disk in the ext4 format that keeps changes; in the browser, changes are kept in IndexedDB, the browser's own storage. Networking uses Linux's own network code, reaching the outside through a Wisp proxy (a relay server) in the browser, or through the host computer's connections in Node. The repository (pithings/unkernel, GPL-2.0 licence, on GitHub, opened 2026-11-12) is public. The figures are the author's own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A real Linux, with its packages, can now run in a browser tab or a Node process with nothing installed: about 10 MB to download, a command prompt in under a second, and a disk that keeps its changes. Programs that compute heavily run much slower than on a real machine, because their processor instructions are imitated.",
    "maintainer": "Harobanda, Softanza's system for declaring the machine an application runs on, can add a new kind of machine: one that exists only inside a browser tab or a Node process. It behaves like real Linux, keeps its files, and reaches the network through a relay. It is a target to measure for trying a Softanza application with nothing installed."
  },
  "areas": ["harobanda"],
  "domains": ["devices", "web"],
  "concerns": ["sovereignty", "cost", "speed"],
  "actions": [
    {"area": "harobanda", "do": "measure unkernel as a declared machine: run a build of a Softanza tool for 64-bit Arm Linux under it, in Node and in the browser, and record the time from start to first output, the tool's run time against a real machine, the memory held, and whether its files persist across page reloads", "state": "routed", "dates": {"proposed": "2026-11-28", "routed": "2026-11-28"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "unkernel", "url": "https://unkernel.dev/", "by": "Pooya Parsa", "read": "2026-11-28"},
    {"title": "unkernel documentation", "url": "https://docs.unkernel.dev/", "by": "Pooya Parsa", "read": "2026-11-28"},
    {"title": "pithings/unkernel", "url": "https://github.com/pithings/unkernel", "by": "Pooya Parsa", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["webassembly", "linux", "browser", "emulation", "jit", "sandbox", "zig"]
}
```

## What happened

Pooya Parsa published unkernel, paid for by the open source programme of Vercel, a web hosting company. It is the
Linux kernel built as one WebAssembly module, running in a browser tab or in Node. The kernel is the core of an
operating system: it manages memory, programs and devices. WebAssembly is a compact code format that web browsers can
run safely and quickly; Node is a program that runs web code outside a browser. The repository opened on GitHub on
November 12, 2026.

- **The kernel.** Linux 7.x, with real memory management: page tables and an MMU (memory management unit), which
  give each program its own view of memory. It grew from Joel Severin's arch/wasm, an earlier adaptation of Linux to
  WebAssembly. Each extra processor is a thread, a line of work that shares memory with the others, and costs 9 MiB of
  the imitated machine's memory. Four processors run parallel work about 3 times faster; 8 or 16 add little.
- **The programs.** Unchanged Linux programs built for 64-bit Arm processors (aarch64), taken from the packages of
  two Linux distributions, Alpine and Debian. They run on kwemu, an imitated (emulated) processor written in the Zig
  language and built into the kernel. Its JIT (just-in-time compiler) translates code that runs often into WebAssembly
  while the program runs, including the processor's special instructions for encryption (AES, PMULL and SHA).
- **The disks.** The system's files come from a read-only image packed in the erofs format. Above it sits a disk in
  the ext4 format that holds the changes and keeps them. In the browser, the image is read from the web in pieces, as
  needed, and changes are kept in IndexedDB, the browser's own storage.
- **The network.** Off unless turned on. The imitated machine runs Linux's own network code (TCP/IP). In the
  browser, it reaches the outside through a Wisp proxy, a relay server. The relay sees the names of the computers
  reached, their ports and any unencrypted web traffic; encrypted connections (TLS) stay encrypted from the program to
  the far end. In Node, it uses the host computer's own connections. Connections from outside come in through vsock, a
  channel between a host and the machine it runs.

The author's measures, taken on 14 and 18 November 2026. "getppid" asks the system for the number of the program
that started this one. "fork, exit and wait" starts a new program, ends it and waits for it. QEMU is a widely used
program that imitates a whole computer, given here for comparison.

| measure | unkernel | native (real machine) | QEMU imitating a whole computer |
|---|---|---|---|
| getppid | about 170 ns | 110 ns | 1.7 microseconds |
| fork, exit and wait | about 60 microseconds | about 70 | 1.2 ms |

The kernel starts its first program (/init) about 70 ms after start, and the Alpine command prompt appears 0.3 s after
Node starts. The browser demonstration downloads about 10 MB. It needs a recent feature of WebAssembly called JS
Promise Integration, found in Node 24, Chrome and Edge 137, Firefox 153, Safari 27 or later.

## Why it matters to Softanza

Harobanda is Softanza's system for declaring the machine an application runs on. unkernel makes that machine a
browser tab or a Node process, with real Linux system calls (the requests a program makes to the kernel), packages, a
disk that keeps its changes, and a network through a relay whose view is known. Its system calls run close to the
speed of a real machine, while the programs' own instructions are imitated. That tells Harobanda what such a machine
is good for: tools and command prompts first, and heavy computation on a real machine.

## What we do

- Send to Harobanda: measure unkernel as a declared machine, with a build of a Softanza tool for 64-bit Arm Linux,
  in Node and in the browser.
- Look again by 2027-02-28.

## Sources

- Pooya Parsa, [unkernel](https://unkernel.dev/), started in a browser tab on 2026-11-28; its
  [documentation](https://docs.unkernel.dev/), introduction and the pages for programmers (its SDK) on workers, disks, network and options, read
  2026-11-28 through a program that summarises pages; and the [repository](https://github.com/pithings/unkernel), whose
  licence GitHub reports as GPL-2.0. All figures are the author's own.
