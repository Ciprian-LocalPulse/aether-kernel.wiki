# Getting Started

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

This page walks through cloning the repository, checking your toolchain, building every subsystem, and running the Stage 0 exit-criterion demo end to end.

> **Project status.** Aether Kernel is an early-stage, funding-constrained open research project. What's here is a rigorously structured **architecture and scaffold** — real module boundaries, real build configuration, working stub implementations — not a production-ready OS. See [Roadmap](Roadmap-and-Governance) for the incremental path.

## 1. Clone and check your environment

```bash
git clone https://github.com/Ciprian-LocalPulse/aether-kernel.git
cd aether-kernel
./scripts/setup.sh
```

`setup.sh` never installs anything silently — it only reports what's present and what's missing:

```mermaid
flowchart LR
    A[Run scripts/setup.sh] --> B{Toolchain present?}
    B -- "cargo found" --> C["OK: kernel, sync-engine, sdk/rust"]
    B -- "cmake + g++ found" --> D["OK: perception-engine, sdk/cpp"]
    B -- "python3 found" --> E["OK: intent-router, sdk/python"]
    B -- "node + npm found" --> F["OK: sdk/js"]
    B -- "missing" --> G["Prints exactly which tool to install"]
```

## 2. Build every subsystem

Each module builds independently at this scaffold stage:

```bash
# Microkernel (Rust)
cd kernel && cargo build && cd ..

# Sync Engine (Rust)
cd sync-engine && cargo build && cd ..

# Perception Engine (C++)
cd perception-engine && cmake -B build && cmake --build build && cd ..

# Intent Router (Python)
cd intent-router && pip install -e ".[dev]" && cd ..

# JS/TS SDK
cd sdk/js/aether-sdk && npm install && npm run build && cd ../../..
```

Or build and test everything in one pass — it skips (with a warning) any subsystem whose toolchain isn't installed, so it's safe on a partial dev machine:

```bash
./scripts/build_all.sh
```

## 3. Run the Stage 0 demo: Hello Object Sync

This is the concrete, demoable Stage 0 exit criterion from the [Roadmap](Roadmap-and-Governance): two independent processes each hold a CRDT `LwwRegister` representing a cube's position, exchange updates over the sync-engine's in-memory transport, and **converge** to the same state regardless of the order updates arrive.

```bash
cd examples/hello-object-sync/rust-node-a
cargo run
```

Expected output:

```
[node-a] local cube position: (0, 0, 0) @ t=0
[node-a] applying local move -> (1, 0, 0) @ t=1
[node-a] received remote update from node-b -> (1, 2, 0) @ t=2
[node-a] converged state: (1, 2, 0)
```

`rust-node-b` mirrors the same flow from the other side. Run both and compare — they converge on the identical `(1, 2, 0)` despite applying updates in a different order, which is the entire point of using a CRDT here.

```mermaid
sequenceDiagram
    participant A as Node A (LwwRegister)
    participant B as Node B (LwwRegister)
    A->>A: local move -> (1, 0, 0) @ t=1
    B->>B: local move -> (1, 2, 0) @ t=2
    A->>B: Publish (1, 0, 0) @ t=1
    B->>A: Publish (1, 2, 0) @ t=2
    Note over A,B: LWW merge by timestamp
    A->>A: converged: (1, 2, 0)
    B->>B: converged: (1, 2, 0)
```

This intentionally uses the in-memory test transport, not a real network socket — the goal at Stage 0 is to prove **CRDT convergence semantics** end to end. Swapping in a real QUIC transport later (Stage 2) does not require changing `rust-node-a` or `rust-node-b`'s logic, only how the `Transport` is constructed.

## Repository layout

| Path | Language | Purpose |
|---|---|---|
| [`kernel/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/kernel) | Rust | Capability-based microkernel (scheduler, IPC, memory, capabilities) |
| [`perception-engine/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/perception-engine) | C++ | Sensor fusion, SLAM, semantic segmentation, scene graph |
| [`sync-engine/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/sync-engine) | Rust | CRDT-based Temporal Sync Engine over QUIC |
| [`intent-router/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/intent-router) | Python | NLU, planning (GOAP/PDDL), multi-agent coordination |
| [`sdk/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/sdk) | Rust, Python, JS/TS, C++ | Client SDKs — see [SDKs](SDKs) |
| [`security/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/security) | — | See [Security & Threat Model](Security-and-Threat-Model) |
| [`examples/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/examples) | Rust | This Hello Object Sync demo |
| [`docs/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/docs) | — | Whitepaper, architecture, roadmap, governance |

---

*Getting Started guide by **Ciprian Ștefan Pleșca**. Next: [SDKs](SDKs) · [Security & Threat Model](Security-and-Threat-Model) · [Roadmap & Governance](Roadmap-and-Governance).*