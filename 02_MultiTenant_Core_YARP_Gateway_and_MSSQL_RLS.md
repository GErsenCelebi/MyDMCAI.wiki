# 02. Triple-Lock Multi-Tenant Core, YARP Gateway & MSSQL Row-Level Security

- **GitHub Epic:** [EPIC-M1 (`#1`)](https://github.com/GErsenCelebi/MyDMCAI/issues/1) (`#2`, `#3`, `#4`, `#5`)
- **Lead Team:** `@NebukadnezzarTeam` (`DeliveryOrchestrator`, `TechLead`, `FSDeveloper`, `FrontendLeadDeveloper`, `QAManager`)

---

## 1. Edge Tenant Resolution (`MyDmc.Gateway` YARP)
```mermaid
sequenceDiagram
    participant Browser as DMC User Browser
    participant GW as MyDmc.Gateway (YARP)
    participant Cache as MyDmc_DistributedCache
    participant API as MyDmc.Api (.NET 10)
    participant SQL as MSSQL (RLS Policy)

    Browser->>GW: HTTPS Request (Host: nordic.mydmc.ai + Bearer JWT)
    GW->>Cache: Resolve Host -> TenantId (10m TTL from [platform].[TenantDomains])
    GW->>GW: Verify JWT claim 'tid' == Host TenantId (403 if mismatch!)
    GW->>API: Forward + X-Gateway-Key + X-Tenant-Id + X-Tenant-Slug + X-User-Role
    API->>SQL: Open SqlConnection -> EXEC sp_set_session_context N'TenantId', @tid, @read_only=1
    SQL-->>API: RLS Filter & Block Predicates + EF Global Query Filter enforced
```

## 2. Three Independent Security Locks
1. **Lock 1 — Cryptographic Edge Binding:** `TenantResolutionMiddleware` rejects any `X-Tenant-Id` header or subdomain mismatch against the signed JWT `tid` claim with `HTTP 403 TenantBoundaryViolation` (except `SuperAdmin` tokens carrying a time-boxed, audited `ImpersonationSessionId`).
2. **Lock 2 — EF Core Global Query Filters & Write Interceptor:** Every operational entity implements `ITenantScopedEntity` (`Guid TenantId`). `MyDmcDbContext` applies `HasQueryFilter(e => e.TenantId == _tenant.TenantId)` and `TenantWriteSaveChangesInterceptor` stamps/verifies `TenantId` on every `INSERT`/`UPDATE`/`DELETE`.
3. **Lock 3 — MSSQL Row-Level Security (`CREATE SECURITY POLICY`):** `sp_set_session_context(N'TenantId', @tid, @read_only=1)` guarantees that even raw SQL queries, ClosedXML `.xlsx` report generators, and AI SQL tools can **only** see rows belonging to `@tid`.
