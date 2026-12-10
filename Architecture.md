<!-- reflexcore-public-wiki-v1:3a68cc782acd85f1f1eadd7bb333c3b3b33eb0dc4af332852cf7666a592eca26 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ff826cf8c17604cc17122ec8117a2c9af6ebb9de](https://github.com/triple6xseven/ReflexCore/tree/ff826cf8c17604cc17122ec8117a2c9af6ebb9de).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ff826cf8c17604cc17122ec8117a2c9af6ebb9de/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ff826cf8c17604cc17122ec8117a2c9af6ebb9de/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/ff826cf8c17604cc17122ec8117a2c9af6ebb9de/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
