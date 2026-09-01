# Aether Kernel Wiki

**A distributed, open-source spatial operating system — a unified semantic layer for AR/VR, robotics, autonomous vehicles, and sensor networks.**

> Created and authored by **Ciprian Ștefan Pleșca**
> GitHub: [@Ciprian-LocalPulse](https://github.com/Ciprian-LocalPulse)

---

## What is Aether Kernel?

Aether Kernel is a research blueprint and reference-implementation scaffold for a **capability-based microkernel operating system** that lets every device — AR/VR headsets, autonomous vehicles, robots, neural interfaces, and ordinary sensors — perceive, understand, and act inside the *same* shared spatial reality, without custom per-device integration work.

It is the practical, code-level companion to the academic-style *Aether Kernel Technical Blueprint*, written and designed by **Ciprian Ștefan Pleșca**.

## Why this project exists

Today's AR, robotics, and autonomous-vehicle stacks are fragmented: every platform keeps its own model of the world, its own sync protocol, its own data silo. Aether Kernel's goal is to become the **"Linux of the physical world"** — a neutral, secure, open foundation that any developer or company can build spatial applications on top of.

## System overview

```mermaid
graph TD
    A[Aether Application Layer] --> B["Aether SDK & Toolchain (Rust / C++ / Python / JS)"]
    B --> C[Perception Engine — C++]
    B --> D["Temporal Sync Engine — Rust (CRDT / QUIC)"]
    B --> E["Intent Router — Python (LLM-backed NLU)"]
    C --> F["Aether Microkernel — Rust (capability-based)"]
    D --> F
    E --> F
    F --> G[Hardware Abstraction Layer]

    style A fill:#4f46e5,color:#fff
    style F fill:#0f172a,color:#fff
    style G fill:#64748b,color:#fff
```

## Wiki map

| Page | Contents |
|---|---|
| [Architecture Overview](Architecture-Overview) | Layered architecture, component map, end-to-end data flows |
| [Microkernel](Microkernel) | Capability model, scheduler, IPC, process/memory isolation |
| [Perception Engine](Perception-Engine) | Sensor fusion, SLAM, semantic segmentation, scene graph |
| [Temporal Sync Engine](Temporal-Sync-Engine) | CRDTs, wire protocol, spatial sharding, transport |
| [Intent Router](Intent-Router) | NLU, GOAP planning, execution, multi-agent coordination |
| [SDKs and Client API](SDKs-and-Client-API) | Rust / Python / JS / C++ client bindings |
| [Security Model](Security-Model) | Trust boundaries, security principles, implementation status |
| [Threat Model](Threat-Model) | STRIDE-based threat catalogue and mitigations |
| [Identity and DID Scheme](Identity-and-DID-Scheme) | `did:aether`, capability tokens, decentralized identity |
| [Governance](Governance) | Current BDFL stage, target foundation model, RFC process |
| [Roadmap](Roadmap) | Six-stage incremental implementation plan |
| [Getting Started and Examples](Getting-Started-and-Examples) | Build instructions, the Hello-Object-Sync demo |
| [Support and Contributing](Support-and-Contributing) | How to fund, and how to contribute technically |

## Project status

> **Research blueprint + working scaffold.** This is an early-stage,
> independently funded research project. Every subsystem in this wiki
> has a real module boundary, real build configuration, and a working
> stub implementation in its target language — this is **not** a
> production-ready operating system yet. See the [Roadmap](Roadmap) for
> the incremental path from scaffold to a physical-robot-driving system.

## License

Licensed under the Apache License 2.0.

## Citation

```
Pleșca, C. Ș. (2026). Aether Kernel: A Distributed Spatial Operating System — Technical Blueprint.
https://github.com/Ciprian-LocalPulse/aether-kernel
```

---

*Aether Kernel — designed, authored, and maintained by **Ciprian Ștefan Pleșca**.*
