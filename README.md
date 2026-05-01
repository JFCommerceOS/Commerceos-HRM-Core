# Commerceos-HRM-Core

Standalone **Human Resources Management** kernel for CommerceOS — **isolated** from the main CommerceOS monorepo by default: **no shared database**, **no imports of CommerceOS module internals**, **no direct reads of operational POS/inventory tables**.

CommerceOS customers may either:

- Run **HRM embedded** in the main product (same contracts, integrated navigation), or  
- Deploy **this repository** as a **standalone HR product** and integrate via **versioned HTTP contracts** and optional gateway patterns.

## Structure (scaffold)

| Path | Purpose |
|------|---------|
| `packages/contracts` | Zod + JSON Schema — canonical HR events/commands (SSOT) |
| `apps/hrm-api` | HTTP API (Express) — to be implemented |
| `apps/hrm-web` | React admin UI — to be implemented |
| `apps/hrm-gateway` | Optional integration ingress — add when integration phase requires |

## Commands

```bash
corepack enable && corepack prepare pnpm@9.15.9 --activate
pnpm install
pnpm typecheck
```

## Authoritative planning

Product architecture, phased scope, and CommerceOS embedding rules: **`CommerceOS` repo** →  
`docs/operations/hrm-core-pilot/HRM_CORE_MASTER_BLUEPRINT.md`.

## License

Placeholder — set before distribution.
