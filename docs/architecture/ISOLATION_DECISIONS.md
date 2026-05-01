# HRM Core — isolation decisions

Aligned with Accounting Core:

1. **Standalone DB** for product SKU “HR only” unless explicitly embedded in CommerceOS Prisma (migration-gated).
2. **Contracts-only** coupling at integration boundaries — no cross-repo deep imports.
3. **Audit + approvals** on sensitive HR writes — same philosophical bar as finance-sensitive actions.

Update this file when integration mode (linked vs embedded DB) is locked for Wave 1.
