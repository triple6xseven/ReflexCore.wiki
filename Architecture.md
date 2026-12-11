<!-- reflexcore-public-wiki-v1:cd33a711ea6e74d314dc63b0ea9189210ed720c9f5eee5cd60ea7dbd2f21adab -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [f46864b438e32b78105495ac41b340acf42560b3](https://github.com/triple6xseven/ReflexCore/tree/f46864b438e32b78105495ac41b340acf42560b3).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/f46864b438e32b78105495ac41b340acf42560b3/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/f46864b438e32b78105495ac41b340acf42560b3/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/f46864b438e32b78105495ac41b340acf42560b3/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
