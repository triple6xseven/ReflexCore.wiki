<!-- reflexcore-public-wiki-v1:28650a99911be600411961192de802172f1b2cfd32b7fc7f5b42850040a2981a -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ba3d66056564eee71effb50f28ff4784e71d5462](https://github.com/triple6xseven/ReflexCore/tree/ba3d66056564eee71effb50f28ff4784e71d5462).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ba3d66056564eee71effb50f28ff4784e71d5462/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ba3d66056564eee71effb50f28ff4784e71d5462/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/ba3d66056564eee71effb50f28ff4784e71d5462/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
