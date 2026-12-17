# 07. Shared-MSSQL Database Schema & 4-Ring Security Policies

## MonsterASP-Portable Table Architecture (`[dbo].[Platform_*]` & `[dbo].[Ai_*]`)
To guarantee smooth migrations on MonsterASP shared MSSQL logins without requiring `CREATE SCHEMA` privileges, all multi-tenant control-plane and AI registry tables reside in `[dbo]` with explicit prefixes:
- `[dbo].[Platform_Tenants]` (`TenantId INT/GUID`, `Slug`, `DisplayName`, `BaseCurrency`, `SubscriptionPlanCode`, `IsPrimaryDefault`, `Status`)
- `[dbo].[Platform_TenantDomains]` (`DomainHost` UNIQUE, `TenantId`, `IsPrimary`)
- `[dbo].[Platform_TenantConfigurations]` (`TenantId`, `ConfigDomain`, `Version`, `Status`, `MergePatchJson`, `SchemaVersion`, `Checksum`, `PublishedBy`, `PublishedAtUtc`)
- `[dbo].[Platform_TenantStrategyBindings]` (`TenantId`, `DomainInterface`, `StrategyKey`)
- `[dbo].[Platform_SubscriptionPlans]`, `[dbo].[Platform_TenantFeatureMatrix]`, `[dbo].[Platform_TenantQuotas]`, `[dbo].[Platform_TenantRolePermissions]`
- `[dbo].[Platform_TenantIntegrationSecrets]` (AES-256-GCM encrypted `CipherText`, `Nonce`, `Tag`, `KeyVersion`)
- `[dbo].[TenantCatalogItems]` + `CustomFieldsJson NVARCHAR(MAX)` on core domain tables
- `[dbo].[Ai_PlatformSkillRegistry]`, `[dbo].[Ai_TenantSkillBindings]`, `[dbo].[Ai_TenantSkillOverlays]`, `[dbo].[Ai_VectorIndex]`, `[dbo].[Ai_TenantUsageLedger]`

## Composite Tenant Indexes
All brownfield unique indexes are upgraded to tenant-scoped composite unique indexes:
- `(TenantId, ProjectCode)`, `(TenantId, TourCode)`, `(TenantId, InvoiceNumber)`, `(TenantId, Key)` on `FeatureFlags`, and `(TenantId, UserEmail, MinuteBucketUtc)` on activity telemetry.
