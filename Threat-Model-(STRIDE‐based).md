# Threat Model (STRIDE-based)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

This is a living document. Every new subsystem should add a threat row here before it's considered ready for anything beyond a local demo.

## Threat map by component

```mermaid
graph LR
    T1[T1 Spoofing] --> Identity
    T2[T2 Tampering] --> SyncEngine[Sync Engine]
    T3[T3 Tampering] --> Perception[Perception Engine]
    T4[T4 Repudiation] --> Identity
    T5[T5 Info Disclosure] --> Perception
    T6[T6 Info Disclosure] --> SyncEngine
    T7[T7 DoS] --> Microkernel
    T8[T8 DoS] --> SyncEngine
    T9[T9 Elevation of Privilege] --> Microkernel
    T10[T10 Elevation of Privilege] --> IntentRouter[Intent Router]
    T11[T11 Physical Safety] --> Robotics[Robotics / AV]

    style T9 fill:#065f46,color:#fff
    style T11 fill:#7f1d1d,color:#fff
```

## Threat catalogue

| # | Threat (STRIDE) | Component | Description | Mitigation | Status |
|---|---|---|---|---|---|
| T1 | Spoofing | Identity | Attacker impersonates a user/device to inject fake scene-graph objects | DID-based authentication (WebAuthn / hardware keys) required before any `Publish` is accepted | Designed, not implemented |
| T2 | Tampering | Sync Engine | Malicious node publishes forged CRDT operations for an object it doesn't own | Per-object `owner` authority; non-owner writes require a capability token | Designed (protocol), token enforcement not implemented |
| T3 | Tampering | Perception Engine | Adversarial sensor input (e.g. spoofed LiDAR points) manipulates SLAM/segmentation output | Sensor input validation, outlier rejection in fusion (EKF gating) | Not implemented — Stage 1+ requirement |
| T4 | Repudiation | Security & Identity | A device denies having issued a capability grant it actually issued | Immutable, hash-chained audit log of capability grants/revocations | Designed, not implemented |
| T5 | Information disclosure | Perception Engine | Raw sensor data (video, biosensor readings) leaks to the network | Local-first processing: raw frames never leave the device; only Scene Graph nodes shared, gated by consent | Enforced by architecture (no network capability by default) |
| T6 | Information disclosure | Sync Engine | Eavesdropper on the network reads scene-graph updates in transit | TLS 1.3 / Noise Protocol required for all traffic; MLS for group channels | Designed, not implemented (in-memory/test transport today) |
| T7 | Denial of service | Microkernel | Malicious/buggy process floods IPC ports to starve other processes | Per-port message quotas, EDF priority scheduling reserving headroom for real-time tasks | Partially designed; quotas not implemented |
| T8 | Denial of service | Temporal Sync Engine | Attacker floods a spatial cell with bogus object publishes | Rate limiting per capability token; cell-level admission control | Not implemented |
| T9 | Elevation of privilege | Microkernel | Compromised driver attempts to access memory/IPC it wasn't granted | Capability-based access control: every access checked; no ambient authority | ✅ Implemented (`kernel/src/capability.rs`) |
| T10 | Elevation of privilege | Intent Router | Crafted natural-language input tricks LLM-backed NLU into issuing an intent beyond the user's authority (prompt injection) | Intent → Action translation must re-check the issuing user's capabilities at the Executor layer | Designed; scaffold's `Executor` doesn't yet enforce it — `TODO` |
| T11 | Physical safety | Robotics / Autonomous Vehicles | A compromised or buggy plan causes physical harm (e.g. a robot arm collides with a person) | Safety envelope checks at the Executor layer independent of the planner; human-in-the-loop confirmation for high-risk actions | ❌ Not implemented — required before any physical-hardware pilot |

## Severity view

```mermaid
quadrantChart
    title Threat severity vs. implementation status
    x-axis Not implemented --> Implemented
    y-axis Low impact --> High impact
    "T9 Elevation (kernel)": [0.9, 0.6]
    "T11 Physical safety": [0.05, 0.95]
    "T1 Spoofing": [0.2, 0.6]
    "T6 Sync eavesdrop": [0.15, 0.55]
    "T10 Prompt injection": [0.2, 0.7]
    "T3 Adversarial sensor": [0.1, 0.65]
    "T7 IPC DoS": [0.35, 0.4]
```

## Reporting new threats

Open a private security advisory (see `SECURITY.md`) or, for non-sensitive design-level threats that don't describe an exploitable weakness in the current code, open a regular issue tagged `security`.

---

*Threat modeling by **Ciprian Ștefan Pleșca**. See [Security Model](Security-Model) · [Roadmap](Roadmap) Stage 4–5.*
