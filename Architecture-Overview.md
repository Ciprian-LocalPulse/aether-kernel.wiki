# Architecture Overview

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

This page maps the conceptual architecture from the *Aether Kernel Technical Blueprint* (by Ciprian Ștefan Pleșca) onto the actual code in the repository, module by module.

## Layered view

```mermaid
graph TB
    subgraph AppLayer["Aether Application Layer (not part of this repo)"]
        APP[User Applications]
    end

    subgraph SDKLayer["Aether SDK & Toolchain"]
        SDKR[sdk/rust]
        SDKP[sdk/python]
        SDKJ[sdk/js]
        SDKC[sdk/cpp]
    end

    subgraph CoreLayer["Core Subsystems"]
        PE["Perception Engine\n(perception-engine, C++)"]
        SE["Temporal Sync Engine\n(sync-engine, Rust)"]
        IR["Intent Router\n(intent-router, Python)"]
    end

    subgraph KernelLayer["Aether Microkernel"]
        KRN["kernel/ (Rust)\nCapabilities · Scheduler · IPC · Memory · Process"]
    end

    subgraph HAL["Hardware Abstraction Layer"]
        DRV["Device drivers (roadmap Stage 1+)"]
    end

    APP --> SDKR & SDKP & SDKJ & SDKC
    SDKR & SDKP & SDKJ & SDKC --> PE & SE & IR
    PE --> KRN
    SE --> KRN
    IR --> KRN
    KRN --> DRV
```

## Component responsibilities and code map

### Microkernel (`kernel/`, Rust)

| Blueprint concept | Code |
|---|---|
| Capability-based access control | `kernel/src/capability.rs::CapabilityTable` |
| EDF real-time + best-effort scheduling | `kernel/src/scheduler.rs::Scheduler` |
| Async zero-copy IPC | `kernel/src/ipc.rs::IpcBus` |
| Process lifecycle / minimal syscall API | `kernel/src/process.rs::ProcessTable` |
| Address-space isolation | `kernel/src/memory.rs::MemoryManager` |

### Perception Engine (`perception-engine/`, C++)

| Blueprint concept | Code |
|---|---|
| Scene Graph (space → frame → object → parts) | `include/aether_perception/scene_graph.hpp` |
| Sensor fusion (EKF interface) | `include/aether_perception/sensor_fusion.hpp` |
| SLAM & mapping | `include/aether_perception/slam.hpp` |
| Semantic segmentation | `include/aether_perception/semantic_segmentation.hpp` |

### Temporal Sync Engine (`sync-engine/`, Rust)

| Blueprint concept | Code |
|---|---|
| CRDTs (LWW-Register for pose, OR-Set for tags) | `src/crdt.rs` |
| Wire protocol (`HELLO`/`SUBSCRIBE`/`PUBLISH`/`SYNC_STATE`/`HEARTBEAT`) | `src/protocol.rs` |
| Spatial sharding (S2-cell-style) | `src/sharding.rs` |
| Transport abstraction (QUIC target) | `src/network.rs::Transport` |

### Intent Router (`intent-router/`, Python)

| Blueprint concept | Code |
|---|---|
| NLU: utterance → Intent | `src/aether_intent_router/nlu.py` |
| Planning (GOAP) | `src/aether_intent_router/planner.py` |
| Execution + monitoring | `src/aether_intent_router/executor.py` |
| Multi-agent coordination (Contract Net) | `src/aether_intent_router/coordination.py` |

### Security & Identity (`security/`)

| Blueprint concept | Code/Docs |
|---|---|
| Threat model | `security/THREAT_MODEL.md` |
| Overall security posture | `security/SECURITY_MODEL.md` |
| Decentralized identity (DIDs) | `security/identity/DID_SCHEME.md` |

### SDKs (`sdk/`)

Four language bindings (Rust, Python, JS/TS, C++) exposing the same conceptual API: `connect`, `create_object`, `update_object`, `subscribe`, `send_intent`. All four currently ship as in-memory scaffolds with matching behavior.

## Data flow — moving a virtual object

```mermaid
sequenceDiagram
    participant App as Application
    participant SDK as Aether SDK
    participant SyncA as Sync Engine (Node A)
    participant Net as Transport (QUIC target)
    participant SyncB as Sync Engine (Node B)
    participant AppB as Peer Application

    App->>SDK: update_object(id, new_transform)
    SDK->>SyncA: Publish{object, cell, PoseUpdate}
    SyncA->>SyncA: LwwRegister::merge (local apply)
    SyncA->>Net: broadcast to cell subscribers
    Net->>SyncB: Publish{...}
    SyncB->>SyncB: merge (CRDT convergence)
    SyncB->>AppB: subscribe() callback fires
    Note over SyncA,SyncB: Both nodes converge to the identical state
```

## Data flow — a spoken command

```mermaid
sequenceDiagram
    participant User
    participant NLU as Intent Router · NLU
    participant Planner as GOAP Planner
    participant Coord as Contract-Net Coordination
    participant Exec as Executor
    participant Scene as Perception Engine · Scene Graph

    User->>NLU: "bring me a glass of water"
    NLU->>Planner: Intent{name: fetch_object, entities}
    Planner->>Scene: resolve "nearest glass"
    Scene-->>Planner: spatial reference
    Planner->>Coord: Plan{navigate_to_kitchen, pick_up_glass, ...}
    Coord->>Exec: allocate actions to cheapest capable agent
    Exec->>Exec: run plan step by step
    Exec-->>User: task result / progress
```

## Why these language choices

| Language | Subsystem | Rationale |
|---|---|---|
| Rust | Microkernel, Sync Engine | Memory safety + performance for the security- and latency-critical path |
| C++ | Perception Engine | Interoperability with OpenCV, PCL, NVIDIA Isaac ROS |
| Python | Intent Router | Fast iteration on NLU/planning logic, easy LLM SDK integration |
| Rust / C++ / Python / JS-TS | SDKs | Covers systems, robotics/game engines, scripting, and WebXR respectively |

---

*Aether Kernel — architecture designed by **Ciprian Ștefan Pleșca**. See [Home](Home) for the full wiki map.*
