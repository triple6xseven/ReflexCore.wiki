<!-- reflexcore-public-wiki-v1:2410d1e2cb7068895e2a3597ffa4b1dea9defe10fc15a1b038747b23f9a0eea9 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [16042b02c306adfeeb64155f6632ce5dca240f4c](https://github.com/triple6xseven/ReflexCore/tree/16042b02c306adfeeb64155f6632ce5dca240f4c).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/16042b02c306adfeeb64155f6632ce5dca240f4c/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/16042b02c306adfeeb64155f6632ce5dca240f4c/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/16042b02c306adfeeb64155f6632ce5dca240f4c/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
