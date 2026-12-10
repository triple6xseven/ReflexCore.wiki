<!-- reflexcore-public-wiki-v1:ae8c37f05afea3324da90c2c95c7589596d012fc0d8330a97a9134201921c8c5 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [030879fa39f7d6d535ae3f284072a75c05f844bd](https://github.com/triple6xseven/ReflexCore/tree/030879fa39f7d6d535ae3f284072a75c05f844bd).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/030879fa39f7d6d535ae3f284072a75c05f844bd/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/030879fa39f7d6d535ae3f284072a75c05f844bd/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/030879fa39f7d6d535ae3f284072a75c05f844bd/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
