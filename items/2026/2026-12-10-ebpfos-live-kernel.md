# eBPFOS: Linux compiled into eBPF components, any of which is replaced live for one scope, with four guarantees proved in Lean

```json
{
  "id": "2026-12-10-ebpfos-live-kernel",
  "date": "2026-12-10",
  "title": "eBPFOS: Linux compiled into eBPF components, any of which is replaced live for one scope, with four guarantees proved in Lean",
  "kind": "paper",
  "summary": "eBPFOS, a GPL research prototype published 2026-12-01, compiles the C source of Linux 7.1.8 into eBPF components, 31,692 functions on its isolation configuration, so that the running kernel can replace any of them for a chosen scope: the whole machine, a process tree, a cgroup or one object. 66 to 70% of the components pass the kernel's eBPF verifier and the rest run as trusted, recorded as such; 91.5 to 91.8% of the functions are replaced and restored live with no hook prepared in advance, with a median publication time of 87 ms. A Lean model proves four guarantees for these updates, in 1,704 theorems and lemmas with no unproved step. It states its own bounds: x86-64 only, pinned to one Linux version, kernel state shared, and a rollback that does not undo what applications wrote.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Harobanda describes a whole machine in one file and checks every boot against it. eBPFOS shows a kernel whose parts are replaced while it runs, for one process tree at a time, with proved guarantees: the form a declared machine's updates could take, declared per scope and checked like the boot.",
    "learner": "eBPF is a way to run small, checked programs inside the Linux kernel. Compiling the kernel's own functions into eBPF makes each of them replaceable while the system runs."
  },
  "areas": ["harobanda"],
  "domains": ["devices", "code"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "harobanda", "do": "weigh scoped live replacement in the declared machine: an update to one component declared for a scope (a service, a process tree), published while the machine runs, with its rollback and the checks recorded, after eBPFOS's design and its four proved guarantees", "state": "routed", "dates": {"proposed": "2026-12-10", "routed": "2026-12-10"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "eBPFOS: compile Linux into eBPF and make it a dynamically composable operating system", "url": "https://github.com/eunomia-bpf/ebpfos", "by": "eunomia-bpf", "read": "2026-12-10"}
  ],
  "review_by": "2027-03-10",
  "tags": ["ebpf", "linux", "live-patching", "formal-verification", "operating-systems"]
}
```

## What happened

eBPFOS, from the eunomia-bpf project, published on 2026-12-01 under GPL-2.0, compiles the C source of Linux 7.1.8
into eBPF programs, one per function, grouped with their private state. eBPF lets checked programs run inside the
kernel; making every kernel function one of them lets the running kernel replace any part while applications keep
running.

| measure, on its isolation configuration | result |
|---|---|
| functions compiled as eBPF | 31,692 of 31,692 |
| passing the kernel's eBPF verifier | 66.2%; the rest run as trusted, recorded as such |
| replaced and restored live, no hook prepared | 91.8% |
| median time to publish a new version | 87 ms |
| proofs in Lean | four guarantees, 1,704 theorems and lemmas, no unproved step |

A new version runs for a chosen scope: the machine, a process tree, a cgroup, one object. Its examples include an
update of the ext4 file system while PostgreSQL handles transactions, and twelve versions published in a row under
load with 200,179 transactions and no failure. It states its bounds: a research prototype, x86-64 only, pinned to
Linux 7.1.8, kernel state shared, and a rollback that restores the code but not what applications wrote.

## Why it matters to Softanza

Harobanda, Softanza's declared machine, describes a whole computer in one text file and checks every boot against
it. eBPFOS shows the next step for such a machine: a part of the kernel replaced while it runs, for one service or
process tree, with rollback and with guarantees proved on a model. In a declared machine, such an update would be
declared per scope and checked like the boot.

## What we do

- Send to Harobanda: weigh scoped live replacement, declared per scope and checked, after eBPFOS's design.
- Look again by 2027-03-10.

## Sources

- eunomia-bpf, [eBPFOS](https://github.com/eunomia-bpf/ebpfos), README read on 2026-12-10.
