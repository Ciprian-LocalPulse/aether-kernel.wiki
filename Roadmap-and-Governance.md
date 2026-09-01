# Roadmap & Governance

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

This page covers the technical blueprint's scope, the incremental roadmap, how decisions get made today, how to contribute, and how to support the project.

## The blueprint, in one page

Aether Kernel is described in full in the **Aether Kernel Blueprint** (`docs/whitepaper/AETHER_KERNEL_BLUEPRINT.md`), version 0.9, authored by **Ciprian Ștefan Pleșca**. It is a distributed, open-source operating system meant to give AR/VR devices, robots, autonomous vehicles, and sensors a shared, secure, low-latency model of the physical world — the "Linux of the physical world."

**Design principles:** openness and neutrality (Apache 2.0 core) · security by design · ultra-low latency (sub-10ms spatial sync target) · planetary scalability · universal interoperability · privacy and user control (raw data never leaves the device by default).

```mermaid
graph TD
    App["Aether Application Layer"] --> SDK["Aether SDK and Toolchain - Rust/C++/Py/JS"]
    SDK --> PE["Perception Engine (C++)"]
    SDK --> SE["Temporal Sync Engine (Rust)"]
    SDK --> IR["Intent Router (Python)"]
    PE --> MK["Aether Microkernel - capability-based, Rust"]
    SE --> MK
    IR --> MK
    MK --> HAL["Hardware Abstraction Layer"]
```

Full technical detail lives in the whitepaper's 13 sections: introduction, design principles, architecture, microkernel, perception engine, temporal sync engine, intent router, security & identity, SDK & tooling, incremental implementation strategy, validation & testing, governance & ethics, and references.

## Roadmap

Aether Kernel is built incrementally on a constrained budget, with a **concrete, demoable deliverable per stage** — never just more design documents.

```mermaid
graph LR
    S0["Stage 0: Foundation - current"] --> S1["Stage 1: Basic perception"]
    S1 --> S2["Stage 2: Scalable sync engine"]
    S2 --> S3["Stage 3: SDK and tooling"]
    S3 --> S4["Stage 4: Security and identity"]
    S4 --> S5["Stage 5: Intent Router at scale"]

    style S0 fill:#065f46,color:#fff
    style S5 fill:#4f46e5,color:#fff
```

| Stage | Exit criterion |
|---|---|
| 0 — Foundation *(current)* | Two independent processes on two machines synchronize one object's pose, sub-100ms convergence |
| 1 — Basic perception | Two users in the same room see the same detected objects update live via the scene graph |
| 2 — Scalable sync engine | Sub-10ms local-network sync latency at 1,000-node simulated scale |
| 3 — SDK & tooling | An external developer builds a toy AR app using only public documentation |
| 4 — Security & identity | Every item in the [Security Model](Security-and-Threat-Model)'s "designed but not built" table moves to "implemented" |
| 5 — Intent Router at scale | A spoken command drives a real, safety-checked robot arm end to end |

Beyond Stage 5: standardization via a neutral foundation, a hardware certification program, and enterprise support offerings.

## Governance

**Current stage: BDFL (Benevolent Dictator, early-stage).** All architectural decisions are currently made by the project creator, **Ciprian Ștefan Pleșca**. This is transitional, not the target end-state.

**Target structure:** an **Aether Foundation** (or equivalent neutral body) holding the trademark and coordinating releases once the contributor base warrants it, with a **technical steering council** and a public **RFC process** for design decisions above module-local scope. License: **Apache 2.0** for the core.

```mermaid
flowchart TD
    A["Non-trivial change proposed"] --> B["Open a GitHub issue describing it"]
    B --> C["Discussion in the issue thread"]
    C --> D{"Maintainer decision"}
    D -- Approve --> E["Implemented via PR, reviewed against CONTRIBUTING.md"]
    D -- "Request changes" --> C
    D -- Decline --> F["Reasoning recorded in the issue"]
```

**Ethics commitments:** privacy by default (no data collection without explicit, granular consent) · equitable access (avoid gratuitous dependence on expensive proprietary hardware) · transparency (perception/decision algorithms documented and open where feasible) · accountability (see the vulnerability disclosure process below).

## Contributing

Aether Kernel is a large, multi-language, funding-constrained research project — every contribution moves it forward, from a whitepaper typo fix to a working CRDT implementation.

**Ground rules:** be respectful (Contributor Covenant Code of Conduct) · discuss non-trivial changes in an issue before a large PR · match the existing architecture or open an RFC-style issue first · all contributions are under Apache License 2.0.

**Good first contributions:**
- Fill in a `TODO` in a stub module (`kernel/`, `sync-engine/`, `perception-engine/`, `intent-router/`, `sdk/*`)
- Add unit tests to a module that doesn't have them
- Improve or extend a doc in `docs/`
- Report a design flaw or missing threat in the [Threat Model](Security-and-Threat-Model)

**Setup:**

```bash
git clone https://github.com/Ciprian-LocalPulse/aether-kernel.git
cd aether-kernel
./scripts/setup.sh
```

**Commit/PR conventions:** [Conventional Commits](https://www.conventionalcommits.org/) prefixes (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`); keep PRs scoped to one subsystem; every PR should pass `./scripts/build_all.sh`.

**Code style:**

| Language | Style / linter |
|---|---|
| Rust | `rustfmt`, `clippy` |
| C++ | `clang-format` (LLVM style), C++20 |
| Python | `black`, `ruff`, type hints on public functions |
| JS/TS | `prettier`, `eslint`, strict TypeScript |

## Support

Aether Kernel is independent, self-funded open-source research and engineering. Funding directly determines how much time can go into kernel design, CRDT/networking implementation, perception-pipeline integration, security/identity work, and independent security audits.

**Contributions fund:** the capability-based microkernel · the Temporal Sync Engine's CRDT core and QUIC transport · real sensor-fusion/SLAM/segmentation backends · the Intent Router's planning, execution, and LLM-backed NLU · the DID identity scheme and capability tokens · security testing and fuzzing · CI infrastructure and the Godot-based simulator · independent third-party security audits (Stage 4) · eventually, compensating dedicated maintainers.

**Financial support:**

- **PayPal:** [paypal.me/agentflowenterprise](https://www.paypal.com/paypalme/agentflowenterprise)
- **Email:** [contact@agentflow-enterprise.com](mailto:contact@agentflow-enterprise.com)
- **Bank transfer (USD/EUR):** full account details are kept current in [`DONATE.md`](https://github.com/Ciprian-LocalPulse/aether-kernel/blob/main/DONATE.md) in the repository — please verify details there before initiating any transfer.

Contributions do not purchase ownership, architectural control, preferential treatment, access to unreleased work, or influence over security decisions — the project's technical direction remains independent per the Governance section above.

**Non-financial contributions** — code, kernel/CRDT/distributed-systems expertise, robotics/SLAM/perception experience, security review, SDK work, documentation, testing, and honest criticism — are at least as valuable as funding.

## FAQ

**Is this a working operating system I can install today?**
No. It's a rigorously structured architecture and scaffold — real module boundaries, real build configs, working stub implementations — not a production-ready OS. See [Getting Started](Getting-Started) to build and run what exists today.

**What language is each subsystem in, and why?**
Rust for the kernel and sync engine (memory safety + performance on the security/latency-critical path), C++ for perception (interoperability with OpenCV/PCL/Isaac ROS), Python for the Intent Router (fast NLU/planning iteration, easy LLM integration), and Rust/Python/JS/C++ SDKs to cover systems, scripting, WebXR, and game/robotics-engine integration respectively.

**Is raw camera/LiDAR data ever sent over the network?**
No — by design. Only the derived semantic Scene Graph is shared, and only what the user has explicitly agreed to share. See [Security & Threat Model](Security-and-Threat-Model).

**How do I report a security vulnerability?**
Do **not** open a public issue — follow the private disclosure process in `SECURITY.md`. Non-sensitive design-level threats can go in a regular issue tagged `security`.

**How do I become a maintainer?**
There's no formal process yet. Sustained, high-quality contributions to a subsystem are the path to a future steering-council seat as the project grows past the single-author stage.

**Can I cite this project academically?**

```
Pleșca, C. Ș. (2026). Aether Kernel: A Distributed Spatial Operating System — Technical Blueprint.
https://github.com/Ciprian-LocalPulse/aether-kernel
```

---

*Roadmap, governance, contributing, and support information by **Ciprian Ștefan Pleșca**. See also: [Getting Started](Getting-Started) · [SDKs](SDKs) · [Security & Threat Model](Security-and-Threat-Model).*