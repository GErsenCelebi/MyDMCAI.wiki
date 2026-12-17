# 02. MonsterASP Single-Host Tenant Resolver & 4-Ring Shared-MSSQL Isolation

## Single-Deployable Modular Monolith (`MyDmc.Host` / `Uno_API`)
Because MonsterASP shared IIS hosting allocates **one `w3wp.exe` `InProcess` AppPool** per site (`site84253`), `MyDMC.ai` does **not** require an external YARP sidecar process in production (`Uno.Gateway` remains optional for future dedicated container topologies).

### 4-Step In-Process `TenantResolutionMiddleware` (`10m` Cache TTL)
1. **Custom Domain Match:** Looks up `Request.Host` in `[dbo].[Platform_TenantDomains]` (`uno-dmc.cz` ➔ `Tenant #001`; `ops.nordic-dmc.co.uk` ➔ `Tenant #002`).
2. **Wildcard Subdomain Match:** `{slug}.mydmc.ai` ➔ resolves `TenantSlug` (`admin.mydmc.ai` ➔ `SuperAdmin` Control Plane).
3. **Primary Host Default Fallback:** Bare `site84253.siteasp.net` requests resolve automatically to `IsPrimaryDefault = 1` (`Uno DMC Czechia`).
4. **JWT `tid` Anti-Spoof Guard:** Authenticated JWTs must match `jwt.tid == resolvedTenant.TenantId` (`HTTP 403 TenantBoundaryViolation` on mismatch unless an active, audited `SuperAdmin` `ImpersonationSessionId` is present).

## 4-Ring Shared-MSSQL Isolation (Works With or Without `ALTER ANY SECURITY POLICY`)
MonsterASP shared MSSQL accounts sometimes restrict `CREATE SCHEMA` or `ALTER ANY SECURITY POLICY` DDL permissions. `MyDMC.ai` guarantees 100% tenant isolation on **any** shared MSSQL tier:
- **Portable `[dbo].[Platform_*]` & `[dbo].[Ai_*]` Tables:** Zero custom schema DDL required.
- **Ring 1 — EF Core Global Query Filters:** Applied automatically to all `ITenantScopedEntity` models (`e.TenantId == _tenantContext.TenantId`).
- **Ring 2 — `TenantSaveChangesInterceptor`:** Stamps `TenantId` on `Added` rows and blocks cross-tenant `Modified`/`Deleted` writes.
- **Ring 3 — `TenantDapperGuard` + CI Static Gate:** All raw SQL / reporting queries require `@TenantId` injection (`BanUnguardedExecuteSqlRawTests`).
- **Ring 4 — Opportunistic MSSQL Native RLS:** Probes `HAS_PERMS_BY_NAME(DB_NAME(), 'DATABASE', 'ALTER ANY SECURITY POLICY')` on startup and attaches `SESSION_CONTEXT(N'TenantId')` `CREATE SECURITY POLICY` automatically whenever permitted.
