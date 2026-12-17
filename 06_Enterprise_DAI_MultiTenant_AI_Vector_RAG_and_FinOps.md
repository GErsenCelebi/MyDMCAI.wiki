# 06. `@Enterprise-DAI` Shared Platform AI Skills, 6-Plane Data Split & Live Overlays

## "Data Strictly Split, Skills Available to All Tenants"
Every AI capability built in `UnoERP` is refactored into a **stateless `IPlatformAiSkill` C# handler** registered in `[dbo].[Ai_PlatformSkillRegistry]` and entitled per tenant in `[dbo].[Ai_TenantSkillBindings]`:
1. `ItineraryCopilotSkill`
2. `DynamicCorridorSolverSkill`
3. `SoftBookingProjectorSkill`
4. `AiDailyPlanManagerSkill`
5. `CashFlowTreasuryCopilotSkill`
6. `RouteGuideDocExtractorSkill`
7. `WorkflowStatusAdvisorSkill`

## 6 Strictly Partitioned Tenant Data Planes
1. **Operational SQL:** 4-Ring `TenantId` firewall.
2. **Portable `fp16` Vector RAG (`[dbo].[Ai_VectorIndex]`):** Standard `VARBINARY(1536)` (`768 × Half`) ranked in `< 8 ms` via `.NET 10` SIMD `TensorPrimitives.CosineSimilarity` over `VisibilityScope = 'PlatformShared' OR TenantId = @ActiveTenantId` (works on any MonsterASP shared MSSQL without SQL 2025 `VECTOR` preview or Qdrant).
3. **Bounded `96 MB` IIS Cache:** `IMemoryCache` (`SizeLimit` enforced) keyed by `mydmc:t:{TenantId}:s:{Skill}:{SchemaHash}`.
4. **Jailed Document Uploads:** `App_Data/Tenants/{TenantSlug}/Uploads/`.
5. **Conversation & Excel Learning Memory:** Tenant-scoped `AiChatSessions`, `RoutePlanTemplates`, and `ExcelFieldTags`.
6. **AES-256-GCM BYOK Vault & `@TokenFinOpsEconomist` Ledger:** `80%` soft alert and `100%` zero-downtime fallback to Tier-0 deterministic C# engines.

## `TenantSchemaPromptHydrator` & `< 30s` Live Overlays (`[dbo].[Ai_TenantSkillOverlays]`)
- **`TenantSchemaPromptHydrator`** compiles the active tenant's JSON Workflows, Status Transition Guards, Service Maps, and KPIs into `TenantSemanticBindings` (for deterministic SQL tools) and a `< 260-token` YAML context block (zero hardcoded UNO status or service category IDs).
- **`[dbo].[Ai_TenantSkillOverlays]`** lets admins apply tenant-specific terminology, room-mix defaults, guardrails, and few-shot hotfixes in `< 30 seconds` with 1-click version rollback and zero IIS recycle.
