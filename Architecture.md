<!-- reflexcore-public-wiki-v1:98fb4f8bbf63d6c60b1e4b54ebcfe62f9733ae32c0a4ccbfdcf2f5c6d50dc608 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ef3e80cb4f76eed2c900ea13f3146d8b1ff09db7](https://github.com/triple6xseven/ReflexCore/tree/ef3e80cb4f76eed2c900ea13f3146d8b1ff09db7).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ef3e80cb4f76eed2c900ea13f3146d8b1ff09db7/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ef3e80cb4f76eed2c900ea13f3146d8b1ff09db7/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/ef3e80cb4f76eed2c900ea13f3146d8b1ff09db7/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
