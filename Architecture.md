<!-- reflexcore-public-wiki-v1:c82bbf83558cfc717f27a23821fd37756f6e0a491614b1d442278dcfdcb71f54 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [3e583b2864f7f00f1e5c8f9cda1e4263c2ea6c07](https://github.com/triple6xseven/ReflexCore/tree/3e583b2864f7f00f1e5c8f9cda1e4263c2ea6c07).

```mermaid
flowchart LR
  Studio --> Queue
  MCP --> Queue
  Queue --> Approval
  Approval --> NativeRuntime
  NativeRuntime --> IndependentReadback
  Codex --> Bridge
  Bridge --> Checkpoints
```

## Canonical sources

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/3e583b2864f7f00f1e5c8f9cda1e4263c2ea6c07/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/3e583b2864f7f00f1e5c8f9cda1e4263c2ea6c07/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/3e583b2864f7f00f1e5c8f9cda1e4263c2ea6c07/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
