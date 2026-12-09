<!-- reflexcore-public-wiki-v1:c246496929abb5b654060f66f7d35cd06359c3dd01f8542ad7aaac62a4d34228 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [47ca01ff797d6988580af94d55074d9b7d3c1eb3](https://github.com/triple6xseven/ReflexCore/tree/47ca01ff797d6988580af94d55074d9b7d3c1eb3).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/47ca01ff797d6988580af94d55074d9b7d3c1eb3/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/47ca01ff797d6988580af94d55074d9b7d3c1eb3/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/47ca01ff797d6988580af94d55074d9b7d3c1eb3/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
