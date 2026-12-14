<!-- reflexcore-public-wiki-v1:a1fb4f48246b878fd18f4df56c2488927b1d11ae3bc46786b4098413ceea443f -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [8dcc9cc6c7cb1986c1ae562f6bd5760d53f38842](https://github.com/triple6xseven/ReflexCore/tree/8dcc9cc6c7cb1986c1ae562f6bd5760d53f38842).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/8dcc9cc6c7cb1986c1ae562f6bd5760d53f38842/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/8dcc9cc6c7cb1986c1ae562f6bd5760d53f38842/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/8dcc9cc6c7cb1986c1ae562f6bd5760d53f38842/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
