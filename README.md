# DWN Sync Protocol Specification

### Specification

Latest Draft: https://dwn-sync-spec.pages.dev

### Implementation

| Implementer | Language   | Repo                                                                                    | Environments |
| ----------- | ---------- | --------------------------------------------------------------------------------------- | ------------ |
| Enbox       | TypeScript | [enboxorg/enbox](https://github.com/enboxorg/enbox) (`packages/dwn-sdk-js`, `packages/dwn-server`, `packages/agent`) | Server, Web, CLI |

### Development

This spec is built using [Spec-Up](https://github.com/nickreserved/spec-up), a tool for generating W3C-style spec documents from Markdown.

```bash
npm install
npm run edit    # live-reload dev server
npm run render  # one-shot build
```

The rendered spec is output to `spec/index.html`.
