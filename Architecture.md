<!-- reflexcore-public-wiki-v1:d388825e0f6b1e2f210e4a63a88f8a92731d44d9e956ee682d54a4cc146a32bb -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [43bf8cc54213d72e087d8fbfe5078b4223d7747b](https://github.com/triple6xseven/ReflexCore/tree/43bf8cc54213d72e087d8fbfe5078b4223d7747b).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/43bf8cc54213d72e087d8fbfe5078b4223d7747b/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/43bf8cc54213d72e087d8fbfe5078b4223d7747b/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/43bf8cc54213d72e087d8fbfe5078b4223d7747b/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
