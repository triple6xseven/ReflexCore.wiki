<!-- reflexcore-public-wiki-v1:5f8ef79708fee8a4ef998fba177fffd527428b3fd8094af2d26f37e23804a53b -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [58d03af329b3fd482b5bcd98c7460a45b29eaafd](https://github.com/triple6xseven/ReflexCore/tree/58d03af329b3fd482b5bcd98c7460a45b29eaafd).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/58d03af329b3fd482b5bcd98c7460a45b29eaafd/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/58d03af329b3fd482b5bcd98c7460a45b29eaafd/docs/architecture/REFLEXCORE-1.0.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
