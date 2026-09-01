# SDKs and Client API (`sdk/`)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

Four language bindings expose the same conceptual client API surface, so application code can be prototyped against any of them before a real transport is wired in.

## Consistent client API

```mermaid
classDiagram
    class AetherClient {
        +connect(url) AetherClient
        +create_object(Transform) ObjectId
        +update_object(id, Transform)
        +subscribe(pattern, callback)
        +send_intent(text)
    }
```

| Method | Purpose |
|---|---|
| `connect(url)` | Establish a client session against an Aether node |
| `create_object(transform)` | Register a new object in the shared scene graph |
| `update_object(id, transform)` | Publish a pose update (routed through the Sync Engine as a CRDT op) |
| `subscribe(pattern, callback)` | Receive live updates for objects matching a pattern |
| `send_intent(text)` | Forward a natural-language command to the Intent Router |

## Language bindings

| SDK | Language | Target use case | Status |
|---|---|---|---|
| `sdk/rust` | Rust | Systems integration | Scaffold — API mirrors the client surface; not yet wired to a real `sync-engine` transport |
| `sdk/python` | Python | Scripting, prototyping, data tooling | Scaffold — in-memory behavior |
| `sdk/js/aether-sdk` | TypeScript | WebXR browser apps | Scaffold — in-memory behavior |
| `sdk/cpp` | C++ (header-only) | Game/robotics engine integration (Unreal Engine, custom robotics stacks) | Scaffold — single header, no build step |

## Usage examples

### Python

```python
from aether_sdk import AetherClient, Transform

client = AetherClient.connect("aether://localhost:9000")
obj = client.create_object(Transform(position=(0, 0, 1)))
client.subscribe("*", lambda oid, t: print(oid, t))
```

### TypeScript

```ts
import { AetherClient } from "@aether-kernel/sdk";

const client = AetherClient.connect("aether://localhost:9000");
const obj = client.createObject({ position: [0, 0, 1], orientation: [0, 0, 0, 1] });
client.subscribe("*", (id, t) => console.log(id, t));
```

### Rust

```bash
cargo test
```

### C++

```bash
g++ -std=c++20 -I include tests/sdk_tests.cpp -o /tmp/sdk_tests && /tmp/sdk_tests
```

## SDK-to-subsystem mapping

```mermaid
graph TD
    SDKR[Rust SDK] --> SE[Sync Engine]
    SDKP[Python SDK] --> SE
    SDKJ[JS/TS SDK] --> SE
    SDKC[C++ SDK] --> SE
    SDKP --> IR[Intent Router]
    SDKR --> KRN[Microkernel — local processes]
```

## Roadmap: Stage 3 — SDK & tooling

* Stabilize the SDK API across all four languages (breaking-change freeze)
* Godot-based simulator for testing without physical hardware
* Scene Graph Inspector and Network Analyzer debug tools
* Public developer beta with worked examples

---

*SDK design by **Ciprian Ștefan Pleșca**. See [Architecture Overview](Architecture-Overview) · [Getting Started and Examples](Getting-Started-and-Examples) · [Roadmap](Roadmap) Stage 3.*
