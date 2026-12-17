# 11. 3-Layer Anti-Coupling Architecture: Tenant Hotfixes vs. Platform Fixes

## The Dependency Problem Solved
In naive multi-tenant apps, urgent tenant requests lead to `if (tenant == "uno")` branches scattered throughout core services—causing platform upgrades to break individual tenants and forcing risky full-platform deployments on MonsterASP just to adjust one DMC's workflow.

## MyDMC.ai's 3-Layer Clean Separation
| Layer | Mechanism | Redeploy Required? | Blast Radius | Typical Changes |
| :--- | :--- | :---: | :---: | :--- |
| **Layer 1: `PlatformCore`** | Immutable C# Engines, Next.js Renderers & Default JSON Schemas | Yes (Standard CI/CD WebDeploy) | Upgrades **All Tenants** safely | Security, core math, UI components, performance, shared AI skills |
| **Layer 2: JSON Merge Patch Overlays (`~85%` of tenant fixes)** | `[dbo].[Platform_TenantConfigurations]` (`RFC 7396`) + `[dbo].[Ai_TenantSkillOverlays]` | **NO (`< 30s` live cache bust)** | **Single Tenant Only** (1-click version rollback) | Statuses, transition guards, service maps, VAT/GL mappings, custom fields, dashboards, AI terminology/room-mix tweaks |
| **Layer 3: Keyed-DI Strategy Plugins (`~15%` of tenant fixes)** | Isolated `ITenantStrategy` classes bound in `[dbo].[Platform_TenantStrategyBindings]` | Scoped plugin update | **Bound Tenants Only** | Czech POHODA XML (`§89 ZDPH`), UK Xero TOMS, DATEV DE, RateHawk ETG v3 |

## Automated CI Architecture Enforcement
- **`ZeroHardcodedTenantBranchArchTests`:** Scans AST/IL across `Uno_API` and `Uno_CRM` and fails CI if any core service or component references a literal tenant slug or `TenantId`.
- **Sandbox Preview & Instant Rollback:** Every Layer-2 JSON change stores an immutable version row (`Draft ➔ Published ➔ Archived`) with JSON Schema validation, visual diffing, and 1-click rollback.
