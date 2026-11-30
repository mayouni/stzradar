# OpenAI and Cisco publish Shirudo, free software that loads small signed programs into the core of a running Linux system to block an attack on a known flaw until the fix is installed; the system checks each program's signature before loading it, and the computer's security chip records every load

```json
{
  "id": "2026-11-28-shirudo-live-patching",
  "date": "2026-11-28",
  "updated": "2026-11-30",
  "title": "OpenAI and Cisco publish Shirudo, free software that loads small signed programs into the core of a running Linux system to block an attack on a known flaw until the fix is installed; the system checks each program's signature before loading it, and the computer's security chip records every load",
  "kind": "security",
  "summary": "On November 23, 2026 OpenAI and Cisco introduced Shirudo, open-source software (licence BSD 2-Clause; its programs for the kernel under both BSD and GPL) that protects a running Linux system while a fix for a known flaw is prepared. The kernel is the core of the operating system. A protection, which the project calls an upatch, is a signed eBPF program: eBPF lets small, checked programs run inside the Linux kernel without changing the kernel itself. An upatch attaches to fixed points in the kernel or in other programs, called hooks (among them BPF LSM, fentry and fexit, uprobes and XDP). Before loading it, the kernel checks its digital signature (of the ML-DSA-87 kind) against a locked set of trusted keys. Every change to the set of loaded protections is added to a record in the TPM 2.0, a security chip in the computer, and that record can be checked later on another machine. Engineers and AI agents can write upatches. In a controlled test, a protection written by Codex, OpenAI's coding agent, added a check on the input of Java's Base64 decoder, a common text-decoding routine, and blocked an attempted attack on a running Elasticsearch search service without restarting it. The project describes itself as pre-release, and it requires a kernel carrying its own patches for signed loading. The claims are the vendors' own.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A known flaw in a running service can be blocked before its fix is installed: a small signed program in the kernel, the core of the operating system, checks the input the attack needs. It is a temporary protection for the days between the public warning about the flaw and the fix. Its signature, and its record in the computer's security chip (TPM), show which protections ran.",
    "maintainer": "Harobanda, Softanza's system for declaring the machine an application runs on, fixes the exact version of the kernel each machine uses. When a public warning about a flaw arrives, the machine waits for the next fixed version. Shirudo shows a way to protect it during that wait: a narrow program, signed, loaded while the machine runs and recorded, which an AI agent can write. Its requirement, a kernel with Shirudo's patches and a locked set of trusted keys, is the cost to weigh when the next kernel version is chosen."
  },
  "areas": ["harobanda", "security"],
  "domains": ["security", "agents"],
  "concerns": ["trust", "speed"],
  "actions": [
    {"area": "harobanda", "do": "for the next public warning about a flaw in a kernel version or a service fixed in a Harobanda machine, write down the days between the warning and the version that fixes it; and evaluate on one machine whether a signed eBPF protection built like Shirudo's, with its loading recorded, covers those days", "state": "routed", "dates": {"proposed": "2026-11-28", "routed": "2026-11-28"}}
  ],
  "status": "routed",
  "confidence": "claimed",
  "sources": [
    {"title": "OpenAI and Cisco introduce Shirudo", "url": "https://openai.com/index/introducing-shirudo/", "by": "OpenAI", "read": "2026-11-28"},
    {"title": "shirudo", "url": "https://github.com/shirudo-dev/shirudo", "by": "shirudo-dev", "read": "2026-11-28"},
    {"title": "Shirudo documentation", "url": "https://docs.shirudo.dev/", "by": "shirudo-dev", "read": "2026-11-28"}
  ],
  "review_by": "2027-02-28",
  "tags": ["ebpf", "live-patching", "linux", "tpm", "signing", "vulnerability-response", "agents"]
}
```

## What happened

OpenAI and Cisco introduced Shirudo on November 23, 2026. It is open-source software that protects a running Linux
system between the day a security flaw is made public and the day its fix is installed. The name is Japanese for
shield.

- **What a protection is.** The core of Linux is its kernel, which controls memory, programs and devices. eBPF is a
  feature of the Linux kernel that lets small programs run inside it; the kernel checks each one before it runs, and
  the kernel itself is not changed. A Shirudo protection, which the project calls an upatch, is a signed eBPF program
  that prepares its data and loads its parts from inside the kernel. It attaches to hooks, fixed points where the
  kernel or another program lets extra code run. Its hooks include BPF LSM (security decisions), fentry and fexit,
  fmod_ret (the start and end of kernel functions), uprobes and uretprobes (points in ordinary programs), XDP (network
  packets as they arrive) and raw tracepoints. Protections for programs written in Java are checked outside the
  kernel, in user space, where ordinary programs run.
- **Who may load one.** Each upatch carries a digital signature of the ML-DSA-87 kind, kept in a separate file. The
  kernel checks it against its locked set of trusted keys, called the `.bpf` keyring, before loading. Root, the
  administrator account of the machine, cannot prepare a load without the key.
- **What is recorded.** A TPM 2.0 is a security chip in the computer that keeps records which software cannot
  rewrite. Every change to the set of loaded protections is added to one of its records, which starts fresh at each
  boot. The command `shirudo attest` returns evidence of that record that can be checked later on another machine.
- **Who writes them.** The documentation says engineers and AI agents can read, write and maintain upatches. In
  OpenAI's controlled test, a protection written by Codex, OpenAI's coding agent, added a check on the input of Java's
  Base64 decoder, a common routine that turns text back into data. It blocked an attempted attack on a running
  Elasticsearch service, a widely used search program, with no restart.

The licence is BSD 2-Clause, a permissive open-source licence; the programs that run in the kernel are under both
BSD and GPL. The project describes itself as pre-release. For real use it requires a kernel carrying its patches and
its interface for signed loading, plus a TPM 2.0. Removing a protection is done in user space. The project names one
case that defeats every check: a flaw in the kernel itself. Its automatic tests run on the two common processor
families, x86-64 and arm64.

## Why it matters to Softanza

Harobanda is Softanza's system for declaring the machine an application runs on, and it fixes the exact version of
the kernel each machine uses. When a public flaw reaches that kernel version, the machine waits for the next fixed
version. Shirudo is a way to protect it during that wait. A narrow program, signed, is loaded into the running machine
and recorded in its security chip, which matches Harobanda's practice of declaring and recording what runs. It also
shows an AI agent writing the protection, held in check by a signature the agent cannot make itself. Its cost is a
kernel with Shirudo's patches and a locked set of trusted keys, which Harobanda can weigh when it chooses its next
kernel version.

## What we do

- Send to Harobanda: record the days between the next public warning about a flaw and the kernel version that fixes
  it, and evaluate one signed eBPF protection built like Shirudo's on one machine.
- Look again by 2027-02-28, when the project may have a release.

## Sources

- OpenAI, [OpenAI and Cisco introduce Shirudo](https://openai.com/index/introducing-shirudo/), November 23, 2026;
  the [repository](https://github.com/shirudo-dev/shirudo) and its [documentation](https://docs.shirudo.dev/), read
  2026-11-28 through a program that summarises pages, the documentation's front page and signed-loader page only. All
  claims are the vendors' own.
