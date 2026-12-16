# 03. 2D Tenant Capability Matrix & 3-Level Feature-Flag Hierarchy

- **GitHub Epic:** [EPIC-M3 (`#11`)](https://github.com/GErsenCelebi/MyDMCAI/issues/11) (`#12`, `#13`, `#14`)
- **Lead Team:** `@NebukadnezzarTeam` (`TechLead`, `ProductOwner`, `FSDeveloper`, `FrontendLeadDeveloper`, `QAManager`)

![MyDMC.ai 2D Tenant Capability Matrix](images/02_MyDMCAI_2D_Tenant_Capability_and_AI_Matrix.png)

---

## 1. Deterministic 3-Layer Feature-Flag Precedence Formula
`ITenantCapabilityService` resolves whether capability `F` is active for tenant `T` and user role `R`:

1. **Level 1 — Global Platform Kill-Switch (`[platform].[GlobalFeatureDefinitions].IsGloballyEnabled`):** Instant emergency shutoff across all tenants (`< 500 ms`).
2. **Level 2 — Per-Tenant Matrix Override (`[platform].[TenantFeatureMatrix].OverrideState`):** `ForceEnabled` | `ForceDisabled` | `InheritFromPlan`. Allows granting a specific `Starter DMC` one premium module (e.g., `DataForSEO Soft-Booking`) or locking `Pohoda_StatutoryXmlExport = ForceDisabled` on non-Czech DMCs.
3. **Level 3 — Subscription Plan Tier Default (`Starter DMC` / `Growth DMC` / `Enterprise AI DMC`):** Base module bundle + numeric quotas (`MaxUsers`, `MaxActiveToursPerYear`, `MaxStorageGb`, `MonthlyAiTokens`).
4. **Role Guard (`[platform].[TenantRolePermissions]`):** Per-tenant customizable 5-role access matrix (`Administrator`, `Accountant`, `Manager`, `TourAdmin`, `Guide`), always preserving server-side Manager Payroll lump-sum masking.
