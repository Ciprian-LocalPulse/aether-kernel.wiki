# Temporal Sync Engine (`sync-engine/`, Rust)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

The Temporal Sync Engine keeps the distributed scene graph consistent across nodes using **CRDTs**, targeting sub-10ms latency via QUIC transport, spatial sharding, and per-object owner authority.

## Modules

| File | Responsibility |
|---|---|
| `crdt.rs` | `LwwRegister` (pose) and `OrSet` (tags/collections) CRDT primitives |
| `protocol.rs` | Aether Sync wire protocol (`HELLO`, `SUBSCRIBE`, `PUBLISH`, `SYNC_STATE`, `HEARTBEAT`) |
| `sharding.rs` | Spatial cell IDs and subscription routing |
| `network.rs` | `Transport` trait + an in-memory transport for tests |
| `lib.rs` | Public crate API |

## CRDT convergence

`LwwRegister<T>` merges by comparing `(timestamp, writer_node)` — the highest tuple always wins, and ties are broken deterministically by node id so **every replica converges to the identical value regardless of arrival order**.

```mermaid
sequenceDiagram
    participant A as Node A: LwwRegister
    participant B as Node B: LwwRegister

    Note over A,B: Both start at (0,0,0) @ t=0
    A->>A: local move -> (1,0,0) @ t=1
    B->>B: local move -> (1,2,0) @ t=2
    A->>B: Publish{ (1,0,0) @ t=1 }
    B->>B: merge: t=2 > t=1, keep (1,2,0)
    B->>A: Publish{ (1,2,0) @ t=2 }
    A->>A: merge: t=2 > t=1, adopt (1,2,0)
    Note over A,B: Both converge to (1,2,0) — order-independent
```

## Wire protocol

```mermaid
sequenceDiagram
    participant N1 as Node 1
    participant N2 as Node 2

    N1->>N2: Hello{node_id, protocol_version}
    N2->>N1: Hello{node_id, protocol_version}
    N1->>N2: Subscribe{cell}
    N2->>N1: Publish{object, cell, CrdtOp::PoseUpdate}
    N1->>N2: SyncState{object, have: VectorClock}
    N2->>N1: Publish{ missing deltas only }
    loop keep-alive
        N1->>N2: Heartbeat{sent_at_ns}
        N2->>N1: Heartbeat{sent_at_ns}
    end
```

## Spatial sharding

Objects are routed by **spatial cell** (S2-cell-style indexing target) so a node only receives updates for the regions of space it has subscribed to — this is what lets the system scale to thousands of concurrent nodes without every node seeing every update.

```mermaid
graph TD
    World["Global scene graph"] --> Cell1["Cell A1\n(subscribers: Node 1, Node 3)"]
    World --> Cell2["Cell A2\n(subscribers: Node 2)"]
    World --> Cell3["Cell B1\n(subscribers: Node 1, Node 2, Node 4)"]

    Cell1 -->|Publish routed only to subscribers| N1[Node 1]
    Cell1 --> N3[Node 3]
    Cell3 --> N1
    Cell3 --> N2[Node 2]
    Cell3 --> N4[Node 4]
```

## Transport abstraction

`network.rs::Transport` is a trait — the CRDT core and wire protocol are transport-agnostic by design, so swapping the current in-memory test transport for a real QUIC binding (`quinn`) is a Stage 2 roadmap item that requires touching **only** `network.rs`.

## Implementation status

| Component | Status |
|---|---|
| `LwwRegister` / `OrSet` CRDT core | ✅ implemented, unit-tested |
| Wire protocol (`SyncMessage` enum) | ✅ implemented |
| In-memory `Transport` (for tests / demos) | ✅ implemented |
| Real QUIC transport (`quinn`) | ❌ Stage 2 roadmap item |
| Real S2-cell spatial indexing | ❌ placeholder hashing today — Stage 2 |
| End-to-end encryption (TLS 1.3 / Noise / MLS) | 📄 specified only — see [Security Model](Security-Model) |

## Build & test

```bash
cd sync-engine
cargo build
cargo test
```

---

*Temporal Sync Engine design by **Ciprian Ștefan Pleșca**. See [Architecture Overview](Architecture-Overview) · [Getting Started and Examples](Getting-Started-and-Examples) for the Hello-Object-Sync demo.*
