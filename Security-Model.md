# Security Model

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

Aether Kernel treats security as a first-class design constraint, not an add-on.

## Principles

1. **No ambient authority.** Every access to memory, IPC, or a device goes through an explicit, unforgeable `Capability`. A process that isn't handed a capability cannot name the resource it protects, let alone touch it.
2. **Attenuation only.** A capability may be *derived* into a weaker one — never amplified.
3. **Local-first raw sensor data.** Camera, LiDAR, biosensor, and microphone streams are processed on-device. Only the derived semantic Scene Graph — never raw frames — is shared, and only the parts the user has explicitly agreed to share.
4. **Decentralized identity.** Users, devices, and objects are identified by W3C DIDs, not accounts in a central database. See [Identity and DID Scheme](Identity-and-DID-Scheme).
5. **Capability tokens for cross-node access.** Remote-object access is granted via short-lived, scoped macaroon-style tokens, not blanket account permissions.
6. **End-to-end encryption in transit.** All sync-engine and intent-router traffic is encrypted (TLS 1.3 / Noise Protocol / MLS for group messaging), independent of transport-layer security QUIC already provides.
7. **Signed, atomic updates.** OTA kernel/driver updates are cryptographically signed; a failed update rolls back atomically.
8. **Sandboxed drivers.** Each device driver runs in its own process with only the capabilities it needs — a compromised driver cannot pivot to other subsystems.

## Trust boundaries

```mermaid
graph TB
    subgraph L1["Untrusted"]
        APP[Application code / third-party SDK consumers]
    end
    subgraph L2["Semi-trusted"]
        IR["Intent Router (LLM-backed NLU)"]
        PED["Perception Engine detectors (ML models)"]
    end
    subgraph L3["Trusted"]
        SEC["Sync Engine core"]
        CAP["Capability table"]
        DID["DID resolver"]
    end
    subgraph L4["Most trusted"]
        KRN["Microkernel: scheduler, IPC, memory isolation"]
    end

    APP --> IR
    APP --> PED
    IR --> SEC
    PED --> SEC
    SEC --> CAP
    CAP --> KRN
    DID --> CAP

    style L1 fill:#7f1d1d,color:#fff
    style L2 fill:#78350f,color:#fff
    style L3 fill:#1e3a8a,color:#fff
    style L4 fill:#0f172a,color:#fff
```

> Code above a boundary must never be able to escalate its capabilities by crossing it without an explicit, audited grant.

## Implemented today vs. designed but not built

| Control | Status |
|---|---|
| Capability data model + attenuation rules | ✅ implemented (`kernel/src/capability.rs`), unit-tested |
| Process/IPC isolation model | ✅ implemented as a policy layer |
| Real memory-page isolation (MMU-backed) | ❌ not implemented — Stage 2+ (bare-metal/seL4 port) |
| DID-based identity + resolution | 📄 specified only |
| Macaroon-style capability tokens for cross-node access | 📄 specified only |
| End-to-end encryption of sync-engine traffic | 📄 specified only — currently ships an in-memory test transport |
| Formal verification of scheduler/IPC/memory | ❌ not started — long-term roadmap item |

See the [Roadmap](Roadmap) for when each item is planned to land, and the [Threat Model](Threat-Model) for the concrete threats each control mitigates.

---

*Security architecture by **Ciprian Ștefan Pleșca**. See [Threat Model](Threat-Model) · [Identity and DID Scheme](Identity-and-DID-Scheme).*
