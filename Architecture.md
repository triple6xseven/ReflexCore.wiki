<!-- reflexcore-public-wiki-v1:ad08d5bb22c976a4235b7fab87c3ad4543a6ec96e635504a9473561ce0a9c47b -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [7895c06b6240348070922cba0621c93eb76ffb56](https://github.com/triple6xseven/ReflexCore/tree/7895c06b6240348070922cba0621c93eb76ffb56).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/7895c06b6240348070922cba0621c93eb76ffb56/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/7895c06b6240348070922cba0621c93eb76ffb56/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/7895c06b6240348070922cba0621c93eb76ffb56/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
