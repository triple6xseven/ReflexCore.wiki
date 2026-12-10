<!-- reflexcore-public-wiki-v1:03bf838ee4b0351392d01aa5e89429801d0fac1d8d95cc21dd56baf80659e336 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [183e17b8c397d744bc6fa12755ae6130b5fdba36](https://github.com/triple6xseven/ReflexCore/tree/183e17b8c397d744bc6fa12755ae6130b5fdba36).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/183e17b8c397d744bc6fa12755ae6130b5fdba36/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/183e17b8c397d744bc6fa12755ae6130b5fdba36/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/183e17b8c397d744bc6fa12755ae6130b5fdba36/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
