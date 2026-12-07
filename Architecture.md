<!-- reflexcore-public-wiki-v1:260ff95cf15eae1a99fa35c080052bd0158918655449c2491aa533f1c43d9450 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ba036982a1531092f183322260f0147904f6159b](https://github.com/triple6xseven/ReflexCore/tree/ba036982a1531092f183322260f0147904f6159b).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ba036982a1531092f183322260f0147904f6159b/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ba036982a1531092f183322260f0147904f6159b/docs/architecture/REFLEXCORE-1.0.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
