<!-- reflexcore-public-wiki-v1:cf0d44ebf337bf021c166fe085e2d1c9d97c02ced68be0577563650e80dd4fd1 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [7877700ed6dc6c087acdc0d1d30becdf0048aa01](https://github.com/triple6xseven/ReflexCore/tree/7877700ed6dc6c087acdc0d1d30becdf0048aa01).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/7877700ed6dc6c087acdc0d1d30becdf0048aa01/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/7877700ed6dc6c087acdc0d1d30becdf0048aa01/docs/architecture/REFLEXCORE-1.0.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
