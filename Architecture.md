<!-- reflexcore-public-wiki-v1:40b429f0382fb8e2d10273d8a92b7a07425e8bf0b179928b2dfcc9051edac2c7 -->
# Architecture

Studio and MCP submit to the runtime through scoped approval paths. Native execution owns identity, effects and terminal evidence. The developer Bridge maintains provenance and checkpoints through a separate path.

Technical source snapshot: [3fc71b1ebcbacc246f515fb5ec5f05cfb4f84737](https://github.com/triple6xseven/ReflexCore/tree/3fc71b1ebcbacc246f515fb5ec5f05cfb4f84737).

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

- [docs/INTEGRATION.md#component-map](https://github.com/triple6xseven/ReflexCore/blob/3fc71b1ebcbacc246f515fb5ec5f05cfb4f84737/docs/INTEGRATION.md#component-map)
- [docs/architecture/REFLEXCORE-1.0.md](https://github.com/triple6xseven/ReflexCore/blob/3fc71b1ebcbacc246f515fb5ec5f05cfb4f84737/docs/architecture/REFLEXCORE-1.0.md)
- [docs/TECHNICAL-OVERVIEW.md](https://github.com/triple6xseven/ReflexCore/blob/3fc71b1ebcbacc246f515fb5ec5f05cfb4f84737/docs/TECHNICAL-OVERVIEW.md)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
