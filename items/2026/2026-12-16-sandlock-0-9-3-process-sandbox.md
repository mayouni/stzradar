# Sandlock 0.9.3: an ordinary Linux process confined well enough to build the kernel, with no container, no VM and no root

```json
{
  "id": "2026-12-16-sandlock-0-9-3-process-sandbox",
  "date": "2026-12-16",
  "title": "Sandlock 0.9.3: an ordinary Linux process confined well enough to build the kernel, with no container, no VM and no root",
  "kind": "release",
  "summary": "Sandlock, from Multikernel Technologies (Rust, Apache 2.0), confines a single Linux process with three kernel features: Landlock for files, network and inter-process communication, seccomp-bpf to filter system calls, and seccomp user notification, where a supervisor answers the calls it must judge (resource limits, allowed addresses, a virtual /proc). It needs no root, no cgroups and no image, and starts in about 5 ms against about 200 ms for a container. Version 0.9.3, of 2026-12-16, remaps UDP ports as well as TCP, shows the sandbox a default-deny /sys (only its own CPUs, the NUMA layout, loopback and the GPUs handed to it), lists directories after a copy-on-write at native speed again (100,000 entries in 0.2 s, against 2.9 s), leaves fork to the kernel so that parallel make no longer fails at random, and runs on kernels without process_vm_readv and on riscv64. It needs Linux 6.12 or later for all its rules.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "Softanza's OS boundary confines a node on Windows with an AppContainer and a job object, enforcing six grants: read, write, network, children, memory and processor. Sandlock enforces the same six on Linux as a plain process, which is the shape the boundary's Linux side can take.",
    "developer": "An agent that runs code needs a boundary the code cannot talk its way out of. Sandlock adds what a file rule cannot express: an allowlist of HTTP method, host and path, and a dry run that shows which files a command would change before any is kept."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "security",
    "agents"
  ],
  "concerns": [
    "trust",
    "sovereignty"
  ],
  "actions": [
    {
      "area": "stzlib.security",
      "do": "map each grant of the engine's OS boundary (read, write, network, children, memory, processor) to Landlock and seccomp rules on Linux, with Sandlock 0.9.3 as the reference implementation, and decide between calling its C library (libsandlock_ffi, Apache 2.0) and writing the rules in the engine; give the Linux side the same guards as the Windows side",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-16",
        "routed": "2026-12-16"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "multikernel/sandlock",
      "url": "https://github.com/multikernel/sandlock",
      "by": "Multikernel Technologies",
      "read": "2026-12-16"
    },
    {
      "title": "Sandlock v0.9.3 release notes",
      "url": "https://github.com/multikernel/sandlock/releases/tag/v0.9.3",
      "by": "Multikernel Technologies",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-03-16",
  "tags": [
    "sandbox",
    "linux",
    "landlock",
    "seccomp",
    "agents",
    "rust"
  ]
}
```

## What it is

**Sandlock** confines one Linux process, the way a container confines a whole system, with three features of the
Linux kernel:

- **Landlock**, which limits the files a process may read or write, the network ports it may use and the processes it
  may signal;
- **seccomp-bpf**, which filters the system calls the process may make;
- **seccomp user notification**, which sends some system calls to a supervisor that answers them: memory and process
  limits, the addresses the process may reach, and a virtual `/proc` that shows only the sandbox.

It needs no root, no cgroups, no namespaces and no image. Its README gives a start time of about 5 ms, against about
200 ms for a container and 100 ms for a microVM. A command runs as `sandlock run -r /usr -w /tmp -m 512M -- prog`.
It adds what file rules cannot say: an allowlist of HTTP requests by method, host and path, through a transparent
proxy; a **copy-on-write** working folder, where writes are kept only when the command succeeds; and a dry run that
lists what a command would change, then discards it. It comes as a Rust library, a command line, a C library, Python
and Go bindings, and an OCI runtime for containerd and Kubernetes. Multikernel Technologies publishes it under Apache
2.0; its rules need Linux 6.12 or later.

## What 0.9.3 brings

Version 0.9.3 was published on 2026-12-16, with six contributors new to the project.

| change | what it does |
|---|---|
| UDP port remapping | DNS servers and resolvers run on remapped ports; each protocol keeps its own map |
| a default-deny `/sys` | the sandbox sees only its own CPUs, the NUMA layout, loopback and the GPUs handed to it |
| copy-on-write speed | only changed folders are merged: 100,000 entries list in 0.2 s again, against 2.9 s |
| `fork` left to the kernel | parallel `make -j` builds no longer fail at random on an interrupted `fork` |
| more hosts | kernels without `process_vm_readv` (Docker Sandbox microVMs), `shm_rmid_forced`, riscv64 |
| image pulls | zstd layers decode about 2.7 times faster |

The release also tightens about a dozen parsers that read outside input: HTTP rules, host names, the
`WWW-Authenticate` header of image registries. The port report changes shape, per protocol, with no compatibility
layer. The release's title claim is a Linux kernel built inside the sandbox.

## Why it matters to Softanza

Softanza's OS boundary confines a node on Windows with an AppContainer and a job object, and enforces six grants:
read, write, network, children, memory and processor. Its Linux side is the next part to build. Sandlock enforces the
same six on Linux as an ordinary process, with no root, which is how Softanza's nodes run, and its HTTP allowlist and
dry run match what the agent skills ask of a boundary. Its 0.9.3 notes also show the costs to expect: a supervisor
that intercepts `fork` breaks parallel builds, and a merged folder listing slows every later listing unless only
changed folders are merged.

## What we do

- Send to the security desk: map the boundary's six grants to Landlock and seccomp, with Sandlock as the reference,
  and choose between its C library and the engine's own rules.
- Look again by 2027-03-16.

## Sources

- Multikernel Technologies, [Sandlock](https://github.com/multikernel/sandlock), README, read 2026-12-16.
- [Release notes of v0.9.3](https://github.com/multikernel/sandlock/releases/tag/v0.9.3), 2026-12-16.
- Multikernel Technologies, LinkedIn post of 2026-12-16, read as text pasted by the reader.
