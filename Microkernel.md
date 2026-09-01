# Microkernel (`kernel/`, Rust)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

The Aether Microkernel is a **capability-based** microkernel: no process has ambient authority over any resource it hasn't been explicitly handed a token for. This mirrors the seL4 / Zircon capability model.

## Modules

| File | Responsibility |
|---|---|
| `capability.rs` | Capability tokens and the access-control model |
| `scheduler.rs` | EDF real-time scheduling + best-effort round robin |
| `ipc.rs` | Async, zero-copy message passing between processes |
| `memory.rs` | Address-space isolation and controlled memory sharing |
| `process.rs` | Process lifecycle and the kernel's minimal syscall-like API |
| `lib.rs` | Public crate API surface |

## Capability model

Every resource — a memory region, an IPC port, a device, a process — is reached only through a `Capability`: an unforgeable token naming the resource plus the `Rights` the holder has over it.

```mermaid
classDiagram
    class CapabilityId {
        +u64 id
    }
    class Rights {
        <<bitflags>>
        READ
        WRITE
        EXECUTE
        GRANT
        REVOKE
    }
    class CapabilityTarget {
        <<enum>>
        MemoryRegion(u64)
        IpcPort(u64)
        Device(String)
        Process(u64)
    }
    class Capability {
        +CapabilityId id
        +CapabilityTarget target
        +Rights rights
    }
    class CapabilityTable {
        -u64 next_id
        -HashMap~CapabilityId, Capability~ entries
        +derive(parent, weaker_rights) Capability
        +revoke(id)
    }

    Capability --> CapabilityId
    Capability --> CapabilityTarget
    Capability --> Rights
    CapabilityTable --> Capability
```

### Attenuation, never amplification

A capability may only be *derived* into a strictly weaker capability (fewer rights over the same or a narrower target) — never amplified. This single rule is what makes the whole access-control model auditable.

```mermaid
graph LR
    A["Capability\n(READ | WRITE | GRANT)"] -->|derive: drop WRITE| B["Capability'\n(READ | GRANT)"]
    B -->|derive: drop GRANT| C["Capability''\n(READ only)"]
    A -.->|❌ not allowed| D["Capability'''\n(READ | WRITE | EXECUTE)"]

    style D fill:#7f1d1d,color:#fff
```

## Scheduling

Two scheduling classes coexist: **Earliest-Deadline-First (EDF)** real-time tasks (perception pipeline ticks, sync-engine ticks) always outrank **best-effort** round-robin tasks.

```mermaid
graph TD
    Q["Scheduler run-queue"]
    Q --> RT["RealTime{deadline_ns}\n— EDF ordered, smallest deadline first"]
    Q --> BE["BestEffort\n— round robin"]
    RT -->|always preempts| BE
```

## IPC

`ipc.rs::IpcBus` models async, zero-copy message passing semantics between processes. The real shared-memory zero-copy transport is a Stage 2+ implementation detail; the scaffold models the *semantics* processes rely on today so application code above it doesn't change when the transport does.

## Process & memory isolation

`process.rs::ProcessTable` governs process lifecycle and the kernel's minimal syscall-like API. `memory.rs::MemoryManager` is currently a **policy layer** — real MMU-backed page isolation is a Stage 2+ roadmap item (bare-metal / seL4-hosted port).

## Design note

This scaffold models the kernel in user-space Rust (no `#![no_std]` yet) so the design — capabilities, scheduling policy, IPC semantics — can be prototyped, tested, and reasoned about before committing to a bare-metal or seL4-hosted target.

## Build & test

```bash
cd kernel
cargo build
cargo test
cargo clippy -- -D warnings
```

---

*Microkernel design by **Ciprian Ștefan Pleșca**. See [Architecture Overview](Architecture-Overview) · [Security Model](Security-Model) · [Roadmap](Roadmap).*
