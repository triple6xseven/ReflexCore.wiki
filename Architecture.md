<!-- reflexcore-public-wiki-v1:ac46feed33a74a3422bca3f04984a33044e4b126a37d958d54fd29572a8a2571 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [ca5e29b8b62e0787be7e712023718d962a96bcc9](https://github.com/triple6xseven/ReflexCore/tree/ca5e29b8b62e0787be7e712023718d962a96bcc9).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/ca5e29b8b62e0787be7e712023718d962a96bcc9/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/ca5e29b8b62e0787be7e712023718d962a96bcc9/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/ca5e29b8b62e0787be7e712023718d962a96bcc9/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
