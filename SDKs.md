# SDKs

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

Aether Kernel ships four language bindings — **Rust, Python, JavaScript/TypeScript, and C++** — all exposing the same conceptual client API (blueprint §9.1). All four are currently in-memory scaffolds with matching behavior, so application code can be prototyped against any of them before a real sync-engine transport is wired in (Stage 3 of the [Roadmap](Roadmap-and-Governance)).

## Common API surface

```mermaid
classDiagram
    class AetherClient {
        +connect(uri) AetherClient
        +create_object(parent, transform, properties) ObjectId
        +update_object(id, properties)
        +subscribe(cell_id, callback)
        +send_intent(text, context)
    }
    class RustSDK
    class PythonSDK
    class JsSDK
    class CppSDK
    AetherClient <|.. RustSDK
    AetherClient <|.. PythonSDK
    AetherClient <|.. JsSDK
    AetherClient <|.. CppSDK
```

## Why these four languages

Per blueprint §2 and §9.1: **Rust** for maximum performance and direct kernel integration; **C++** for interoperability with game engines (Unreal Engine) and existing robotics/CV stacks; **Python** for rapid prototyping and research; **JavaScript/TypeScript** for web and browser-based AR apps (WebXR).

## Rust SDK

Location: `sdk/rust/aether-sdk`. Scaffold — calls succeed locally but don't yet talk to a real sync-engine transport.

```bash
cargo test
```

## Python SDK

Location: `sdk/python`.

```bash
pip install -e ".[dev]"
pytest
```

```python
from aether_sdk import AetherClient, Transform

client = AetherClient.connect("aether://localhost:9000")
obj = client.create_object(Transform(position=(0, 0, 1)))
client.subscribe("*", lambda oid, t: print(oid, t))
```

## JavaScript/TypeScript SDK

Location: `sdk/js/aether-sdk`. Targets WebXR-based Aether apps running in the browser.

```bash
npm install
npm run build
npm test
```

```ts
import { AetherClient } from "@aether-kernel/sdk";

const client = AetherClient.connect("aether://localhost:9000");
const obj = client.createObject({ position: [0, 0, 1], orientation: [0, 0, 0, 1] });
client.subscribe("*", (id, t) => console.log(id, t));
```

## C++ SDK (header-only)

Location: `sdk/cpp`. Single header, no build step — `#include <aether/sdk.hpp>`. Intended for integration with game/robotics engines per blueprint §9.1.

```bash
g++ -std=c++20 -I include tests/sdk_tests.cpp -o /tmp/sdk_tests && /tmp/sdk_tests
```

## Status matrix

| SDK | Language | Transport wired to real sync-engine | Test command |
|---|---|---|---|
| `sdk/rust/aether-sdk` | Rust | ❌ Stage 3 | `cargo test` |
| `sdk/python` | Python | ❌ Stage 3 | `pytest` |
| `sdk/js/aether-sdk` | TypeScript | ❌ Stage 3 | `npm test` |
| `sdk/cpp` | C++20 (header-only) | ❌ Stage 3 | `g++ ... && ./sdk_tests` |

## Tooling planned alongside the SDKs (Stage 3)

- **Scene Graph Inspector** — visualizes object hierarchy, properties, and versions
- **Network Analyzer** — protocol messages, latency, packet loss
- **Permission Auditor** — verifies correct capability-token usage
- A Godot-based **simulator** for developing without physical hardware

See [`simulator/`](https://github.com/Ciprian-LocalPulse/aether-kernel/tree/main/simulator) and [Roadmap](Roadmap-and-Governance) Stage 3.

---

*SDK reference by **Ciprian Ștefan Pleșca**. See also: [Getting Started](Getting-Started) · [Security & Threat Model](Security-and-Threat-Model).*