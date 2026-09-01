# Identity and DID Scheme

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

> Status: **specification only** — no resolver is implemented in the repository yet (see [Roadmap and Governance](Roadmap and Governance) Stage 4).

## Method name

`did:aether`

## DID document shape (illustrative)

```json
{
  "@context": "https://www.w3.org/ns/did/v1",
  "id": "did:aether:z6Mk...exampleOnly",
  "verificationMethod": [
    {
      "id": "did:aether:z6Mk...#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:aether:z6Mk...",
      "publicKeyMultibase": "z6Mk...examplePublicKeyOnly"
    }
  ],
  "authentication": ["did:aether:z6Mk...#key-1"],
  "service": [
    {
      "id": "did:aether:z6Mk...#sync-endpoint",
      "type": "AetherSyncEndpoint",
      "serviceEndpoint": "aether://node-42.example/sync"
    }
  ]
}
```

> Every value above is a structural placeholder for illustration, not a real key or identifier.

## Anchoring

```mermaid
graph LR
    DIDDoc["DID Document"] --> Registry["Public, verifiable registry\n(DAG such as IOTA/Hedera, or a\npurpose-built append-only log)"]
    Registry --> LocalCache["Local cache on each node"]
    LocalCache --> Resolve["Resolution on the hot path\n— no network round-trip required"]
```

DID documents are anchored in a lightweight, publicly verifiable registry and cached locally by nodes so resolution doesn't require a network round-trip on the hot path.

## Capability tokens

Access to a specific object or service is granted via a **macaroon-style capability token**, not by DID identity alone.

```mermaid
classDiagram
    class CapabilityToken {
        +DID subject
        +ResourceId resource
        +Set~Right~ rights
        +List~Caveat~ caveats
        +Signature signature
    }
    class Caveat {
        +String constraint
    }
    CapabilityToken --> Caveat
```

| Field | Meaning |
|---|---|
| `subject` | The DID being granted access |
| `resource` | The object/service capability ID (`kernel::CapabilityId` locally, or a sync-engine `ObjectId`/`CellId` remotely) |
| `rights` | A subset of `{read, write, execute, grant, revoke}` |
| `caveats` | Contextual restrictions, e.g. "only while the issuing user is co-located", "expires at T" |
| `signature` | Signed by the resource owner's DID key |

Tokens are bearer credentials, scoped as narrowly as possible, and are always revocable by the issuer.

## Token issuance and validation flow

```mermaid
sequenceDiagram
    participant Owner as Resource Owner (DID)
    participant Requester as Requesting Node
    participant Resolver as did:aether Resolver
    participant Kernel as Local Microkernel

    Requester->>Owner: request access to remote object
    Owner->>Owner: sign CapabilityToken{subject, resource, rights, caveats}
    Owner-->>Requester: issue token
    Requester->>Resolver: resolve owner's DID document
    Resolver-->>Requester: verification key
    Requester->>Requester: validate token signature
    Requester->>Kernel: map token to local kernel::Capability
    Kernel-->>Requester: access granted, scoped
```

## Relationship to the microkernel's `Capability` type

`kernel::Capability` (see [Microkernel](Microkernel)) models *local, in-kernel* access control between processes on one node. DID-based capability tokens are the *distributed* analogue, granting access to objects/services owned by a **different** node. A production Aether Runtime bridges the two: an incoming, DID-signed capability token is validated and then mapped to a locally-scoped `kernel::Capability` before the requesting process can touch anything.

---

*Identity scheme design by **Ciprian Ștefan Pleșca**. See [Security Model](Security-Model) · [Threat Model](Threat-Model) T1, T4 · [Roadmap](Roadmap) Stage 4.*
