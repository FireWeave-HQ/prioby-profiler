# How Prioby works

In plain words: which function in your app is busy, which one waits, and how Prioby knows. The exact rules are in [what the numbers mean](numbers.md).

Prioby does **not** record when a function starts and ends. It takes two separate measurements.

| You see | How it is measured |
| --- | --- |
| CPU per function (busy) | 19 times a second on each CPU core, note which function is running. An estimate from samples. |
| Waiting per function | Time each **call** (database, network, forced save to disk) inside Linux, and note which function made it. |

## The parts

```mermaid
flowchart LR
  A[Your apps] --> L[Linux + Prioby's eBPF programs]
  L --> C[Collector]
  C -- every 10 s --> P[(Parca server: storage)]
  U[Prioby page] -- reads --> P
```

eBPF lets small programs run at chosen places inside Linux. Linux checks each one before it runs it.

## One call

```mermaid
sequenceDiagram
  participant F as Your function
  participant L as Linux + eBPF
  participant D as Database
  F->>L: send
  Note over L: note the time and the chain of calling functions
  L->>D: query
  D->>L: reply
  F->>L: read reply
  Note over L: note the time again
```

On a busy app the chain of functions is noted for a sample of the calls, not for every one.

## Bun

Bun compiles your code while it runs, and sends queries from its own event loop, where your function is not on the stack.

```mermaid
sequenceDiagram
  participant F as Your async function
  participant B as Bun
  participant L as Linux + eBPF
  participant D as Database
  F->>B: await query
  Note over F: pauses
  B->>L: send
  Note over L: time noted, function not known yet
  L->>D: query
  D->>L: reply
  B->>L: read reply
  Note over L: time noted
  B->>F: resume
  Note over L: see which function is resumed: the wait is its wait
```

- **Names** are read from the memory of the running app: each running function points to Bun's notes about it, and from there to its source text. Nothing is added to your code or your files. To see which function is resumed, Linux puts a temporary breakpoint into the running program's memory.
- **A very busy app** is watched only part of the time; the calls in between go to the function that the same query or request belonged to.
- What Bun apps do not show (callbacks, `return` without `await`, disk flushes per function): [overview](overview.md#how-bun-is-profiled).

## What it costs

Measured with v1.4.0 on 2026-12-26: a virtual machine with 6 CPUs (arm64, Linux 7.0), four busy apps, default settings. **v1.5 was not measured.**

| | Cost |
| --- | --- |
| Collector | 1.3% of one CPU core, 63 MiB for its process (about twice that with its tables in the kernel) |
| Inside the kernel | 1.0% of one CPU core |
| Requests a second of the apps | 0 to 1.3% fewer, within the noise of the test |

It can cost more on your host, for example in a virtual machine with nested virtualization. All numbers and the method: [overhead](numbers.md#overhead).
