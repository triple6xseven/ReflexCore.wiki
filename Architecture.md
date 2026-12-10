<!-- reflexcore-public-wiki-v1:5cfc59b0444fd40963b0c047144cb0c505470e93a5931b9bc29dbe031f30b704 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ef4c073d5797551050490f84eddefc817b9b045a](https://github.com/triple6xseven/ReflexCore/tree/ef4c073d5797551050490f84eddefc817b9b045a).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ef4c073d5797551050490f84eddefc817b9b045a/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ef4c073d5797551050490f84eddefc817b9b045a/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/ef4c073d5797551050490f84eddefc817b9b045a/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
