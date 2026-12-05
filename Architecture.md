<!-- reflexcore-public-wiki-v1:b4bf43bdf87361dba4720e57144ac414dea88d15155d50e9497170ab034c8bb6 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [5b1d7686cfc74b8136866060ad5649db838b06a4](https://github.com/triple6xseven/ReflexCore/tree/5b1d7686cfc74b8136866060ad5649db838b06a4).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/5b1d7686cfc74b8136866060ad5649db838b06a4/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/5b1d7686cfc74b8136866060ad5649db838b06a4/docs/architecture/REFLEXCORE-1.0.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
