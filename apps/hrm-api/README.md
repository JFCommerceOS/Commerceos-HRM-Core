# hrm-api

Express HTTP API for standalone HRM deployment. Mirror patterns from `Commerceos-Accounting-Core/apps/accounting-api` when implementing:

- Tenant resolution middleware
- RBAC aligned with CommerceOS roles where contracts overlap
- Audit append on mutating routes

Wire dependency on `@commerceos-hrm/contracts` for request validation.
