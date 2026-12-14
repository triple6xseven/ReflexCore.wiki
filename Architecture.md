<!-- reflexcore-public-wiki-v1:898f751d3a08dba308fa2927895ce7c6df60aba8598675accb2a6c41798a12a8 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [2c83462caa234127648fbbaca5a2a26d1d5d2c95](https://github.com/triple6xseven/ReflexCore/tree/2c83462caa234127648fbbaca5a2a26d1d5d2c95).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/2c83462caa234127648fbbaca5a2a26d1d5d2c95/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/2c83462caa234127648fbbaca5a2a26d1d5d2c95/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/2c83462caa234127648fbbaca5a2a26d1d5d2c95/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
