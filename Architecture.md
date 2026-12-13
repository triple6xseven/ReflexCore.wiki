<!-- reflexcore-public-wiki-v1:a12fa6fc908e044551f383977665ee28de403383a41d96867ef3b640d27bd9a3 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [3f2897823446ad2e3edd6467dbabea8eaaef6231](https://github.com/triple6xseven/ReflexCore/tree/3f2897823446ad2e3edd6467dbabea8eaaef6231).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/3f2897823446ad2e3edd6467dbabea8eaaef6231/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/3f2897823446ad2e3edd6467dbabea8eaaef6231/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/3f2897823446ad2e3edd6467dbabea8eaaef6231/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
