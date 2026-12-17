# 03. 2D Tenant Capability Matrix & 3-Layer Feature Flags

![2D Tenant Capability & AI Matrix](images/02_MyDMCAI_2D_Tenant_Capability_and_AI_Matrix.png)

## 3-Layer Deterministic Precedence Formula
`ITenantCapabilityService` resolves every feature flag, adapter toggle, and AI skill entitlement in `< 0.05 ms` via tenant-scoped `IMemoryCache`:

```text
Effective(Tenant, Flag, Role) =
    GlobalKillSwitch(Flag)
    AND COALESCE(TenantOverride(Tenant, Flag), PlanDefault(SubscriptionTier(Tenant), Flag))
    AND TenantRoleAllowed(Tenant, Flag, Role)
```

## Complete Feature-Flag Catalog
| Domain | Flag Key | Description |
| :--- | :--- | :--- |
| **JSON Core** | `Core.JsonWorkflowStateMachine` | Custom Project/Tour statuses, transition guards & outbox events (`/settings/workflows`) |
| **JSON Core** | `Core.JsonServiceMapsAndMetadata` | Configurable service types, VAT/GL mappings & dynamic custom fields (`/settings/service-maps`, `/settings/metadata`) |
| **JSON Core** | `Core.DynamicStatusDashboards` | Dynamic status-driven executive & operational dashboards (`/settings/dashboards`) |
| **Sourcing** | `Sourcing.MetadataHotelsOnly` | Restrict itinerary pricing to tenant's contracted Master Data hotels |
| **Sourcing** | `Sourcing.DataForSeoSoftBooking` | Read-only `3★ & 4★` budget projection via DataForSEO / SerpApi (zero booking liability) |
| **Sourcing** | `Sourcing.RateHawkLiveHardBooking` | Separate gated flag for contractual RateHawk ETG v3 live booking & cancellation tracking |
| **Treasury** | `Finance.CashFlowAndTreasury30_60_90` | AR/AP sub-ledgers, bank reconciliation, OPEX & 30/60/90-day cash forecast (**zero POHODA coupling**) |
| **Treasury** | `Finance.WhatIfScenarioSimulator` | Multi-variable liquidity stress testing & delayed-collection simulation |
| **Accounting** | `Accounting.PohodaXmlAdapter` | Isolated Czech Stormware POHODA XML (`§89 ZDPH`) plugin (**ON for UNO `#001`, OFF by default for others**) |
| **Accounting** | `Accounting.XeroOrDatevOrCsvAdapter` | Generic CSV, Xero UK, DATEV DE, QuickBooks, or Logo TR statutory export |
| **AI Suite** | `AI.Skill.ItineraryCopilot` | Package costing, margin calculation & quote builder |
| **AI Suite** | `AI.Skill.DynamicCorridorSolver` | EU/Global multi-region route solver & `EC 561/2006` coach driving validator |
| **AI Suite** | `AI.Skill.SoftBookingProjector` | Statistical `DBL/TPL/SGL` room-mix + `3★/4★` optimum hotel matrix |
| **AI Suite** | `AI.Skill.AiDailyPlanManager` | Conversational day-by-day sightseeing CRUD & hotel night rebalancing |
| **AI Suite** | `AI.Skill.CashFlowTreasuryCopilot` | 10-domain liquidity Q&A + `R1`–`R8` `.xlsx` report recommender |
| **AI Suite** | `AI.Skill.RouteGuideDocExtractor` | PDF/DOCX route-guide & self-learning Excel column extractor |
| **AI Suite** | `AI.Skill.WorkflowStatusAdvisor` | Live JSON workflow status-gate blocker explainer & action recommender |
