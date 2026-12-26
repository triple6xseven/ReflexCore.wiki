<!-- reflexcore-public-wiki-v1:c6d250a02ba0381437653daa758ac72431adc3e54abe398f6fbaff0c0fe30919 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [94c93983e177e2b9138d23369a2ee47ef3df5753](https://github.com/triple6xseven/ReflexCore/tree/94c93983e177e2b9138d23369a2ee47ef3df5753).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
