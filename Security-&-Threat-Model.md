# Security & Threat Model

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

Reference: [Aether Kernel Blueprint](Project-Governance-and-Support) §8. Aether Kernel treats security as a first-class design constraint, not an add-on.

## Core principles

1. **No ambient authority** — every access to memory, IPC, or a device goes through an explicit, unforgeable `Capability` (`kernel/src/capability.rs`). A process not handed a capability cannot even name the resource it protects.
2. **Attenuation only** — a capability may be derived into a weaker one, never amplified.
3. **Local-first raw sensor data** — camera, LiDAR, biosensor, and microphone streams are processed on-device. Only the derived semantic Scene Graph — never raw frames — is shared, and only what the user explicitly agreed to share.
4. **Decentralized identity** — users, devices, and objects are identified by W3C DIDs (`did:aether`), not accounts in a platform-controlled database.
5. **Capability tokens for cross-node access** — access to a remote object is granted via short-lived, scoped macaroon-style tokens.
6. **End-to-end encryption in transit** — TLS 1.3 / Noise Protocol / MLS for group messaging, independent of QUIC's own transport security.
7. **Signed, atomic updates** — OTA kernel/driver updates are cryptographically signed; a failed update rolls back atomically.
8. **Sandboxed drivers** — each device driver runs in its own process with only the capabilities it needs; a compromised driver cannot pivot to other subsystems.

## Trust boundaries

```mermaid
graph TD
    U["Untrusted: application code, third-party SDK consumers"] --> ST
    ST["Semi-trusted: Intent Router NLU, Perception Engine ML detectors"] --> T
    T["Trusted: Sync Engine core, capability table, DID resolver"] --> MT
    MT["Most trusted: Microkernel - scheduler, IPC, memory isolation"]

    style U fill:#334155,color:#fff
    style ST fill:#4f46e5,color:#fff
    style T fill:#065f46,color:#fff
    style MT fill:#7c2d12,color:#fff
```

Code above a boundary must never be able to escalate its capabilities by crossing it without an explicit, audited grant.

## Implementation status

| Control | Status |
|---|---|
| Capability data model + attenuation rules | ✅ implemented (`kernel/src/capability.rs`), unit-tested |
| Process/IPC isolation model | ✅ implemented as a policy layer (`process.rs`, `ipc.rs`) |
| Real memory-page isolation (MMU-backed) | ❌ not implemented — Stage 2+ (bare-metal/seL4 port) |
| DID-based identity + resolution | 📄 specified only (`security/identity/DID_SCHEME.md`) |
| Macaroon-style capability tokens for cross-node access | 📄 specified only |
| End-to-end encryption of sync-engine traffic | 📄 specified only — current transport is in-memory/test-only |
| Formal verification of scheduler/IPC/memory | ❌ not started |

## Threat model (STRIDE)

| # | Threat | Component | Mitigation | Status |
|---|---|---|---|---|
| T1 | Spoofing — fake scene-graph objects | Identity | DID-based auth (WebAuthn/hardware keys) required before `Publish` | Designed, not implemented |
| T2 | Tampering — forged CRDT ops | Sync Engine | Per-object owner authority; non-owner writes need a capability token | Protocol designed, token enforcement pending |
| T3 | Tampering — adversarial sensor input | Perception Engine | Input validation, outlier rejection (EKF gating) | Not implemented — Stage 1+ |
| T4 | Repudiation — denying a capability grant | Security & Identity | Immutable, hash-chained audit log | Designed, not implemented |
| T5 | Info disclosure — raw sensor data leak | Perception Engine | Local-first processing; only Scene Graph nodes shared, gated by consent | Enforced by architecture |
| T6 | Info disclosure — eavesdropping on sync traffic | Sync Engine | TLS 1.3 / Noise Protocol / MLS | Designed, not implemented |
| T7 | DoS — IPC port flooding | Microkernel | Per-port quotas + EDF scheduling headroom | Partially designed |
| T8 | DoS — bogus object publishes to a cell | Sync Engine | Rate limiting per token; cell-level admission control | Not implemented |
| T9 | Elevation of privilege — compromised driver | Microkernel | Capability-based access control, no ambient authority | ✅ Implemented |
| T10 | Elevation of privilege — prompt injection via NLU | Intent Router | Executor must re-check the issuing user's capabilities, never trust NLU output | Designed; current `Executor` flagged `TODO` |
| T11 | Physical safety — unsafe robot action | Robotics/AV | Safety-envelope checks independent of the planner; human-in-the-loop for high-risk actions | Not implemented — required before any physical pilot |

This is a living document: every new subsystem should add rows here before it's considered ready for anything beyond a local demo. Report new threats via a private security advisory, or a regular issue tagged `security` for non-sensitive design-level items.

## Decentralized identity: `did:aether`

Status: **specification only** — no resolver is implemented yet (Roadmap Stage 4).

```mermaid
sequenceDiagram
    participant App as Application
    participant DIDDoc as did:aether Document
    participant Owner as Resource Owner Node
    participant Kernel as kernel::Capability

    App->>Owner: Request access to remote object
    Owner->>Owner: Issue macaroon-style token (subject, resource, rights, caveats)
    Owner-->>App: Signed capability token
    App->>DIDDoc: Present token + DID signature
    DIDDoc-->>App: Signature verified
    App->>Kernel: Token mapped to local kernel::Capability
    Kernel-->>App: Access granted, scoped and attenuated
```

A DID document is anchored in a lightweight, publicly verifiable registry (candidates: a DAG such as IOTA/Hedera, or a purpose-built append-only log) and cached locally so resolution doesn't require a network round-trip on the hot path. `kernel::Capability` models *local, in-kernel* access; DID-based tokens are the *distributed* analogue — a production Aether Runtime bridges the two by mapping an incoming, DID-signed token to a locally-scoped `kernel::Capability` before the requesting process can touch anything.

---

*Security & Threat Model by **Ciprian Ștefan Pleșca**. See also: [Getting Started](Getting-Started) · [Roadmap & Governance](Roadmap-and-Governance).*